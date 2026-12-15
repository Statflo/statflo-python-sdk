# AccountExternalIdCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**account_id** | **int** |  | 
**provider** | **str** |  | 
**field_name** | **str** |  | 
**field_value** | **str** |  | 
**record_source** | **str** |  | [optional] [default to 'api']
**date_created** | **datetime** |  | [optional] 

## Example

```python
from statflo_python_sdk.models.account_external_id_create import AccountExternalIdCreate

# TODO update the JSON string below
json = "{}"
# create an instance of AccountExternalIdCreate from a JSON string
account_external_id_create_instance = AccountExternalIdCreate.from_json(json)
# print the JSON string representation of the object
print(AccountExternalIdCreate.to_json())

# convert the object into a dict
account_external_id_create_dict = account_external_id_create_instance.to_dict()
# create an instance of AccountExternalIdCreate from a dict
account_external_id_create_from_dict = AccountExternalIdCreate.from_dict(account_external_id_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


