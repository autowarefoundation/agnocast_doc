# Configuring the Domain Bridge

The [ROS 2 `domain_bridge`](https://github.com/ros2/domain_bridge) node reads a YAML config that lists the topics to relay. Agnocast does not read this file.

## File format

```yaml
# Default direction for every topic below. Per-topic values override these.
from_domain: 1
to_domain: 2

topics:
  # Bridge /chatter from domain 1 to domain 2 (uses the defaults above).
  chatter:
    type: std_msgs/msg/String

  # Override the direction for a single topic, and rename it in the destination domain.
  image:
    type: sensor_msgs/msg/Image
    from_domain: 3
    to_domain: 4
    remap: image_raw
```

These fields decide what is relayed:

- The map key (`chatter`, `image`) is the topic name in the source domain. `remap` gives it a different name in the destination domain.
- `from_domain` / `to_domain` are `ROS_DOMAIN_ID` values. Give them at the top level as defaults, per topic, or both. `domain_bridge` rejects a file with a topic that has neither.
- `reversed: true` swaps `from_domain` and `to_domain` for that topic. The topic name and `remap` stay as they are.
- `bidirectional: true` bridges the topic in both directions.

See the [`domain_bridge` documentation](https://github.com/ros2/domain_bridge/blob/main/doc/design.md) for the other fields, such as QoS.

## Running `domain_bridge`

Pass one or more files to the `domain_bridge` node:

```bash
ros2 run domain_bridge domain_bridge /path/to/domain_bridge.yaml
```
