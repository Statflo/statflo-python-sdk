# AccountExternalIdPaginationResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AccountExternalId]**](AccountExternalId.md) |  | [optional] 
**pagination** | [**Pagination**](Pagination.md) |  | [optional] 
**aggregations** | **Dict[str, object]** |  | [optional] 

## Example

```python
from statflo_python_sdk.models.account_external_id_pagination_response import AccountExternalIdPaginationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AccountExternalIdPaginationResponse from a JSON string
account_external_id_pagination_response_instance = AccountExternalIdPaginationResponse.from_json(json)
# print the JSON string representation of the object
print(AccountExternalIdPaginationResponse.to_json())

# convert the object into a dict
account_external_id_pagination_response_dict = account_external_id_pagination_response_instance.to_dict()
# create an instance of AccountExternalIdPaginationResponse from a dict
account_external_id_pagination_response_from_dict = AccountExternalIdPaginationResponse.from_dict(account_external_id_pagination_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


