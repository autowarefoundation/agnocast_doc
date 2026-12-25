
# GenericPublisher

<!-- Auto-generated — do not edit. Regenerate with: doxygen Doxyfile && python3 generate_api_reference.py -->


### `agnocast::GenericPublisher`

Mirrors `rclcpp::GenericPublisher` semantics: the topic type is supplied as a runtime string (e.g. "std_msgs/msg/String") rather than a compile-time template argument. The typesupport library is loaded eagerly in the constructor and held for the publisher's lifetime. Messages are passed to publish() as `rclcpp::SerializedMessage` objects and are deserialized into Agnocast shared memory within the publish() call.


---

#### `publish()`

```cpp
void GenericPublisher::publish(const rclcpp::SerializedMessage &serialized_msg)
```

Deserialize a serialized message into Agnocast shared memory and publish it via zero-copy IPC.

| Parameter | Description |
|-----------|-------------|
| `serialized_msg` | Serialized ROS 2 message to deserialize and publish. |


---

#### `get_topic_name()`

```cpp
const char* PublisherBase::get_topic_name() const
```

Return the fully-resolved topic name.

| | |
|-----------|-------------|
| **Returns** | Null-terminated topic name string. |


---

#### `get_gid()`

```cpp
const rmw_gid_t& PublisherBase::get_gid() const
```

Return the GID of this publisher, unique across both Agnocast and ROS 2.

| | |
|-----------|-------------|
| **Returns** | Publisher GID. |


---

#### `get_id()`

```cpp
topic_local_id_t PublisherBase::get_id() const
```

Return the per-topic id the kernel module assigned to this publisher.

| | |
|-----------|-------------|
| **Returns** | Publisher id. |


---

#### `get_subscription_count()`

```cpp
uint32_t PublisherBase::get_subscription_count() const
```

Return the total subscriber count for this topic (Agnocast + ROS 2 via bridge), including Agnocast subscribers in the publisher's own process. As in ROS 2, a ROS 2 subscriber is counted only if its QoS matches the bridge's ROS 2 publisher that carries this publisher's messages. A same-process subscriber that set ignore_local_publications is counted even though it never receives.

| | |
|-----------|-------------|
| **Returns** | Total subscriber count. |


---

#### `get_intra_process_subscription_count()`

```cpp
uint32_t PublisherBase::get_intra_process_subscription_count() const
```

Return the number of Agnocast subscribers in the publisher's own process. Unlike `rclcpp::Publisher::get_intra_process_subscription_count()`, this does not depend on use_intra_process_comms or on QoS compatibility: Agnocast has no equivalent of rclcpp's intra-process manager to exclude a subscriber from. The count can therefore be larger than what rclcpp reports for the same configuration.

| | |
|-----------|-------------|
| **Returns** | Intra-process subscriber count. |


---

#### `get_intra_subscription_count()`

```cpp
uint32_t PublisherBase::get_intra_subscription_count() const
```

**Deprecated.** Return the number of Agnocast subscribers in the publisher's own process. Renamed to get_intra_process_subscription_count(). Note that get_subscription_count() now includes these subscribers, so adding the two together double-counts them.

| | |
|-----------|-------------|
| **Returns** | Agnocast same-process subscriber count. |


---

#### `get_actual_qos()`

```cpp
rclcpp::QoS PublisherBase::get_actual_qos() const
```

Return the QoS passed at construction with any qos_overriding_options applied. Unlike `rclcpp::PublisherBase::get_actual_qos()`, the value is not RMW-resolved: there is no DDS entity to query, so SystemDefault and the policies Agnocast ignores are reported as requested.

| | |
|-----------|-------------|
| **Returns** | Effective QoS of this publisher. |

