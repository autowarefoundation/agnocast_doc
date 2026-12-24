
# TakeSubscription

<!-- Auto-generated — do not edit. Regenerate with: doxygen Doxyfile && python3 generate_api_reference.py -->


### `agnocast::TakeSubscription<MessageT>`

Polling-based subscription that retrieves messages on demand via take().


---

#### `take()`

```cpp
agnocast::ipc_shared_ptr<const MessageT> TakeSubscription::take(bool allow_same_message)
```

Retrieve one message from the topic. Reads are non-destructive: entries stay in shared memory and a per-subscriber watermark tracks how far this subscriber has read. Exactly one message is returned per call regardless of the history depth. The search always starts at the newest entry and walks back at most depth deliverable entries, so a subscriber that falls behind by more than depth has the entries outside that window skipped silently.

| Template Parameter | Description |
|-----------|-------------|
| `MessageT` | ROS message type. |

| Parameter | Default | Description |
|-----------|---------|-------------|
| `allow_same_message` | `false` | If true, returns the oldest entry within the subscription's history depth, and may return the same message as the previous call. Once at least depth messages have been published, that entry lags the newest one by exactly depth - 1 and the lag does not recover, so this mode yields the latest value only with depth 1. If false, returns the oldest entry within that window not yet received by this subscriber: messages arrive in order, but the sequence is not gap-free when falling behind. |

| | |
|-----------|-------------|
| **Returns** | Shared pointer to the message, or empty if unavailable. |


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

