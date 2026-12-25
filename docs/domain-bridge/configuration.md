# Configuring the Domain Bridge

One [ROS 2 `domain_bridge`](https://github.com/ros2/domain_bridge) YAML config drives both sides: the `domain_bridge` node relays the topics it lists, and the Agnocast discovery agent reads the same file to bring up the Agnocast→ROS 2 bridge each of those topics needs. Keeping them in one file keeps the two in agreement.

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

The discovery agent reads these fields, with the same meaning as in `domain_bridge`:

- The map key (`chatter`, `image`) is the topic name in the source domain. `remap` gives it a different name in the destination domain.
- `from_domain` / `to_domain` are `ROS_DOMAIN_ID` values. Give them at the top level as defaults, per topic, or both. A topic with no resolved `from_domain` / `to_domain` is skipped, and the agent logs it. `domain_bridge` itself rejects such a file, so always give both.
- `bidirectional: true` bridges the topic in both directions.

!!! warning
    Do not use `reversed`. The agent in Agnocast 2.4.0 ignores it and would bring up the bridge in the wrong domain. Swap `from_domain` and `to_domain` instead.

The agent ignores every other field, such as `type` and QoS. `domain_bridge` still needs `type`, so keep it in the file.

## Where the file goes

The discovery agent is `execv`'d from an application process, so it has no command line of its own: it finds the config through the default location or through an environment variable it inherits from that process.

- **Default location.** `/etc/agnocast/domain_bridge.yaml`.
- **`AGNOCAST_DOMAIN_BRIDGE_CONFIG`.** The path of one file, used instead of the default location. Export it to all your Agnocast processes: setting it only where `domain_bridge` runs does not reach the agent.

Agnocast 2.4.0 reads a single file, so put all rules in it. If the file cannot be read or contains an invalid entry, the agent logs the problem and brings up no bridge for any of its topics. The agent reads the file once, when it starts, so restart it after a change.

## Running `domain_bridge`

Pass the same file to the `domain_bridge` node:

```bash
ros2 run domain_bridge domain_bridge /etc/agnocast/domain_bridge.yaml
```

Do not use `domain_bridge`'s `--from` / `--to` options. They override the domains in the file for the node only, and the discovery agent, which reads only the file, would then bring up the bridge in the wrong domain.
