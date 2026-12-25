
# Service

<!-- Auto-generated — do not edit. Regenerate with: doxygen Doxyfile && python3 generate_api_reference.py -->


### `agnocast::Service<ServiceT>`

Service server for zero-copy Agnocast service communication.

**Example:**

```cpp
using SrvT = example_interfaces::srv::AddTwoInts;
using Request = SrvT::Request;
using Response = SrvT::Response;

auto service = agnocast::create_service<SrvT>(
  this, "add_two_ints",
  [this](const agnocast::ipc_shared_ptr<Request> & req,
         const agnocast::ipc_shared_ptr<Response> & res) {
    res->sum = req->a + req->b;
  });
```


---

#### `send_response()`

```cpp
void Service::send_response(agnocast::ipc_shared_ptr<typename ServiceT::Request> &&request, agnocast::ipc_shared_ptr<typename ServiceT::Response> &&response)
```

Sends a response to the client that initiated the service call. This function is expected to be used in deferred response callbacks. response must be the object returned by borrow_loaned_response(). The entire borrow_loaned_response() -> populate -> send_response() sequence must run on the same thread (typically in a single callback).

| Template Parameter | Description |
|-----------|-------------|
| `ServiceT` | ROS service type. |

| Parameter | Description |
|-----------|-------------|
| `request` | The request that initiated the service call. |
| `response` | The response to send. Must be acquired by calling borrow_loaned_response(). |


---

#### `borrow_loaned_response()`

```cpp
agnocast::ipc_shared_ptr<typename ServiceT::Response> Service::borrow_loaned_response(const agnocast::ipc_shared_ptr<typename ServiceT::Request> &request)
```

Allocate a service response message in shared memory. This function is expected to be used in deferred response callbacks. This function does not consume request. In deferred callbacks, keep request and pass it to send_response() after populating the returned response.

| Template Parameter | Description |
|-----------|-------------|
| `ServiceT` | ROS service type. |

| Parameter | Description |
|-----------|-------------|
| `request` | The request that initiated the service call. |

| | |
|-----------|-------------|
| **Returns** | Owned pointer to the response message in shared memory. |


---

#### `get_service_name()`

```cpp
const char* ServiceBase::get_service_name() const
```

Return the resolved service name.

| | |
|-----------|-------------|
| **Returns** | Null-terminated service name string. |


---

#### `configure_introspection()`

```cpp
void ServiceBase::configure_introspection(const rclcpp::Clock::SharedPtr &clock, const rclcpp::QoS &qos_service_event_pub, rcl_service_introspection_state_t introspection_state)
```

**Jazzy and later only.** Configure service introspection.

| Parameter | Description |
|-----------|-------------|
| `clock` | The clock to use to generate introspection timestamps. |
| `qos_service_event_pub` | The QoS settings to use when creating the introspection publisher. |
| `introspection_state` | The state to set introspection to. |

