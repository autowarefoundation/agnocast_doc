
# Subscription

<!-- Auto-generated — do not edit. Regenerate with: doxygen Doxyfile && python3 generate_api_reference.py -->


### `agnocast::Subscription<MessageT>`

Event-driven subscription that invokes a callback on each new message. The callback signature is `void(const agnocast::ipc_shared_ptr<const MessageT>&)`.

**Example:**

```cpp
// Event-driven subscription (Stage 1, with rclcpp::Node)
auto sub = agnocast::create_subscription<MyMsg>(
  this, "/topic", 10,
  [this](const agnocast::ipc_shared_ptr<const MyMsg> & msg) {
    RCLCPP_INFO(get_logger(), "Received: %d", msg->data);
  });
```


---

#### `get_topic_name()`

```cpp
const char* SubscriptionBase::get_topic_name() const
```

Return the fully-resolved topic name.

| | |
|-----------|-------------|
| **Returns** | Null-terminated topic name string. |


---

#### `get_actual_qos()`

```cpp
rclcpp::QoS SubscriptionBase::get_actual_qos() const
```

Return the QoS passed at construction with any qos_overriding_options applied. Unlike `rclcpp::SubscriptionBase::get_actual_qos()`, the value is not RMW-resolved: there is no DDS entity to query, so SystemDefault and the policies Agnocast ignores are reported as requested.

| | |
|-----------|-------------|
| **Returns** | Effective QoS of this subscription. |

