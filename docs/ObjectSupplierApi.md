# EzmaxApi::ObjectSupplierApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**supplier_batch_download_v1**](ObjectSupplierApi.md#supplier_batch_download_v1) | **POST** /1/object/supplier/{pkiSupplierID}/batchDownload | Download multiples attachments from a Supplier |
| [**supplier_get_attachments_v1**](ObjectSupplierApi.md#supplier_get_attachments_v1) | **GET** /1/object/supplier/{pkiSupplierID}/getAttachments | Retrieve Supplier&#39;s attachments |
| [**supplier_get_communication_count_v1**](ObjectSupplierApi.md#supplier_get_communication_count_v1) | **GET** /1/object/supplier/{pkiSupplierID}/getCommunicationCount | Retrieve Communication count |
| [**supplier_get_communication_list_v1**](ObjectSupplierApi.md#supplier_get_communication_list_v1) | **GET** /1/object/supplier/{pkiSupplierID}/getCommunicationList | Retrieve Communication list |
| [**supplier_get_communicationrecipients_v1**](ObjectSupplierApi.md#supplier_get_communicationrecipients_v1) | **GET** /1/object/supplier/{pkiSupplierID}/getCommunicationrecipients | Retrieve Communication recipients |
| [**supplier_get_communicationsenders_v1**](ObjectSupplierApi.md#supplier_get_communicationsenders_v1) | **GET** /1/object/supplier/{pkiSupplierID}/getCommunicationsenders | Retrieve Communication senders |
| [**supplier_get_documenttypechecklist_v1**](ObjectSupplierApi.md#supplier_get_documenttypechecklist_v1) | **GET** /1/object/supplier/{pkiSupplierID}/getDocumenttypechecklist | Retrieve Document type checklist |
| [**supplier_get_list_v1**](ObjectSupplierApi.md#supplier_get_list_v1) | **GET** /1/object/supplier/getList | Retrieve Supplier list |
| [**supplier_import_into_edmv1**](ObjectSupplierApi.md#supplier_import_into_edmv1) | **POST** /1/object/supplier/{pkiSupplierID}/importIntoEDM | Import attachments into the Supplier |
| [**supplier_sync_documenttypechecklist_v1**](ObjectSupplierApi.md#supplier_sync_documenttypechecklist_v1) | **POST** /1/object/supplier/{pkiSupplierID}/syncDocumenttypechecklist | Synchronize Document type checklist |


## supplier_batch_download_v1

> File supplier_batch_download_v1(pki_supplier_id, supplier_batch_download_v1_request)

Download multiples attachments from a Supplier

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

api_instance = EzmaxApi::ObjectSupplierApi.new
pki_supplier_id = 56 # Integer | 
supplier_batch_download_v1_request = EzmaxApi::SupplierBatchDownloadV1Request.new({a_pki_attachment_id: [1]}) # SupplierBatchDownloadV1Request | 

begin
  # Download multiples attachments from a Supplier
  result = api_instance.supplier_batch_download_v1(pki_supplier_id, supplier_batch_download_v1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_batch_download_v1: #{e}"
end
```

#### Using the supplier_batch_download_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> supplier_batch_download_v1_with_http_info(pki_supplier_id, supplier_batch_download_v1_request)

```ruby
begin
  # Download multiples attachments from a Supplier
  data, status_code, headers = api_instance.supplier_batch_download_v1_with_http_info(pki_supplier_id, supplier_batch_download_v1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_batch_download_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_supplier_id** | **Integer** |  |  |
| **supplier_batch_download_v1_request** | [**SupplierBatchDownloadV1Request**](SupplierBatchDownloadV1Request.md) |  |  |

### Return type

**File**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/zip, text/xml, application/json


## supplier_get_attachments_v1

> <SupplierGetAttachmentsV1Response> supplier_get_attachments_v1(pki_supplier_id)

Retrieve Supplier's attachments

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

api_instance = EzmaxApi::ObjectSupplierApi.new
pki_supplier_id = 56 # Integer | 

begin
  # Retrieve Supplier's attachments
  result = api_instance.supplier_get_attachments_v1(pki_supplier_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_attachments_v1: #{e}"
end
```

#### Using the supplier_get_attachments_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SupplierGetAttachmentsV1Response>, Integer, Hash)> supplier_get_attachments_v1_with_http_info(pki_supplier_id)

```ruby
begin
  # Retrieve Supplier's attachments
  data, status_code, headers = api_instance.supplier_get_attachments_v1_with_http_info(pki_supplier_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SupplierGetAttachmentsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_attachments_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_supplier_id** | **Integer** |  |  |

### Return type

[**SupplierGetAttachmentsV1Response**](SupplierGetAttachmentsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## supplier_get_communication_count_v1

> <SupplierGetCommunicationCountV1Response> supplier_get_communication_count_v1(pki_supplier_id)

Retrieve Communication count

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

api_instance = EzmaxApi::ObjectSupplierApi.new
pki_supplier_id = 56 # Integer | 

begin
  # Retrieve Communication count
  result = api_instance.supplier_get_communication_count_v1(pki_supplier_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_communication_count_v1: #{e}"
end
```

#### Using the supplier_get_communication_count_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SupplierGetCommunicationCountV1Response>, Integer, Hash)> supplier_get_communication_count_v1_with_http_info(pki_supplier_id)

```ruby
begin
  # Retrieve Communication count
  data, status_code, headers = api_instance.supplier_get_communication_count_v1_with_http_info(pki_supplier_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SupplierGetCommunicationCountV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_communication_count_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_supplier_id** | **Integer** |  |  |

### Return type

[**SupplierGetCommunicationCountV1Response**](SupplierGetCommunicationCountV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## supplier_get_communication_list_v1

> <SupplierGetCommunicationListV1Response> supplier_get_communication_list_v1(pki_supplier_id)

Retrieve Communication list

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

api_instance = EzmaxApi::ObjectSupplierApi.new
pki_supplier_id = 56 # Integer | 

begin
  # Retrieve Communication list
  result = api_instance.supplier_get_communication_list_v1(pki_supplier_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_communication_list_v1: #{e}"
end
```

#### Using the supplier_get_communication_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SupplierGetCommunicationListV1Response>, Integer, Hash)> supplier_get_communication_list_v1_with_http_info(pki_supplier_id)

```ruby
begin
  # Retrieve Communication list
  data, status_code, headers = api_instance.supplier_get_communication_list_v1_with_http_info(pki_supplier_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SupplierGetCommunicationListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_communication_list_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_supplier_id** | **Integer** |  |  |

### Return type

[**SupplierGetCommunicationListV1Response**](SupplierGetCommunicationListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## supplier_get_communicationrecipients_v1

> <SupplierGetCommunicationrecipientsV1Response> supplier_get_communicationrecipients_v1(pki_supplier_id)

Retrieve Communication recipients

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

api_instance = EzmaxApi::ObjectSupplierApi.new
pki_supplier_id = 56 # Integer | 

begin
  # Retrieve Communication recipients
  result = api_instance.supplier_get_communicationrecipients_v1(pki_supplier_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_communicationrecipients_v1: #{e}"
end
```

#### Using the supplier_get_communicationrecipients_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SupplierGetCommunicationrecipientsV1Response>, Integer, Hash)> supplier_get_communicationrecipients_v1_with_http_info(pki_supplier_id)

```ruby
begin
  # Retrieve Communication recipients
  data, status_code, headers = api_instance.supplier_get_communicationrecipients_v1_with_http_info(pki_supplier_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SupplierGetCommunicationrecipientsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_communicationrecipients_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_supplier_id** | **Integer** |  |  |

### Return type

[**SupplierGetCommunicationrecipientsV1Response**](SupplierGetCommunicationrecipientsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## supplier_get_communicationsenders_v1

> <SupplierGetCommunicationsendersV1Response> supplier_get_communicationsenders_v1(pki_supplier_id)

Retrieve Communication senders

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

api_instance = EzmaxApi::ObjectSupplierApi.new
pki_supplier_id = 56 # Integer | 

begin
  # Retrieve Communication senders
  result = api_instance.supplier_get_communicationsenders_v1(pki_supplier_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_communicationsenders_v1: #{e}"
end
```

#### Using the supplier_get_communicationsenders_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SupplierGetCommunicationsendersV1Response>, Integer, Hash)> supplier_get_communicationsenders_v1_with_http_info(pki_supplier_id)

```ruby
begin
  # Retrieve Communication senders
  data, status_code, headers = api_instance.supplier_get_communicationsenders_v1_with_http_info(pki_supplier_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SupplierGetCommunicationsendersV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_communicationsenders_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_supplier_id** | **Integer** |  |  |

### Return type

[**SupplierGetCommunicationsendersV1Response**](SupplierGetCommunicationsendersV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## supplier_get_documenttypechecklist_v1

> <SupplierGetDocumenttypechecklistV1Response> supplier_get_documenttypechecklist_v1(pki_supplier_id)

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

api_instance = EzmaxApi::ObjectSupplierApi.new
pki_supplier_id = 56 # Integer | 

begin
  # Retrieve Document type checklist
  result = api_instance.supplier_get_documenttypechecklist_v1(pki_supplier_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_documenttypechecklist_v1: #{e}"
end
```

#### Using the supplier_get_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SupplierGetDocumenttypechecklistV1Response>, Integer, Hash)> supplier_get_documenttypechecklist_v1_with_http_info(pki_supplier_id)

```ruby
begin
  # Retrieve Document type checklist
  data, status_code, headers = api_instance.supplier_get_documenttypechecklist_v1_with_http_info(pki_supplier_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SupplierGetDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_supplier_id** | **Integer** |  |  |

### Return type

[**SupplierGetDocumenttypechecklistV1Response**](SupplierGetDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## supplier_get_list_v1

> <SupplierGetListV1Response> supplier_get_list_v1(opts)

Retrieve Supplier list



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

api_instance = EzmaxApi::ObjectSupplierApi.new
opts = {
  e_order_by: 'pkiSupplierID_ASC', # String | Specify how you want the results to be sorted
  i_row_max: 56, # Integer | 
  i_row_offset: 56, # Integer | 
  accept_language: EzmaxApi::HeaderAcceptLanguage::, # HeaderAcceptLanguage | 
  s_filter: 's_filter_example' # String | 
}

begin
  # Retrieve Supplier list
  result = api_instance.supplier_get_list_v1(opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_list_v1: #{e}"
end
```

#### Using the supplier_get_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SupplierGetListV1Response>, Integer, Hash)> supplier_get_list_v1_with_http_info(opts)

```ruby
begin
  # Retrieve Supplier list
  data, status_code, headers = api_instance.supplier_get_list_v1_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SupplierGetListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_get_list_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **e_order_by** | **String** | Specify how you want the results to be sorted | [optional] |
| **i_row_max** | **Integer** |  | [optional] |
| **i_row_offset** | **Integer** |  | [optional][default to 0] |
| **accept_language** | [**HeaderAcceptLanguage**](.md) |  | [optional] |
| **s_filter** | **String** |  | [optional] |

### Return type

[**SupplierGetListV1Response**](SupplierGetListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet


## supplier_import_into_edmv1

> <SupplierImportIntoEDMV1Response> supplier_import_into_edmv1(pki_supplier_id, supplier_import_into_edmv1_request)

Import attachments into the Supplier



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

api_instance = EzmaxApi::ObjectSupplierApi.new
pki_supplier_id = 56 # Integer | 
supplier_import_into_edmv1_request = EzmaxApi::SupplierImportIntoEDMV1Request.new({a_obj_attachment: [EzmaxApi::CustomAttachmentImportIntoEDMRequest.new({e_attachment_source: 'Attachment', s_attachment_name: 'Document.pdf', s_attachment_category: 'Inscription', e_attachment_privacy: EzmaxApi::FieldEAttachmentPrivacy::ALL})]}) # SupplierImportIntoEDMV1Request | 

begin
  # Import attachments into the Supplier
  result = api_instance.supplier_import_into_edmv1(pki_supplier_id, supplier_import_into_edmv1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_import_into_edmv1: #{e}"
end
```

#### Using the supplier_import_into_edmv1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SupplierImportIntoEDMV1Response>, Integer, Hash)> supplier_import_into_edmv1_with_http_info(pki_supplier_id, supplier_import_into_edmv1_request)

```ruby
begin
  # Import attachments into the Supplier
  data, status_code, headers = api_instance.supplier_import_into_edmv1_with_http_info(pki_supplier_id, supplier_import_into_edmv1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SupplierImportIntoEDMV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_import_into_edmv1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_supplier_id** | **Integer** |  |  |
| **supplier_import_into_edmv1_request** | [**SupplierImportIntoEDMV1Request**](SupplierImportIntoEDMV1Request.md) |  |  |

### Return type

[**SupplierImportIntoEDMV1Response**](SupplierImportIntoEDMV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## supplier_sync_documenttypechecklist_v1

> <SupplierSyncDocumenttypechecklistV1Response> supplier_sync_documenttypechecklist_v1(pki_supplier_id, opts)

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

api_instance = EzmaxApi::ObjectSupplierApi.new
pki_supplier_id = 56 # Integer | 
opts = {
  body: { ... } # Object | 
}

begin
  # Synchronize Document type checklist
  result = api_instance.supplier_sync_documenttypechecklist_v1(pki_supplier_id, opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_sync_documenttypechecklist_v1: #{e}"
end
```

#### Using the supplier_sync_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SupplierSyncDocumenttypechecklistV1Response>, Integer, Hash)> supplier_sync_documenttypechecklist_v1_with_http_info(pki_supplier_id, opts)

```ruby
begin
  # Synchronize Document type checklist
  data, status_code, headers = api_instance.supplier_sync_documenttypechecklist_v1_with_http_info(pki_supplier_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SupplierSyncDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSupplierApi->supplier_sync_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_supplier_id** | **Integer** |  |  |
| **body** | **Object** |  | [optional] |

### Return type

[**SupplierSyncDocumenttypechecklistV1Response**](SupplierSyncDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

