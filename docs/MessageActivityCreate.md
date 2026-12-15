# MessageActivityCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_to** | **str** |  | 
**message_from** | **str** |  | 
**subject** | **str** |  | 
**message_id** | **int** |  | 
**user_id** | **int** |  | 
**action_taken** | **str** |  | 
**message_template_id** | **str** |  | [optional] 
**source** | **str** |  | [optional] 
**id** | **int** |  | 
**type** | **int** |  | 
**account_id** | **str** |  | 
**date_added** | **datetime** |  | 
**date_created** | **datetime** |  | 
**date_updated** | **datetime** |  | 
**record_source** | **str** |  | [optional] 
**record_owned** | **int** |  | [optional] [default to 1]

## Example

```python
from statflo_python_sdk.models.message_activity_create import MessageActivityCreate

# TODO update the JSON string below
json = "{}"
# create an instance of MessageActivityCreate from a JSON string
message_activity_create_instance = MessageActivityCreate.from_json(json)
# print the JSON string representation of the object
print(MessageActivityCreate.to_json())

# convert the object into a dict
message_activity_create_dict = message_activity_create_instance.to_dict()
# create an instance of MessageActivityCreate from a dict
message_activity_create_from_dict = MessageActivityCreate.from_dict(message_activity_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


