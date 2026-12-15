# LocationRqInfoPaginationResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[LocationRqInfo]**](LocationRqInfo.md) |  | [optional] 
**pagination** | [**Pagination**](Pagination.md) |  | [optional] 
**aggregations** | **Dict[str, object]** |  | [optional] 

## Example

```python
from statflo_python_sdk.models.location_rq_info_pagination_response import LocationRqInfoPaginationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LocationRqInfoPaginationResponse from a JSON string
location_rq_info_pagination_response_instance = LocationRqInfoPaginationResponse.from_json(json)
# print the JSON string representation of the object
print(LocationRqInfoPaginationResponse.to_json())

# convert the object into a dict
location_rq_info_pagination_response_dict = location_rq_info_pagination_response_instance.to_dict()
# create an instance of LocationRqInfoPaginationResponse from a dict
location_rq_info_pagination_response_from_dict = LocationRqInfoPaginationResponse.from_dict(location_rq_info_pagination_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


