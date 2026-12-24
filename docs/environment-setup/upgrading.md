# Upgrading Agnocast

This page describes how to upgrade Agnocast to a new version. All three components — agnocast-kmod, agnocast-heaphook, and the ROS packages — must be upgraded together to the same version.

## 1. Install the new version of the kernel module and heaphook

Installing the new kmod package automatically removes the old DKMS registration:

```bash
sudo apt install \
  agnocast-kmod-v<NEW_VERSION> \
  agnocast-heaphook-v<NEW_VERSION>
```

For example, to upgrade from 2.3.5 to 2.4.0:

```bash
sudo apt install agnocast-kmod-v2.4.0 agnocast-heaphook-v2.4.0
```

## 2. Rebuild the ROS packages from source

```bash
cd agnocast
git fetch
git checkout <NEW_VERSION>
rosdep install --from-paths src --ignore-src -y
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

Then rebuild your own packages that use Agnocast as well, even for a patch upgrade (see [Version compatibility](#version-compatibility)).

If you use the thread configurator, set it up again after the rebuild. The rebuild replaces `thread_configurator_node`, and the new binary has no file capabilities. Repeat [Grant capabilities in the integration guide](../callback-isolated-executor/integration-guide.md#grant-capabilities), or run `scripts/setup_thread_configurator.bash`.

!!! info
    Once the ROS build farm release is available, the ROS packages will also be installable via apt (e.g., `ros-jazzy-agnocast=2.4.0*`), and this source build step will no longer be necessary.

## 3. Reload the kernel module

```bash
sudo modprobe -r agnocast
sudo modprobe agnocast
```

!!! warning
    All Agnocast processes must be stopped before reloading the kernel module.

## Version compatibility

When upgrading, keep the [versioning rules](index.md) in mind:

- **Patch upgrades** (e.g., 2.3.4 → 2.3.5) — No changes to the user-facing API or the kmod syscall API.
- **Minor upgrades** (e.g., 2.3.x → 2.4.0) — `agnocastlib` and `agnocast-kmod` must be upgraded together, as the kmod syscall API may have changed.
- **Major upgrades** — User-facing API may have breaking changes. Review the changelog before upgrading.

Whatever the kind of upgrade, rebuild the applications that use Agnocast. The version number covers the source-level user API and the kmod syscall API, not binary compatibility: an application built against an older `agnocastlib` may misbehave without any error when run with a newer one.
