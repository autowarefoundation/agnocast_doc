# Integration Guide

## Overview

1. **Switch the executor** in your application code or launch file
2. **Set up the thread configurator** (one-time system configuration)
3. **Generate a YAML template** by running the configurator in the prerun mode
4. **Edit the YAML** to assign scheduling policies, priorities, and CPU affinities
5. **Launch the configurator** with your config file, then start your application
6. *(Optional)* **Tune at runtime** by editing the YAML and re-applying it through the `reapply_config` reload service, without restarting

See the [Tutorial](tutorial.md) for a concrete walkthrough with a sample application.

## Step 1: Switch the Executor

### Nodes with a `main` function

Replace the executor:

**Before:**

```cpp
rclcpp::executors::SingleThreadedExecutor executor;
```

**After:**

```cpp
agnocast::CallbackIsolatedAgnocastExecutor executor;
```

### Composable Nodes

Use `agnocast_component_container_cie` in your launch file:

```xml
<node_container pkg="agnocast_components" exec="agnocast_component_container_cie"
                name="my_container" namespace="" output="screen">
    <!-- LD_PRELOAD is only needed when using Agnocast pub/sub -->

    <composable_node pkg="my_package" plugin="MyNode"
                     name="my_node" namespace="">
    </composable_node>
</node_container>
```

Or via CMake registration:

```cmake
agnocast_components_register_node(
  my_component
  PLUGIN "MyNode"
  EXECUTABLE my_node
  EXECUTOR CallbackIsolatedAgnocastExecutor
)
```

For multiple ROS domains, run one process per domain. `ros2 launch` loads the composable nodes of a launch file through a service call from its own process, so it must run in the same domain as the container. Use one `ros2 launch` per domain:

```bash
ROS_DOMAIN_ID=0 ros2 launch my_package my_container.launch.xml
ROS_DOMAIN_ID=1 ros2 launch my_package my_container.launch.xml
```

Standalone executables can share one launch file, with the domain set per node:

```xml
<node pkg="my_package" exec="my_node" name="my_node_domain_1" output="screen">
    <env name="ROS_DOMAIN_ID" value="1" />
</node>
```

!!! warning
    Due to [autowarefoundation/agnocast#1263](https://github.com/autowarefoundation/agnocast/issues/1263), `CallbackIsolatedAgnocastExecutor` and `agnocast_component_container_cie` assume that all callback groups containing Agnocast callbacks are created before they are associated with the Executor by calling `add_node()` or `add_callback_group()`. If an Agnocast callback is added to a callback group after the callback group is associated with the Executor, the wrong executor type may be selected and the callback will not execute.

!!! warning
    In 2.4.0, `agnocast_component_container_cie` does not run Agnocast timers in a callback group that has no Agnocast subscription, service or client. Put such a timer in a group that has one, or run the node as a standalone executable with a CallbackIsolated executor.

## Step 2: Set Up the Thread Configurator

### Grant capabilities

These capabilities let the binary change the scheduling of any thread and bypass file permission checks, so limit execution to its owner and your primary group first. Run `setcap` last, because `chgrp` clears file capabilities.

```bash
bin=$(readlink -f $(ros2 pkg prefix agnocast_cie_thread_configurator)/lib/agnocast_cie_thread_configurator/thread_configurator_node)
sudo chgrp "$(id -gn)" "$bin"
sudo chmod 0750 "$bin"
sudo setcap cap_sys_nice,cap_dac_override=eip "$bin"
```

`CAP_SYS_NICE` covers the scheduling syscalls. `CAP_DAC_OVERRIDE` covers writes to the root-owned `/proc/irq/<N>/smp_affinity_list`, which only the [`irqs`](yaml-specification.md#irqs) section needs.

If other accounts share your primary group (for example `users`), use a dedicated group that contains only the accounts that run the configurator.

!!! note
    `setcap` does not work on symlinks. `readlink -f` resolves to the actual binary, which is needed when using `colcon build --symlink-install`.

### Configure library paths

After `setcap`, the dynamic linker ignores `LD_LIBRARY_PATH` for security. Register the paths explicitly:

Create `/etc/ld.so.conf.d/agnocast-cie.conf` with all directories that contain libraries needed by the thread configurator. The binary links `libagnocast_thread_configurator.so` from its own package, so include that package's `lib` directory. List the workspace directories first, so that they take precedence over `/opt/ros`. For example:

```bash
echo "$(ros2 pkg prefix agnocast_cie_thread_configurator)/lib
$(ros2 pkg prefix agnocast_cie_config_msgs)/lib
/opt/ros/$ROS_DISTRO/lib
/opt/ros/$ROS_DISTRO/lib/$(dpkg-architecture -qDEB_HOST_MULTIARCH)" | sudo tee /etc/ld.so.conf.d/agnocast-cie.conf
```

Apply:

```bash
sudo ldconfig
```

### Stop irqbalance (irqs section only)

`irqbalance` rewrites interrupt affinity periodically and undoes what the configurator writes. Stop it before you use the [`irqs`](yaml-specification.md#irqs) section.

```bash
sudo systemctl disable --now irqbalance
```

### Kernel boot parameter (SCHED_DEADLINE only)

If using `SCHED_DEADLINE`, CPU affinity requires cgroup v1:

```text
GRUB_CMDLINE_LINUX_DEFAULT="... systemd.unified_cgroup_hierarchy=0 ..."
```

```bash
sudo update-grub
sudo reboot
```

!!! note
    `SCHED_DEADLINE` cannot be set via capabilities alone — the configurator must be run as **root**.

## Step 3: Generate a YAML Template

Start the prerun node **before** launching your application:

```bash
# Terminal 1: start the prerun node first
ros2 launch agnocast_cie_thread_configurator thread_configurator.launch.xml prerun:=true

# Terminal 2: then launch your application
ros2 launch your_package your_launch.xml
```

Once all CallbackGroups are discovered, press Ctrl+C in the prerun terminal. A `template.yaml` is created in the current directory.

## Step 4: Edit the YAML

Edit the template to assign scheduling parameters. See the [YAML Specification](yaml-specification.md) for all options.

For callback groups that don't need configuration, delete the entry or leave the defaults.

The template also lists the machine's kernel threads and hardware interrupts, with the values observed when it was generated. The configurator applies nothing for an entry you do not edit. This holds while the thread or interrupt is still in the recorded state. See [kernel_threads](yaml-specification.md#kernel_threads) and [irqs](yaml-specification.md#irqs).

One entry with the `id` `/<node_name>/*` applies to each CallbackGroup of the node that has no entry of its own. See [How Entries Match CallbackGroups](yaml-specification.md#how-entries-match-callbackgroups).

### Give a CallbackGroup a Stable ID

The `id` of a CallbackGroup without a name lists its callbacks. When a topic, service or timer of the CallbackGroup changes, the `id` changes, and the entry for the old `id` no longer matches. To keep the `id` the same, give the CallbackGroup a name in the code. Its `id` is then `/<node_name>@Name(<name>)`.

```cpp
#include "agnocast/cie_client_utils.hpp"

MyNode::MyNode(const rclcpp::NodeOptions & options) : Node("my_node", options)
{
  main_group_ = create_callback_group(rclcpp::CallbackGroupType::MutuallyExclusive);
  agnocast::set_callback_group_name(this, main_group_, "main");
  timer_ = create_wall_timer(std::chrono::milliseconds(100), [this]() { on_timer(); }, main_group_);
}
```

The `id` of this CallbackGroup is `/my_node@Name(main)`. The function takes an `rclcpp::Node` or an `agnocast::Node`. These rules apply:

- Call `set_callback_group_name()` right after `create_callback_group()`, before the executor spins. The executor reads the `id` when it first sees the CallbackGroup, and a name given later does not change that `id`.
- Use only the characters `A`–`Z`, `a`–`z`, `0`–`9` and `_` in a name.
- Give each CallbackGroup of a node its own name. If another CallbackGroup of the node already has the name, the call logs a warning. Both CallbackGroups then get the same `id`, and one entry applies to the threads of both.
- The call throws `std::invalid_argument` if the node or the CallbackGroup is null, if the CallbackGroup does not belong to the node, or if the name contains another character.

After you name CallbackGroups, run the prerun mode again to get the new IDs. The IDs of the CallbackGroups without a name do not change.

## Step 5: Launch with Configuration

Start the configurator **before** the target application:

```bash
ros2 launch agnocast_cie_thread_configurator thread_configurator.launch.xml config_file:=/path/to/config.yaml
```

Then launch your application. The configurator applies scheduling parameters as CallbackGroups register.

The configurator keeps running after all configurations have been applied. If the target application restarts, the configurator automatically re-applies configurations to newly discovered threads.

!!! note
    The configurator automatically subscribes to all ROS domains referenced by `domain_id` in the YAML configuration. For the prerun mode, use the `domains` parameter to specify which domains to discover.

## Step 6: Tune the Configuration with the Reload Service (Optional)

Finding the right scheduling parameters is usually iterative. Instead of restarting the configurator and your application on every change, you can edit the YAML and re-apply it at runtime through the `reapply_config` service. This lets you tune priorities, CPU affinities, and policies in place while everything keeps running.

After editing the file you passed as `config_file` (edit that same path in place), call the service:

```bash
ros2 service call /thread_configurator_node/reapply_config \
  agnocast_cie_config_msgs/srv/ReapplyConfig "{}"
```

The configurator re-reads the file at its `config_file` parameter and re-applies the scheduling parameters to every thread that has announced itself and already had an entry in the configuration. A typical tuning loop is therefore: edit the YAML, call the service, verify with `chrt` / `taskset`, and repeat.

- **Added entries** take effect the next time the corresponding thread announces itself. A thread announces itself only once, when it starts, so an entry added for a thread that is already running is reported as skipped until you restart the application. The same applies when you change an entry between an exact `id` and a `/*` wildcard. To tune at runtime, keep an entry for every thread you may want to change. The configurator subscribes only to its own domain and the domains in the YAML at startup, so an entry with any other `domain_id` is reported as skipped until the configurator is restarted.
- **Removed entries** drop out of the configurator's in-memory state. Scheduling already applied to a running thread is not reverted.
- **`hardware_info` and `rt_throttling` are not re-evaluated.** Changing those sections requires restarting the configurator.

`kernel_threads` and `irqs` entries never wait for an announcement. Every call re-scans the system and matches the entries again.

If the YAML fails to parse or a per-entry validation check fails, the request is rejected, no state is changed, `success` is `false`, and `error_message` explains why.

The response reports the outcome per thread:

| Field | Meaning |
|-------|---------|
| `success` | `true` if parsing and validation passed |
| `error_message` | Failure reason (empty on success) |
| `applied_callback_groups` / `applied_non_ros_threads` | Scheduling syscalls succeeded |
| `failed_callback_groups` / `failed_non_ros_threads` | Syscall failed (see the configurator log for details) |
| `skipped_callback_groups` / `skipped_non_ros_threads` | Thread not yet announced; will apply on the next announcement |
| `applied_kernel_threads` / `applied_irqs` | Entry is in the desired state, whether the configurator changed it or found it that way |
| `failed_kernel_threads` / `failed_irqs` | Entry did not reach the desired state (see the configurator log for details) |
| `skipped_kernel_threads` | No running kernel thread matched the `comm` |

The `kernel_threads` arrays hold one `<comm>:<tid>` per matched thread, `skipped_kernel_threads` holds the `<comm>`, and the `irqs` arrays hold the decimal interrupt number.

There is no `skipped_irqs`. An interrupt never waits for an announcement, so one that no longer exists is reported in `failed_irqs`.
