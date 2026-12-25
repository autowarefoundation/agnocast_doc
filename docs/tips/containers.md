# Running in Containers

This guide covers how to run Agnocast applications in Docker containers.

## Requirements

### Kernel module on the host

The Agnocast kernel module (`agnocast-kmod`) must be installed on the **host** system — it cannot run inside a container.

**Ubuntu hosts** — Install via apt as described in [Environment Setup](../environment-setup/index.md).

**Non-Ubuntu hosts** (or environments where `apt` is not available) — Build the kernel module from source:

```bash
git clone --branch 3.0.0 https://github.com/autowarefoundation/agnocast.git
cd agnocast/agnocast_kmod
make
sudo insmod agnocast.ko
```

!!! note
    Building from source requires kernel headers for your running kernel. The module supports kernel 5.x and 6.x series.

### Device access

Each container needs access to the Agnocast device file:

```bash
docker run --device /dev/agnocast ...
```

### Shared IPC namespace

Agnocast uses POSIX shared memory (`/dev/shm`) for inter-process communication, and the kernel module scopes publishers and subscribers by the Linux IPC namespace (and `ROS_DOMAIN_ID`). By default, each Docker container gets its own private IPC namespace, meaning **Agnocast processes in different containers cannot share messages through shared memory**. They still reach each other automatically through the [Bridge](../migration-guide/bridge.md) over ROS 2 (DDS), with serialization. See [Limitations](../index.md#limitations) for what this requires.

For zero-copy communication, all Agnocast containers must share the same IPC namespace.

!!! warning
    Sharing an IPC namespace is necessary but not sufficient. Agnocast does not serialize messages, so publisher and subscriber must agree on the exact in-memory layout of every message type. Containers built with different compilers, different `rosidl` generator versions, or different system libraries can produce mismatched layouts that silently corrupt data. Build all communicating containers from the same workspace and toolchain. See [Limitations](../index.md#limitations) for details.

### Shared PID namespace

Containers that share an IPC namespace must share a PID namespace too. Agnocast names a process's shared memory after its process ID, and a subscriber opens a publisher's shared memory by the publisher's process ID as the subscriber sees it. Across PID namespaces that ID differs, so the subscriber cannot open it. Two processes that have the same ID in different PID namespaces also collide on the same shared memory name, so the second one fails to start.

By default, each Docker container gets its own PID namespace, so pass a `--pid` option along with `--ipc`, as in the examples below.

### Shared network namespace

Containers that share an IPC namespace must also share a network namespace if they use the [Bridge](../migration-guide/bridge.md) (on by default). All processes in the IPC namespace register with a single bridge manager over a socket that is visible only within its own network namespace. A process in another network namespace waits about 10 seconds for each service and client it creates, and the bridge manager connects only to the ROS 2 network of its own network namespace. Zero-copy communication does not need a shared network namespace.

## IPC Namespace Configuration

### Option 1: Share the host namespaces

The simplest approach — all containers use the host's IPC, PID and network namespaces:

```bash
docker run --ipc=host --pid=host --network=host --device /dev/agnocast ...
```

This also allows zero-copy communication between containerized Agnocast processes and processes running directly on the host.

### Option 2: Share namespaces between containers

If you don't want to expose the host namespaces, share the first container's namespaces among containers:

**Start the first container with `--ipc=shareable`:**

```bash
docker run --ipc=shareable --device /dev/agnocast --name agnocast_main ...
```

**Start subsequent containers joining the first container's IPC, PID and network namespaces:**

```bash
docker run --ipc=container:agnocast_main --pid=container:agnocast_main --network=container:agnocast_main --device /dev/agnocast ...
```

All containers sharing the same IPC and PID namespaces can communicate via Agnocast with zero copy.

## Docker Compose Example

```yaml
services:
  node_a:
    image: my_ros2_image
    ipc: host
    pid: host
    network_mode: host
    devices:
      - /dev/agnocast

  node_b:
    image: my_ros2_image
    ipc: host
    pid: host
    network_mode: host
    devices:
      - /dev/agnocast
```

Or with the namespaces shared between containers only:

```yaml
services:
  node_a:
    image: my_ros2_image
    ipc: shareable
    devices:
      - /dev/agnocast

  node_b:
    image: my_ros2_image
    ipc: "service:node_a"
    pid: "service:node_a"
    network_mode: "service:node_a"
    devices:
      - /dev/agnocast
```

## Swapping the host kernel module

When you need to change the host's `agnocast-kmod` version independently of the heaphook bundled in the container (for example, after rolling the container image to a new version, or to reproduce a bug on an older kmod), use [`switch_kmod.bash`](https://github.com/autowarefoundation/agnocast/blob/main/scripts/switch_kmod.bash):

```bash
sudo ./scripts/switch_kmod.bash <VERSION>
# e.g.
sudo ./scripts/switch_kmod.bash 3.0.0
```

The script unloads the current module, purges every installed `agnocast-kmod-v*` package, cleans any leftover DKMS state, installs the target from apt, and verifies the new load via `dmesg`.

!!! warning
    All Agnocast containers and ROS nodes must be stopped before running this script — the module cannot be unloaded while `/dev/agnocast` is held open.

!!! warning
    The kmod version on the host must match the major and minor version of `agnocastlib` inside the container, and `libagnocast_heaphook.so` must match `agnocastlib` exactly. On a mismatch, Agnocast processes exit at startup. This script does not touch the container; it is the operator's responsibility to roll the container to a matching version.

After the swap, verify that the host kmod, the in-container `libagnocast_heaphook.so`, and the in-container `agnocastlib` are on compatible versions by running

```bash
source <your-workspace>/install/setup.bash   # must include the ros2agnocast package
ros2 agnocast -v
```

**inside the container** where your Agnocast application actually runs. The command prints the detected kmod / heaphook / agnocastlib versions and flags any incompatibility.
