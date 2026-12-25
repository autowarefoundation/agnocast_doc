
# AsyncParametersClient

<!-- Auto-generated — do not edit. Regenerate with: doxygen Doxyfile && python3 generate_api_reference.py -->


### `agnocast::AsyncParametersClient`

Async parameters client for `agnocast::Node`.


---

#### `AsyncParametersClient() (constructor)`

```cpp
AsyncParametersClient::AsyncParametersClient(agnocast::Node *node, const std::string &remote_node_name, const rclcpp::QoS &qos, const rclcpp::CallbackGroup::SharedPtr &group)
```

Construct an async parameter client.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `node` | — | The async parameters client will be added to this node. |
| `remote_node_name` | `""` | Name of the remote node. Defaults to the empty string, meaning self node. |
| `qos` | `rclcpp::ParametersQoS()` | QoS profile for the underlying clients. |
| `group` | `nullptr` | Callback group for the underlying clients. |


---

#### `get_parameters()`

```cpp
std::shared_future<std::vector<rclcpp::Parameter>> AsyncParametersClient::get_parameters(const std::vector<std::string> &names, std::function<void(std::shared_future<std::vector<rclcpp::Parameter>>)> callback)
```

Read parameters from the remote node.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `names` | — | Parameter names to read. |
| `callback` | `nullptr` | Invoked with the resolved future when the response arrives. |

| | |
|-----------|-------------|
| **Returns** | Shared future resolving to the parameters. |


---

#### `get_parameter_types()`

```cpp
std::shared_future<std::vector<rclcpp::ParameterType>> AsyncParametersClient::get_parameter_types(const std::vector<std::string> &names, std::function<void(std::shared_future<std::vector<rclcpp::ParameterType>>)> callback)
```

Read the types of parameters from the remote node.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `names` | — | Parameter names to query. |
| `callback` | `nullptr` | Invoked with the resolved future when the response arrives. |

| | |
|-----------|-------------|
| **Returns** | Shared future resolving to the parameter types. |


---

#### `set_parameters()`

```cpp
std::shared_future<std::vector<rcl_interfaces::msg::SetParametersResult>> AsyncParametersClient::set_parameters(const std::vector<rclcpp::Parameter> &parameters, std::function<void(std::shared_future<std::vector<rcl_interfaces::msg::SetParametersResult>>)> callback)
```

Set parameters on the remote node, one by one.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `parameters` | — | Parameters to set. |
| `callback` | `nullptr` | Invoked with the resolved future when the response arrives. |

| | |
|-----------|-------------|
| **Returns** | Shared future resolving to one result per parameter. |


---

#### `set_parameters_atomically()`

```cpp
std::shared_future<rcl_interfaces::msg::SetParametersResult> AsyncParametersClient::set_parameters_atomically(const std::vector<rclcpp::Parameter> &parameters, std::function<void(std::shared_future<rcl_interfaces::msg::SetParametersResult>)> callback)
```

Set parameters on the remote node as a single all-or-nothing operation.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `parameters` | — | Parameters to set. |
| `callback` | `nullptr` | Invoked with the resolved future when the response arrives. |

| | |
|-----------|-------------|
| **Returns** | Shared future resolving to the combined result. |


---

#### `describe_parameters()`

```cpp
std::shared_future<std::vector<rcl_interfaces::msg::ParameterDescriptor>> AsyncParametersClient::describe_parameters(const std::vector<std::string> &names, std::function<void(std::shared_future<std::vector<rcl_interfaces::msg::ParameterDescriptor>>)> callback)
```

Read the descriptors of parameters from the remote node.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `names` | — | Parameter names to describe. |
| `callback` | `nullptr` | Invoked with the resolved future when the response arrives. |

| | |
|-----------|-------------|
| **Returns** | Shared future resolving to the descriptors. |


---

#### `list_parameters()`

```cpp
std::shared_future<rcl_interfaces::msg::ListParametersResult> AsyncParametersClient::list_parameters(const std::vector<std::string> &prefixes, uint64_t depth, std::function<void(std::shared_future<rcl_interfaces::msg::ListParametersResult>)> callback)
```

List the parameters of the remote node.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `prefixes` | — | Only list parameters under these prefixes. Empty lists everything. |
| `depth` | — | Maximum number of name separators to descend. 0 means unlimited. |
| `callback` | `nullptr` | Invoked with the resolved future when the response arrives. |

| | |
|-----------|-------------|
| **Returns** | Shared future resolving to the listing. |


---

#### `service_is_ready()`

```cpp
bool AsyncParametersClient::service_is_ready() const
```

Check whether every parameter service endpoint of the remote node is available.

| | |
|-----------|-------------|
| **Returns** | true if all the endpoints are available. |


---

#### `wait_for_service()`

```cpp
bool AsyncParametersClient::wait_for_service(std::chrono::duration<RepT, RatioT> timeout, RatioT>(-1))
```

Block until every parameter service endpoint is available or the timeout expires.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `timeout` | `std::chrono::duration< RepT, RatioT >(-1)` | Maximum total duration to wait across all endpoints (-1 = wait forever). |

| | |
|-----------|-------------|
| **Returns** | true if all endpoints became available, false on timeout. |

