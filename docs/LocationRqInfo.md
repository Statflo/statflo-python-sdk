# LocationRqInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**dealer** | [**Dealer**](Dealer.md) |  | 
**store_id** | **str** |  | [optional] 
**iq_company_id** | **str** |  | [optional] 
**carrier** | **int** |  | [optional] 
**csv_source** | **str** |  | [optional] 
**date_added** | **datetime** |  | [optional] 
**date_updated** | **datetime** |  | [optional] 
**abbreviation** | **str** |  | [optional] 
**store_name** | **str** |  | [optional] 
**store_type** | **str** |  | [optional] 
**location_code** | **str** |  | [optional] 
**location_entity_id** | **str** |  | [optional] 
**channel_name** | **str** |  | [optional] 
**district_name** | **str** |  | [optional] 
**region_name** | **str** |  | [optional] 
**address** | **str** |  | [optional] 
**address_verified** | **str** |  | [optional] 
**city** | **str** |  | [optional] 
**state_prov** | **str** |  | [optional] 
**zip_postal** | **str** |  | [optional] 
**country** | **str** |  | [optional] 
**latitude** | **str** |  | [optional] 
**longitude** | **str** |  | [optional] 
**timezone** | **str** |  | [optional] 
**adjust_dst** | **str** |  | [optional] 
**phone_number** | **str** |  | [optional] 
**fax_number** | **str** |  | [optional] 
**email_address** | **str** |  | [optional] 
**use_location_email** | **str** |  | [optional] 
**hide_customer_address** | **str** |  | [optional] 
**disabled** | **bool** |  | [optional] 
**date_last_status_changed** | **datetime** |  | [optional] 
**relocation_date** | **str** |  | [optional] 
**manager_employee_id** | **str** |  | [optional] 
**manager_commissionable** | **str** |  | [optional] 
**staff_level** | **str** |  | [optional] 
**square_footage** | **int** |  | [optional] 
**notes** | **str** |  | [optional] 
**gl_code** | **str** |  | [optional] 
**bank_details** | **str** |  | [optional] 
**cash_policy** | **str** |  | [optional] 
**max_cash_drawer** | **str** |  | [optional] 
**deposit_taken** | **str** |  | [optional] 
**taxes** | **str** |  | [optional] 
**property_taxes** | **str** |  | [optional] 
**rent** | **str** |  | [optional] 
**other_charges** | **str** |  | [optional] 
**insurance_company** | **str** |  | [optional] 
**insurance_amount** | **str** |  | [optional] 
**landlord_name** | **str** |  | [optional] 
**landlord_notes** | **str** |  | [optional] 
**lease_start_date** | **str** |  | [optional] 
**lease_end_date** | **str** |  | [optional] 
**lease_notes** | **str** |  | [optional] 
**sale_invoice_comment** | **str** |  | [optional] 
**comment_on_oe** | **str** |  | [optional] 
**paw_on_oe** | **str** |  | [optional] 
**phone_on_oe** | **str** |  | [optional] 
**serial_on_oe** | **str** |  | [optional] 

## Example

```python
from statflo_python_sdk.models.location_rq_info import LocationRqInfo

# TODO update the JSON string below
json = "{}"
# create an instance of LocationRqInfo from a JSON string
location_rq_info_instance = LocationRqInfo.from_json(json)
# print the JSON string representation of the object
print(LocationRqInfo.to_json())

# convert the object into a dict
location_rq_info_dict = location_rq_info_instance.to_dict()
# create an instance of LocationRqInfo from a dict
location_rq_info_from_dict = LocationRqInfo.from_dict(location_rq_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


