# Take Subscription

`agnocast::TakeSubscription` is a pull-based subscription: you fetch a message on demand instead of receiving it in a callback. It corresponds to `subscription->take()` in rclcpp, but returns a zero-copy shared pointer to the message in shared memory instead of copying the message.

It is available at both Stage 1 (`rclcpp::Node`) and Stage 2 (`agnocast::Node`).

!!! note
    `agnocast::PollingSubscriber` is removed in 3.0.0. See [Replacing PollingSubscriber](#replacing-pollingsubscriber).

## Migration from rclcpp `take()`

### Before (rclcpp)

```cpp
class MyPollingNode : public rclcpp::Node
{
  rclcpp::Subscription<std_msgs::msg::String>::SharedPtr sub_;
  rclcpp::TimerBase::SharedPtr timer_;

  void timer_callback()
  {
    std_msgs::msg::String msg;
    rclcpp::MessageInfo msg_info;
    if (sub_->take(msg, msg_info)) {
      RCLCPP_INFO(get_logger(), "Polled: %s", msg.data.c_str());
    }
  }

public:
  MyPollingNode() : Node("my_polling_node")
  {
    sub_ = create_subscription<std_msgs::msg::String>(
      "/topic", rclcpp::QoS(rclcpp::KeepLast(1)),
      [](std_msgs::msg::String::SharedPtr) {});  // dummy callback required by rclcpp

    timer_ = create_wall_timer(1s,
      std::bind(&MyPollingNode::timer_callback, this));
  }
};
```

### After (Agnocast Stage 1)

```cpp
class MyPollingNode : public rclcpp::Node
{
  agnocast::TakeSubscription<std_msgs::msg::String>::SharedPtr sub_;  // (1)
  rclcpp::TimerBase::SharedPtr timer_;

  void timer_callback()
  {
    auto msg = sub_->take();                                          // (2)
    if (msg) {
      RCLCPP_INFO(get_logger(), "Polled: %s", msg->data.c_str());
    }
  }

public:
  MyPollingNode() : Node("my_polling_node")
  {
    sub_ = agnocast::create_take_subscription<std_msgs::msg::String>( // (3)
      this, "/topic", rclcpp::QoS(rclcpp::KeepLast(1)));

    timer_ = create_wall_timer(1s,
      std::bind(&MyPollingNode::timer_callback, this));
  }
};
```

Key changes:

1. `rclcpp::Subscription` → `agnocast::TakeSubscription` (no dummy callback needed)
2. `sub_->take(msg, msg_info)` → `sub_->take()`, which returns an `agnocast::ipc_shared_ptr<const T>` (zero-copy)
3. Use the `agnocast::create_take_subscription` free function

[`take()`](../api/takesubscription.md#take) returns one message that this subscription has not returned yet, or an empty pointer if there is none. It looks only at the newest `depth` messages and returns the oldest unread one among them. With a depth of 1, that is the latest message.

### After (Agnocast Stage 2)

```cpp
class MyPollingNode : public agnocast::Node                           // (1)
{
  agnocast::TakeSubscription<std_msgs::msg::String>::SharedPtr sub_;
  agnocast::TimerBase::SharedPtr timer_;                              // (2)

  void timer_callback()
  {
    auto msg = sub_->take();
    if (msg) {
      RCLCPP_INFO(get_logger(), "Polled: %s", msg->data.c_str());
    }
  }

public:
  MyPollingNode() : Node("my_polling_node")
  {
    sub_ = this->create_take_subscription<std_msgs::msg::String>(     // (3)
      "/topic", rclcpp::QoS(rclcpp::KeepLast(1)));

    timer_ = this->create_wall_timer(1s,
      std::bind(&MyPollingNode::timer_callback, this));
  }
};
```

Changes from Stage 1:

1. `rclcpp::Node` → `agnocast::Node`
2. `rclcpp::TimerBase` → `agnocast::TimerBase`
3. Use the `create_take_subscription` member function

## Replacing PollingSubscriber

`PollingSubscriber::take_data()` returned the same message again when nothing newer had been published. `take()` returns an empty pointer then, so keep the last message yourself if you need it:

```cpp
if (auto msg = sub_->take()) {
  latest_ = std::move(msg);  // agnocast::ipc_shared_ptr<const std_msgs::msg::String> latest_;
}
if (latest_) {
  // use latest_
}
```
