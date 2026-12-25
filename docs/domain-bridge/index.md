# Domain Bridge

Agnocast honors `ROS_DOMAIN_ID`: a publisher and a subscriber connect only when they share the same domain, matching ROS 2 semantics. (Earlier versions ignored the domain — every Agnocast endpoint in an IPC namespace connected to every other one.)

To connect a topic across two domains, run the external [ROS 2 `domain_bridge`](https://github.com/ros2/domain_bridge) node. It relays the topics over DDS, and the [Agnocast–ROS 2 Bridge](../migration-guide/bridge.md) connects them to Agnocast on both sides.

!!! warning "The zero-copy domain bridge is unsupported"
    Agnocast also has a kernel-module path that delivers a topic across two domains with zero copy, whose rules are registered with `register_domain_bridge`. It is incomplete and not supported, so do not use it. `register_domain_bridge` prints a warning on every run, and the kernel module warns once per load when a rule is registered.

## How it works

```mermaid
graph LR
    subgraph "ROS_DOMAIN_ID=1"
        P[Agnocast Publisher] -->|shared memory| A2R[A2R Bridge]
    end
    A2R -->|DDS| DB[ROS 2 domain_bridge]
    subgraph "ROS_DOMAIN_ID=2"
        DB -->|DDS| S1[ROS 2 Subscriber]
        DB -->|DDS| R2A[R2A Bridge] -->|shared memory| S2[Agnocast Subscriber]
    end
```

In the source domain, the Agnocast→ROS 2 (A2R) bridge publishes the topic over DDS, and `domain_bridge` relays it. In the destination domain, `domain_bridge` publishes over DDS. ROS 2 subscribers receive it directly, and Agnocast subscribers receive it through the ROS 2→Agnocast (R2A) bridge.

## Requirements

- **The Agnocast–ROS 2 Bridge must be on** (`AGNOCAST_BRIDGE_MODE`, on by default). See [Bridge Modes](../migration-guide/bridge.md#bridge-modes).
- **The bridge of a relayed topic must not wait for ROS 2.** `domain_bridge` starts to relay a topic only after it sees a publisher on DDS. If your [static configuration of the Bridge](../migration-guide/bridge.md#static-configuration) sets `wait_for_ros2: true` for unlisted topics, list each relayed topic with `wait_for_ros2: false`.
- **Messages are copied.** The path goes through DDS, with serialization, like any other traffic through the Agnocast–ROS 2 Bridge.

## Next steps

- [Configuration](configuration.md) — write the config and run `domain_bridge` with it.
