# EzmaxApi::ObjectCustomertemplateApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**customertemplate_get_documenttypechecklist_v1**](ObjectCustomertemplateApi.md#customertemplate_get_documenttypechecklist_v1) | **GET** /1/object/customertemplate/{pkiCustomertemplateID}/getDocumenttypechecklist | Retrieve Document type checklist |
| [**customertemplate_sync_documenttypechecklist_v1**](ObjectCustomertemplateApi.md#customertemplate_sync_documenttypechecklist_v1) | **POST** /1/object/customertemplate/{pkiCustomertemplateID}/syncDocumenttypechecklist | Synchronize Document type checklist |


## customertemplate_get_documenttypechecklist_v1

> <CustomertemplateGetDocumenttypechecklistV1Response> customertemplate_get_documenttypechecklist_v1(pki_customertemplate_id)

Retrieve Document type checklist

### Examples

```ruby
require 'time'
require 'Ezmaxapi'
# setup authorization
EzmaxApi.configure do |config|
  # Configure API key authorization: Authorization
  config.api_key['Authorization'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['Authorization'] = 'Bearer'
end

api_instance = EzmaxApi::ObjectCustomertemplateApi.new
pki_customertemplate_id = 56 # Integer | 

begin
  # Retrieve Document type checklist
  result = api_instance.customertemplate_get_documenttypechecklist_v1(pki_customertemplate_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectCustomertemplateApi->customertemplate_get_documenttypechecklist_v1: #{e}"
end
```

#### Using the customertemplate_get_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomertemplateGetDocumenttypechecklistV1Response>, Integer, Hash)> customertemplate_get_documenttypechecklist_v1_with_http_info(pki_customertemplate_id)

```ruby
begin
  # Retrieve Document type checklist
  data, status_code, headers = api_instance.customertemplate_get_documenttypechecklist_v1_with_http_info(pki_customertemplate_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomertemplateGetDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectCustomertemplateApi->customertemplate_get_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_customertemplate_id** | **Integer** |  |  |

### Return type

[**CustomertemplateGetDocumenttypechecklistV1Response**](CustomertemplateGetDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## customertemplate_sync_documenttypechecklist_v1

> <CustomertemplateSyncDocumenttypechecklistV1Response> customertemplate_sync_documenttypechecklist_v1(pki_customertemplate_id, opts)

Synchronize Document type checklist

### Examples

```ruby
require 'time'
require 'Ezmaxapi'
# setup authorization
EzmaxApi.configure do |config|
  # Configure API key authorization: Authorization
  config.api_key['Authorization'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['Authorization'] = 'Bearer'
end

api_instance = EzmaxApi::ObjectCustomertemplateApi.new
pki_customertemplate_id = 56 # Integer | 
opts = {
  body: { ... } # Object | 
}

begin
  # Synchronize Document type checklist
  result = api_instance.customertemplate_sync_documenttypechecklist_v1(pki_customertemplate_id, opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectCustomertemplateApi->customertemplate_sync_documenttypechecklist_v1: #{e}"
end
```

#### Using the customertemplate_sync_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomertemplateSyncDocumenttypechecklistV1Response>, Integer, Hash)> customertemplate_sync_documenttypechecklist_v1_with_http_info(pki_customertemplate_id, opts)

```ruby
begin
  # Synchronize Document type checklist
  data, status_code, headers = api_instance.customertemplate_sync_documenttypechecklist_v1_with_http_info(pki_customertemplate_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomertemplateSyncDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectCustomertemplateApi->customertemplate_sync_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_customertemplate_id** | **Integer** |  |  |
| **body** | **Object** |  | [optional] |

### Return type

[**CustomertemplateSyncDocumenttypechecklistV1Response**](CustomertemplateSyncDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

