# MessageActivity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_to** | **str** |  | [optional] 
**message_from** | **str** |  | [optional] 
**subject** | **str** |  | [optional] 
**message** | [**Message**](Message.md) |  | 
**action_taken** | **str** |  | [optional] 
**message_template** | [**MessageTemplate**](MessageTemplate.md) |  | 
**source** | **str** |  | [optional] 
**id** | **int** |  | 
**type** | **int** |  | 
**user** | [**User**](User.md) |  | 
**dealer** | [**Dealer**](Dealer.md) |  | 
**account_id** | **str** |  | 
**date_added** | **datetime** |  | 
**date_created** | **datetime** |  | 
**date_updated** | **datetime** |  | 
**record_source** | **str** |  | [optional] 
**record_owned** | **int** |  | [optional] [default to 1]

## Example

```python
from statflo_python_sdk.models.message_activity import MessageActivity

# TODO update the JSON string below
json = "{}"
# create an instance of MessageActivity from a JSON string
message_activity_instance = MessageActivity.from_json(json)
# print the JSON string representation of the object
print(MessageActivity.to_json())

# convert the object into a dict
message_activity_dict = message_activity_instance.to_dict()
# create an instance of MessageActivity from a dict
message_activity_from_dict = MessageActivity.from_dict(message_activity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


