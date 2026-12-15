# AccountExternalId


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**dealer** | [**Dealer**](Dealer.md) |  | 
**account** | [**Account**](Account.md) |  | 
**provider** | **str** |  | [optional] 
**field_name** | **str** |  | [optional] 
**field_value** | **str** |  | [optional] 
**record_source** | **str** |  | [optional] [default to 'api']
**date_created** | **datetime** |  | [optional] 

## Example

```python
from statflo_python_sdk.models.account_external_id import AccountExternalId

# TODO update the JSON string below
json = "{}"
# create an instance of AccountExternalId from a JSON string
account_external_id_instance = AccountExternalId.from_json(json)
# print the JSON string representation of the object
print(AccountExternalId.to_json())

# convert the object into a dict
account_external_id_dict = account_external_id_instance.to_dict()
# create an instance of AccountExternalId from a dict
account_external_id_from_dict = AccountExternalId.from_dict(account_external_id_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


