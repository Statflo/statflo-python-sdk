# AccountExternalIdUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**account_id** | **int** |  | 
**provider** | **str** |  | [optional] 
**field_name** | **str** |  | [optional] 
**field_value** | **str** |  | [optional] 
**record_source** | **str** |  | [optional] 
**date_created** | **datetime** |  | [optional] 

## Example

```python
from statflo_python_sdk.models.account_external_id_update import AccountExternalIdUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of AccountExternalIdUpdate from a JSON string
account_external_id_update_instance = AccountExternalIdUpdate.from_json(json)
# print the JSON string representation of the object
print(AccountExternalIdUpdate.to_json())

# convert the object into a dict
account_external_id_update_dict = account_external_id_update_instance.to_dict()
# create an instance of AccountExternalIdUpdate from a dict
account_external_id_update_from_dict = AccountExternalIdUpdate.from_dict(account_external_id_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


