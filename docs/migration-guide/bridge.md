# Agnocast-ROS 2 Bridge

The Bridge enables communication between Agnocast nodes and standard ROS 2 nodes (RMW). It automatically forwards messages bidirectionally, allowing gradual migration — you don't need to migrate all nodes at once.
Message circulation (echo-back) is automatically prevented by the Bridge's internal logic; no additional configuration or constraints are required.
The Bridge can be introduced at **either Stage 1 or Stage 2**. It is independent of which node class you use.

!!! note
    Native Agnocast pub/sub is limited to a single IPC namespace on one ECU. Across IPC namespaces or ECUs on the same `ROS_DOMAIN_ID`, the Bridge carries topics and services over ROS 2 (DDS), with serialization. See [Limitations](../index.md#limitations) for the conditions and the full list.

```mermaid
graph LR
    subgraph Agnocast World
        A[Agnocast Publisher]
        B[Agnocast Subscriber]
    end
    subgraph Bridge
        BR[Bridge Manager]
    end
    subgraph ROS 2 World
        C[ROS 2 Publisher]
        D[ROS 2 Subscriber]
    end
    A -->|shared memory| BR
    BR -->|RMW| D
    C -->|RMW| BR
    BR -->|shared memory| B
```

For example, on a given topic, one side can be an Agnocast publisher while the other is a ROS 2 subscriber, or vice versa — the Bridge transparently connects them:

```mermaid
graph LR
    subgraph "/camera/image"
        P1[Agnocast Publisher] --> BR1[Bridge] --> S1[ROS 2 Subscriber]
    end
    subgraph "/lidar/points"
        P2[ROS 2 Publisher] --> BR2[Bridge] --> S2[Agnocast Subscriber]
    end
```

## Bridge Modes

The Bridge is enabled by default, so the system continues to work as-is even when individual publishers or subscribers are migrated to Agnocast — no additional setup is required.
Agnocast supports the following bridge modes, controlled by the `AGNOCAST_BRIDGE_MODE` environment variable:

| Mode | Value | Description |
|------|-------|-------------|
| **Off** | `0` or `off` | Bridge disabled. Agnocast and ROS 2 nodes cannot communicate, and neither can Agnocast endpoints in different IPC namespaces or ECUs. |
| **On** | `on` | Single bridge manager process per IPC namespace and `ROS_DOMAIN_ID`. **Default mode.** |

Values are case-insensitive. If an unknown value is given, the Bridge falls back to `on` with a warning.

## Configuration

### Setting the Bridge Mode

**In launch files (XML):**

```xml
<node pkg="your_package" exec="your_node" name="your_node" output="screen">
    <env name="LD_PRELOAD" value="libagnocast_heaphook.so:$(env LD_PRELOAD '')" />
    <env name="AGNOCAST_BRIDGE_MODE" value="on" />
</node>
```

**As an environment variable:**

```bash
export AGNOCAST_BRIDGE_MODE=on  # or "off"
```

### Disabling the Bridge

If all your nodes use Agnocast and you don't need RMW interoperability:

```xml
<env name="AGNOCAST_BRIDGE_MODE" value="off" />
```

Set it for **every** Agnocast process in the IPC namespace and `ROS_DOMAIN_ID`. Each process reads its own value, and a single process with the Bridge on starts the bridge manager. The bridge manager bridges the topics of every Agnocast process there, including those of processes with `off`. In a process with `off`, only the services and clients stay off the Bridge.

### Stable Bridge Node Name

The bridge manager node is named `agnocast_bridge_node_<ipc_ns_inode>_<pid>` by default, which is unique on every launch. When tools reference the node name in static configuration files (e.g. CIE thread configuration), set the [`AGNOCAST_BRIDGE_NODE_NAME_SUFFIX`](../api/environment-variables.md#agnocast_bridge_node_name_suffix) environment variable to name the node `agnocast_bridge_node_<suffix>` instead. The deployment configuration is responsible for choosing a value that is unique within the ROS 2 domain, such as the container name. Two bridge managers with the same name in one domain do not bridge topics to each other:

```yaml
# docker-compose.yaml
services:
  planning:
    environment:
      - AGNOCAST_BRIDGE_NODE_NAME_SUFFIX=main_planning  # -> /agnocast_bridge_node_main_planning
```

If the value would not form a valid ROS 2 node name, it is ignored with a warning and the default naming is used. See [`AGNOCAST_BRIDGE_NODE_NAME_SUFFIX`](../api/environment-variables.md#agnocast_bridge_node_name_suffix) for the exact rules.

## Bridge Architecture

The Bridge uses a single bridge manager process per IPC namespace and `ROS_DOMAIN_ID`. It creates the bridges of a topic or service as soon as an Agnocast endpoint exists, without waiting for a ROS 2 endpoint, and removes them when the last Agnocast endpoint is gone. ROS 2 tools and nodes therefore see every Agnocast topic and service from the start. Messages of an Agnocast publisher go to ROS 2 only while a ROS 2 subscriber exists. To create bridges only when they are needed, see [Static Configuration](#static-configuration).

```mermaid
graph TD
    subgraph Process A
        PA[Agnocast Publisher]
    end
    subgraph Process B
        SB[Agnocast Subscriber]
    end
    subgraph Bridge Process
        BM[Bridge Manager]
    end
    subgraph ROS 2 Network
        R1[ROS 2 Publisher]
        R2[ROS 2 Subscriber]
    end
    PA -->|shared memory| BM
    BM -->|RMW| R2
    R1 -->|RMW| BM
    BM -->|shared memory| SB
```

### File Descriptor Limit

The bridge manager opens file descriptors for its bridges, for example an eventfd and an epoll file descriptor for every Agnocast → ROS 2 (A2R) topic bridge. It creates the bridges of every Agnocast topic from the start, so a system with hundreds of topics can exceed the default soft limit of open files (`RLIMIT_NOFILE`, 1024 under systemd).

The bridge manager therefore raises its own soft limit to the hard limit at startup ([agnocast#1699](https://github.com/autowarefoundation/agnocast/pull/1699)). Only the bridge manager process is affected; your Agnocast processes keep their own limits. Under systemd the default hard limit is 524288, so no extra configuration is needed. If the hard limit is lower in your environment, raise the limit for the processes that start Agnocast, for example with `LimitNOFILE=` in the systemd unit.

!!! warning
    Since the bridge manager can hold file descriptors numbered 1024 and above, those descriptors must not be passed to `select()`. CycloneDDS uses `select()` on its sockets. With the default UDP transport, the sockets are opened when the bridge manager creates its node, before any bridge exists, so they are not affected. With the TCP transport, sockets are opened at runtime and may get such numbers, which can abort the bridge manager.

### Bridge Plugins (Optional)

The Bridge works out of the box — types are resolved at runtime. For Agnocast services called from ROS 2, you can optionally provide pre-compiled bridge plugins via the `agnocast_bridge_plugins` package. When a plugin is available for a service type, the Bridge uses it; otherwise, it falls back to runtime resolution automatically. Topics, and ROS 2 services called from Agnocast, do not use plugins.

**Step 1:** Generate bridge plugins for the service types you need:

```bash
ros2 agnocast generate-bridge-plugins \
  --service-types example_interfaces/srv/AddTwoInts

# Or for all available service types
ros2 agnocast generate-bridge-plugins --all
```

Use `--output-dir` to choose where the package is generated (default: `./agnocast_bridge_plugins`):

```bash
ros2 agnocast generate-bridge-plugins --all --output-dir ~/my_ws/src/agnocast_bridge_plugins
```

**Step 2:** Build the plugins:

```bash
colcon build --packages-select agnocast_bridge_plugins
source install/setup.bash
```

!!! note
    If you add new custom service types later, regenerate and rebuild the plugins. To use a plugin library from another directory instead of the installed package, set [`AGNOCAST_BRIDGE_PLUGINS_PATH`](../api/environment-variables.md#agnocast_bridge_plugins_path).

For Agnocast-wide limitations (memory layout requirements, zero copy only within one IPC namespace, domain isolation), see [Limitations](../index.md#limitations).

## QoS Behavior

The Bridge's ROS 2 endpoints take the QoS of the Agnocast endpoints they stand for, so the QoS matching rules of ROS 2 apply between them and your ROS 2 nodes.

**ROS 2 → Agnocast (R2A):**
The Bridge creates one ROS 2 subscription for each QoS (depth, durability, reliability) among the topic's Agnocast subscribers.

!!! warning
    As in ROS 2, a **Volatile publisher with a Transient Local subscriber**, or a **Best Effort publisher with a Reliable subscriber**, does not connect.

**Agnocast → ROS 2 (A2R):**
The Bridge creates one ROS 2 publisher for each QoS (depth, durability) among the topic's Agnocast publishers. For Transient Local, it creates one for each Agnocast publisher, so that a late ROS 2 subscriber gets the history of each. The reliability is always Reliable.

`get_subscription_count()` and `get_publisher_count()` count only the ROS 2 endpoints whose QoS matches.

To give the ROS 2 side another QoS, see [Static Configuration](#static-configuration).

### Known Limits

- A Volatile ROS 2 subscriber that joins a topic with no other ROS 2 subscriber may miss up to about the first second of messages from Agnocast. A Transient Local subscriber gets the latest messages, up to the depth.
- For Transient Local topics from ROS 2 to Agnocast, the Bridge keeps one history for all ROS 2 publishers together, not one for each.
- When a publisher is destroyed while its process keeps running, its last messages may reach the Agnocast subscribers but not ROS 2.

## Static Configuration

By default, the Bridge creates the bridges of every topic and service at startup, with the QoS of the Agnocast endpoints. A YAML file changes this for each topic and service:

```yaml
# Topics and services that are not listed below
unlisted_topics:
  wait_for_ros2: true
unlisted_services:
  wait_for_ros2: true

topics:
  /sensing/lidar/points:
    wait_for_ros2: false
    a2r_qos:
      reliability: best_effort
      durability: volatile
      depth: 5

services:
  /localization/initialize:
    wait_for_ros2: false
```

| Key | Where | Description |
|-----|-------|-------------|
| `wait_for_ros2` | `unlisted_topics`, `unlisted_services`, each topic and service | `true` creates the bridge only once the other side exists: a ROS 2 endpoint, or an Agnocast endpoint in another IPC namespace. Default: `false`. |
| `r2a_qos` | Each topic | QoS of the Bridge's ROS 2 subscription (ROS 2 → Agnocast). |
| `a2r_qos` | Each topic | QoS of the Bridge's ROS 2 publisher (Agnocast → ROS 2). |

The QoS keys are `reliability` (`reliable` / `best_effort`), `durability` (`volatile` / `transient_local`), `history` (`keep_last` / `keep_all`), `depth`, `deadline` and `lifespan` (nanoseconds). A key you leave out is copied from the Agnocast endpoints that exist when the bridge is created. Write `reliability`, `durability` and `depth` if the result must not depend on which endpoint starts first.

The bridge manager reads the file once, when it starts:

- **Default location.** `/etc/agnocast/bridge.yaml`, if it exists.
- **[`AGNOCAST_BRIDGE_STATIC_CONFIG`](../api/environment-variables.md#agnocast_bridge_static_config).** The path of another file. An empty value means no file.

Topic and service names must be full names that start with `/`. A wrong entry is skipped with an error log, and the rest of the file applies. If the file cannot be read at all, the Bridge runs without it.

!!! warning "What `wait_for_ros2: true` affects"
    - A topic that the ROS 2 `domain_bridge` node relays needs `wait_for_ros2: false`. Otherwise the two wait for each other (see [Domain Bridge](../domain-bridge/index.md)).
    - A waiting topic or service is not visible to ROS 2 tools until its bridge exists. This includes the parameter services, so `ros2 param` does not find an `agnocast::Node`. List one of them, for example `/my_node/get_parameters`, with `wait_for_ros2: false` to use `ros2 param` on that node.
    - Between IPC namespaces, waiting needs the [discovery agent](../api/environment-variables.md#agnocast_no_discovery_agent).

## Service Requests Before the ROS 2 Server Is Ready

When an Agnocast client calls a ROS 2 service through the Bridge, the Bridge holds requests that arrive before the ROS 2 service is ready, and sends them once it is. It holds up to 10 requests per service. Beyond that, it drops the oldest one with a warning, and the future of that call never completes.
