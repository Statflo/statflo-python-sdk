# LocationRqInfoUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**abbreviation** | **str** |  | [optional] 
**store_name** | **str** |  | [optional] 
**store_type** | **str** |  | [optional] 
**location_code** | **str** |  | [optional] 
**channel_name** | **str** |  | [optional] 
**district_name** | **str** |  | [optional] 
**region_name** | **str** |  | [optional] 
**address** | **str** |  | [optional] 
**city** | **str** |  | [optional] 
**state_prov** | **str** |  | [optional] 
**zip_postal** | **str** |  | [optional] 
**country** | **str** |  | [optional] 
**latitude** | **str** |  | [optional] 
**longitude** | **str** |  | [optional] 
**timezone** | **str** |  | [optional] 
**phone_number** | **str** |  | [optional] 
**fax_number** | **str** |  | [optional] 
**email_address** | **str** |  | [optional] 
**notes** | **str** |  | [optional] 

## Example

```python
from statflo_python_sdk.models.location_rq_info_update import LocationRqInfoUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of LocationRqInfoUpdate from a JSON string
location_rq_info_update_instance = LocationRqInfoUpdate.from_json(json)
# print the JSON string representation of the object
print(LocationRqInfoUpdate.to_json())

# convert the object into a dict
location_rq_info_update_dict = location_rq_info_update_instance.to_dict()
# create an instance of LocationRqInfoUpdate from a dict
location_rq_info_update_from_dict = LocationRqInfoUpdate.from_dict(location_rq_info_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


