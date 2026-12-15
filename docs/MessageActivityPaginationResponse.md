# MessageActivityPaginationResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[MessageActivity]**](MessageActivity.md) |  | [optional] 
**pagination** | [**Pagination**](Pagination.md) |  | [optional] 
**aggregations** | **Dict[str, object]** |  | [optional] 

## Example

```python
from statflo_python_sdk.models.message_activity_pagination_response import MessageActivityPaginationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MessageActivityPaginationResponse from a JSON string
message_activity_pagination_response_instance = MessageActivityPaginationResponse.from_json(json)
# print the JSON string representation of the object
print(MessageActivityPaginationResponse.to_json())

# convert the object into a dict
message_activity_pagination_response_dict = message_activity_pagination_response_instance.to_dict()
# create an instance of MessageActivityPaginationResponse from a dict
message_activity_pagination_response_from_dict = MessageActivityPaginationResponse.from_dict(message_activity_pagination_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


