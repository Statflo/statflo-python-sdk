# MessageActivityUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_to** | **str** |  | [optional] 
**message_from** | **str** |  | [optional] 
**subject** | **str** |  | [optional] 
**message_id** | **int** |  | [optional] 
**user_id** | **int** |  | [optional] 
**action_taken** | **str** |  | [optional] 
**message_template_id** | **str** |  | [optional] 
**source** | **str** |  | [optional] 
**id** | **int** |  | 
**type** | **int** |  | 
**account_id** | **str** |  | 
**date_added** | **datetime** |  | 
**date_created** | **datetime** |  | 
**date_updated** | **datetime** |  | 
**record_source** | **str** |  | [optional] 
**record_owned** | **int** |  | [optional] 

## Example

```python
from statflo_python_sdk.models.message_activity_update import MessageActivityUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of MessageActivityUpdate from a JSON string
message_activity_update_instance = MessageActivityUpdate.from_json(json)
# print the JSON string representation of the object
print(MessageActivityUpdate.to_json())

# convert the object into a dict
message_activity_update_dict = message_activity_update_instance.to_dict()
# create an instance of MessageActivityUpdate from a dict
message_activity_update_from_dict = MessageActivityUpdate.from_dict(message_activity_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


