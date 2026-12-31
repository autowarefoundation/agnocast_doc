# Stage 2: agnocast::Node

In Stage 2, you replace `rclcpp::Node` with `agnocast::Node`. This bypasses the rcl layer entirely — no RMW participant is created — reducing launch time and CPU usage.

!!! warning "Prerequisite"
    Stage 2 can only be applied to a node once **all** publishers, subscriptions, services, and clients in that node have been migrated to Agnocast APIs (Stage 1 complete). Nodes that use actions cannot be migrated.

## Migrating a Publisher

### Before (Stage 1)

```cpp
#include "agnocast/agnocast.hpp"
#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

using namespace std::chrono_literals;

class MyPublisher : public rclcpp::Node
{
  rclcpp::CallbackGroup::SharedPtr group_;
  agnocast::Publisher<std_msgs::msg::String>::SharedPtr pub_;
  rclcpp::TimerBase::SharedPtr timer_;

  void timer_callback()
  {
    auto msg = pub_->borrow_loaned_message();
    msg->data = "Hello, world!";
    pub_->publish(std::move(msg));
  }

public:
  MyPublisher() : Node("my_publisher")
  {
    group_ = create_callback_group(rclcpp::CallbackGroupType::MutuallyExclusive);

    pub_ = agnocast::create_publisher<std_msgs::msg::String>(
      this, "/topic", 10);
    timer_ = create_wall_timer(100ms,
      std::bind(&MyPublisher::timer_callback, this), group_);
  }
};
```

### After (Stage 2)

```cpp
#include "agnocast/agnocast.hpp"
#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

using namespace std::chrono_literals;

class MyPublisher : public agnocast::Node                           // (1)
{
  rclcpp::CallbackGroup::SharedPtr group_;
  agnocast::Publisher<std_msgs::msg::String>::SharedPtr pub_;
  agnocast::TimerBase::SharedPtr timer_;                            // (2)

  void timer_callback()
  {
    auto msg = pub_->borrow_loaned_message();
    msg->data = "Hello, world!";
    pub_->publish(std::move(msg));
  }

public:
  MyPublisher() : Node("my_publisher")
  {
    group_ = create_callback_group(rclcpp::CallbackGroupType::MutuallyExclusive);

    pub_ = this->create_publisher<std_msgs::msg::String>(           // (3)
      "/topic", 10);
    timer_ = this->create_wall_timer(100ms,
      std::bind(&MyPublisher::timer_callback, this), group_);
  }
};
```

Key changes:

1. Base class changes from `rclcpp::Node` to `agnocast::Node`
2. Timer type changes to `agnocast::TimerBase::SharedPtr`
3. Publisher creation uses member function `this->create_publisher(...)` instead of free function

## Migrating a Subscription

### Before (Stage 1)

```cpp
#include "agnocast/agnocast.hpp"
#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

class MySubscriber : public rclcpp::Node
{
  rclcpp::CallbackGroup::SharedPtr group_;
  agnocast::Subscription<std_msgs::msg::String>::SharedPtr sub_;

  void callback(const agnocast::ipc_shared_ptr<std_msgs::msg::String> & msg)
  {
    RCLCPP_INFO(get_logger(), "Received: %s", msg->data.c_str());
  }

public:
  MySubscriber() : Node("my_subscriber")
  {
    group_ = create_callback_group(rclcpp::CallbackGroupType::MutuallyExclusive);
    agnocast::SubscriptionOptions options;
    options.callback_group = group_;

    sub_ = agnocast::create_subscription<std_msgs::msg::String>(
      this, "/topic", 10,
      std::bind(&MySubscriber::callback, this, std::placeholders::_1),
      options);
  }
};
```

### After (Stage 2)

```cpp
#include "agnocast/agnocast.hpp"
#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

class MySubscriber : public agnocast::Node                          // (1)
{
  rclcpp::CallbackGroup::SharedPtr group_;
  agnocast::Subscription<std_msgs::msg::String>::SharedPtr sub_;

  void callback(const agnocast::ipc_shared_ptr<std_msgs::msg::String> & msg)
  {
    RCLCPP_INFO(get_logger(), "Received: %s", msg->data.c_str());
  }

public:
  MySubscriber() : Node("my_subscriber")
  {
    group_ = create_callback_group(rclcpp::CallbackGroupType::MutuallyExclusive);
    agnocast::SubscriptionOptions options;
    options.callback_group = group_;

    sub_ = this->create_subscription<std_msgs::msg::String>(        // (2)
      "/topic", 10,
      std::bind(&MySubscriber::callback, this, std::placeholders::_1),
      options);
  }
};
```

Key changes:

1. Base class changes to `agnocast::Node`
2. Subscription creation uses member function instead of free function

## Switching the Executor (Nodes with `main`)

Replace the initialization and executor.

**Before (Stage 1):**

```cpp
int main(int argc, char * argv[])
{
  rclcpp::init(argc, argv);
  agnocast::SingleThreadedAgnocastExecutor executor;
  auto node = std::make_shared<MyNode>();
  executor.add_node(node);
  executor.spin();
  rclcpp::shutdown();
}
```

**After (Stage 2):**

```cpp
int main(int argc, char * argv[])
{
  agnocast::init(argc, argv);                                       // (1)
  agnocast::AgnocastOnlySingleThreadedExecutor executor;            // (2)
  auto node = std::make_shared<MyNode>();
  executor.add_node(node);
  executor.spin();
  agnocast::shutdown();                                             // (3)
}
```

Key changes:

1. `rclcpp::init()` → `agnocast::init()`. This is required: call it before creating any `agnocast::Node`.
2. Executor changes to `AgnocastOnly*` variant
3. `rclcpp::shutdown()` → `agnocast::shutdown()`

Also replace any `rclcpp::ok()` calls in node logic. In a process that calls `agnocast::init()`, use `agnocast::ok()`. In a process that calls only `rclcpp::init()`, `agnocast::ok()` always returns `false`. In a node that can run either way, use `agnocast::ok() || rclcpp::ok()`.

Available executors for Stage 2:

| Executor |
|----------|
| `agnocast::AgnocastOnlySingleThreadedExecutor` |
| `agnocast::AgnocastOnlyMultiThreadedExecutor` |
| `agnocast::AgnocastOnlyCallbackIsolatedExecutor` |

!!! note
    To mix `rclcpp::Node` (Stage 1) and `agnocast::Node` (Stage 2) nodes in one process, call both `rclcpp::init()` and `agnocast::init()` before creating the nodes, and both `rclcpp::shutdown()` and `agnocast::shutdown()` at the end. Run them on `agnocast::CallbackIsolatedAgnocastExecutor`, which can handle both, and add an `agnocast::Node` with `executor.add_node(node->get_node_base_interface())`. On Jazzy and later, the other non-`AgnocastOnly` executors throw when an `agnocast::Node` is added. Such a process still has an RMW participant, so use this as a step toward Stage 2 rather than as a goal.

## Switching the Executor (Composable Nodes)

Replace the `EXECUTOR` option with an `AgnocastOnly*` variant, and run the generated executable as a standalone process.

**CMakeLists.txt (before — Stage 1):**

```cmake
agnocast_components_register_node(
  my_component
  PLUGIN "MyNode"
  EXECUTABLE my_node
)
```

**CMakeLists.txt (after — Stage 2):**

```cmake
agnocast_components_register_node(
  my_component
  PLUGIN "MyNode"
  EXECUTABLE my_node
  EXECUTOR AgnocastOnlySingleThreadedExecutor
)
```

If your launch file loads the node into a component container, replace the `<composable_node>` with a `<node>` that runs this executable, and set `LD_PRELOAD` on it as in Stage 1.

### Component Containers Are Not Supported

Loading an `agnocast::Node` into a component container is **intentionally not supported**. The container itself is a ROS 2 node and creates an RMW participant, so the main benefit of Stage 2 is lost there. If a node has to stay in a container, keep it at Stage 1.

On Jazzy and later, the executors of `agnocast_component_container` and `agnocast_component_container_mt` throw when an `agnocast::Node` is added. In other cases the node may load, and its publishers and subscriptions may appear to work. However, a container calls `rclcpp::init()` and not `agnocast::init()`, so:

- With `use_sim_time` set to `true`, or with an `agnocast::TransformListener` that spins its own thread (the default), **the whole container process exits**, including the other nodes in it.
- `agnocast::ok()` always returns `false`, so `Client::wait_for_service()` returns `false` immediately instead of waiting.
- Arguments given to the container, such as remappings, do not apply to the node.

If you have a use case that needs `agnocast::Node` in a component container, please [open an issue](https://github.com/autowarefoundation/agnocast/issues). We can consider supporting it.

## Supplementary Information

### agnocast::Node API Compatibility

`agnocast::Node` provides an API largely compatible with `rclcpp::Node`, but some APIs are not yet supported. Before migrating to Stage 2, check the [agnocast::Node interface comparison](https://github.com/autowarefoundation/agnocast/blob/3.0.0/docs/agnocast_node_interface_comparison.md) to confirm the APIs your node uses are supported.

The following `rclcpp::Node` APIs are **not supported** by `agnocast::Node` (they either do not exist or throw an exception):

- Graph APIs: `get_topic_names_and_types()`, `get_service_names_and_types()`, `get_service_names_and_types_by_node()`, `get_publishers_info_by_topic()`, `get_subscriptions_info_by_topic()`, `get_graph_event()`, `wait_for_graph_change()`. Note that `count_publishers()`, `count_subscribers()`, and `get_node_names()` **are** supported (`get_node_names()` reports only the nodes in the same IPC namespace and `ROS_DOMAIN_ID` that own an Agnocast endpoint, plus the calling node).
- `get_rcl_node_handle()` / `get_shared_rcl_node_handle()`: throw `std::runtime_error` because DDS is not used.
- `create_generic_publisher()` / `create_generic_subscription()` as node members. The free functions `agnocast::create_generic_publisher()` and `agnocast::create_generic_subscription()` support `agnocast::Node`.
- `declare_parameters()` / `get_parameter_or()`
- Sub-nodes: `create_sub_node()`, `get_sub_namespace()`, `get_effective_namespace()`
- `get_node_options()`
- Lifecycle nodes (see the [ros2 CLI page](../ros2-cli/index.md) for the `ros2 lifecycle` behavior)

Behavioral differences to be aware of:

- `set_parameters()` / `set_parameters_atomically()` do not publish to `/parameter_events`.
- `use_sim_time` uses a single clock, and dynamically switching it from `true` to `false` at runtime is not supported for `create_timer()` timers.
- A node takes its global arguments (remappings, parameter overrides) from `agnocast::init(argc, argv)`.
- The command-line arguments `--enable-rosout-logs` and `-e` (enclave) are unsupported.
- `get_context()` returns the `rclcpp::Context` passed via `NodeOptions`. By default it returns the global default context, which is non-null but reports `is_valid() == false`.

### Summary of Changes from Stage 1 to Stage 2

| Aspect | Stage 1 | Stage 2 |
|--------|---------|---------|
| Node class | `rclcpp::Node` | `agnocast::Node` |
| Pub/sub creation | `agnocast::create_*(this, ...)` | `this->create_*(...)` |
| Initialization (standalone) | `rclcpp::init()` | `agnocast::init()` |
| Context check (standalone) | `rclcpp::ok()` | `agnocast::ok()` |
| Shutdown (standalone) | `rclcpp::shutdown()` | `agnocast::shutdown()` |
| Executor | `agnocast::*AgnocastExecutor` | `agnocast::AgnocastOnly*Executor` |
| RMW participant | Created | Not created |
| Component container | Supported | Not supported |
