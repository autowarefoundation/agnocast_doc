
# GenericSubscription

<!-- Auto-generated — do not edit. Regenerate with: doxygen Doxyfile && python3 generate_api_reference.py -->


### `agnocast::GenericSubscription`

**Extends:** `agnocast::Subscription<void>`

Mirrors `rclcpp::GenericSubscription` semantics: the topic type is supplied as a runtime string (e.g. "std_msgs/msg/String") rather than a compile-time template argument. The typesupport library is loaded eagerly and held by the subscription callback. Messages are delivered to the callback as serialized data, outside of Agnocast shared memory. The supported callback signatures are:void(`std::shared_ptr<rclcpp::SerializedMessage>`) (and const / const-T variants)void(`std::unique_ptr<rclcpp::SerializedMessage>`) (and const / const-T variants)void(`rclcpp::SerializedMessage` &) (and const variants)

