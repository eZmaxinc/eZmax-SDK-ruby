# EzmaxApi::ObjectElectronicfundstransferApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**electronicfundstransfer_batch_download_v1**](ObjectElectronicfundstransferApi.md#electronicfundstransfer_batch_download_v1) | **POST** /1/object/electronicfundstransfer/{pkiElectronicfundstransferID}/batchDownload | Download multiples attachments from an Electronicfundstransfer |
| [**electronicfundstransfer_get_attachments_v1**](ObjectElectronicfundstransferApi.md#electronicfundstransfer_get_attachments_v1) | **GET** /1/object/electronicfundstransfer/{pkiElectronicfundstransferID}/getAttachments | Retrieve Electronicfundstransfer&#39;s attachments |
| [**electronicfundstransfer_get_communication_count_v1**](ObjectElectronicfundstransferApi.md#electronicfundstransfer_get_communication_count_v1) | **GET** /1/object/electronicfundstransfer/{pkiElectronicfundstransferID}/getCommunicationCount | Retrieve Communication count |
| [**electronicfundstransfer_get_communication_list_v1**](ObjectElectronicfundstransferApi.md#electronicfundstransfer_get_communication_list_v1) | **GET** /1/object/electronicfundstransfer/{pkiElectronicfundstransferID}/getCommunicationList | Retrieve Communication list |
| [**electronicfundstransfer_get_communicationrecipients_v1**](ObjectElectronicfundstransferApi.md#electronicfundstransfer_get_communicationrecipients_v1) | **GET** /1/object/electronicfundstransfer/{pkiElectronicfundstransferID}/getCommunicationrecipients | Retrieve Electronicfundstransfer&#39;s Communicationrecipient |
| [**electronicfundstransfer_get_communicationsenders_v1**](ObjectElectronicfundstransferApi.md#electronicfundstransfer_get_communicationsenders_v1) | **GET** /1/object/electronicfundstransfer/{pkiElectronicfundstransferID}/getCommunicationsenders | Retrieve Electronicfundstransfer&#39;s Communicationsender |
| [**electronicfundstransfer_get_documenttypechecklist_v1**](ObjectElectronicfundstransferApi.md#electronicfundstransfer_get_documenttypechecklist_v1) | **GET** /1/object/electronicfundstransfer/{pkiElectronicfundstransferID}/getDocumenttypechecklist | Retrieve Document type checklist |
| [**electronicfundstransfer_get_list_v1**](ObjectElectronicfundstransferApi.md#electronicfundstransfer_get_list_v1) | **GET** /1/object/electronicfundstransfer/getList | Retrieve Electronicfundstransfer list |
| [**electronicfundstransfer_import_into_edmv1**](ObjectElectronicfundstransferApi.md#electronicfundstransfer_import_into_edmv1) | **POST** /1/object/electronicfundstransfer/{pkiElectronicfundstransferID}/importIntoEDM | Import attachments into the Electronicfundstransfer |
| [**electronicfundstransfer_sync_documenttypechecklist_v1**](ObjectElectronicfundstransferApi.md#electronicfundstransfer_sync_documenttypechecklist_v1) | **POST** /1/object/electronicfundstransfer/{pkiElectronicfundstransferID}/syncDocumenttypechecklist | Synchronize Document type checklist |


## electronicfundstransfer_batch_download_v1

> File electronicfundstransfer_batch_download_v1(pki_electronicfundstransfer_id, electronicfundstransfer_batch_download_v1_request)

Download multiples attachments from an Electronicfundstransfer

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

api_instance = EzmaxApi::ObjectElectronicfundstransferApi.new
pki_electronicfundstransfer_id = 56 # Integer | 
electronicfundstransfer_batch_download_v1_request = EzmaxApi::ElectronicfundstransferBatchDownloadV1Request.new({a_pki_attachment_id: [1]}) # ElectronicfundstransferBatchDownloadV1Request | 

begin
  # Download multiples attachments from an Electronicfundstransfer
  result = api_instance.electronicfundstransfer_batch_download_v1(pki_electronicfundstransfer_id, electronicfundstransfer_batch_download_v1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_batch_download_v1: #{e}"
end
```

#### Using the electronicfundstransfer_batch_download_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> electronicfundstransfer_batch_download_v1_with_http_info(pki_electronicfundstransfer_id, electronicfundstransfer_batch_download_v1_request)

```ruby
begin
  # Download multiples attachments from an Electronicfundstransfer
  data, status_code, headers = api_instance.electronicfundstransfer_batch_download_v1_with_http_info(pki_electronicfundstransfer_id, electronicfundstransfer_batch_download_v1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_batch_download_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_electronicfundstransfer_id** | **Integer** |  |  |
| **electronicfundstransfer_batch_download_v1_request** | [**ElectronicfundstransferBatchDownloadV1Request**](ElectronicfundstransferBatchDownloadV1Request.md) |  |  |

### Return type

**File**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/zip, text/xml, application/json


## electronicfundstransfer_get_attachments_v1

> <ElectronicfundstransferGetAttachmentsV1Response> electronicfundstransfer_get_attachments_v1(pki_electronicfundstransfer_id)

Retrieve Electronicfundstransfer's attachments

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

api_instance = EzmaxApi::ObjectElectronicfundstransferApi.new
pki_electronicfundstransfer_id = 56 # Integer | 

begin
  # Retrieve Electronicfundstransfer's attachments
  result = api_instance.electronicfundstransfer_get_attachments_v1(pki_electronicfundstransfer_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_attachments_v1: #{e}"
end
```

#### Using the electronicfundstransfer_get_attachments_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ElectronicfundstransferGetAttachmentsV1Response>, Integer, Hash)> electronicfundstransfer_get_attachments_v1_with_http_info(pki_electronicfundstransfer_id)

```ruby
begin
  # Retrieve Electronicfundstransfer's attachments
  data, status_code, headers = api_instance.electronicfundstransfer_get_attachments_v1_with_http_info(pki_electronicfundstransfer_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ElectronicfundstransferGetAttachmentsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_attachments_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_electronicfundstransfer_id** | **Integer** |  |  |

### Return type

[**ElectronicfundstransferGetAttachmentsV1Response**](ElectronicfundstransferGetAttachmentsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## electronicfundstransfer_get_communication_count_v1

> <ElectronicfundstransferGetCommunicationCountV1Response> electronicfundstransfer_get_communication_count_v1(pki_electronicfundstransfer_id)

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

api_instance = EzmaxApi::ObjectElectronicfundstransferApi.new
pki_electronicfundstransfer_id = 56 # Integer | 

begin
  # Retrieve Communication count
  result = api_instance.electronicfundstransfer_get_communication_count_v1(pki_electronicfundstransfer_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_communication_count_v1: #{e}"
end
```

#### Using the electronicfundstransfer_get_communication_count_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ElectronicfundstransferGetCommunicationCountV1Response>, Integer, Hash)> electronicfundstransfer_get_communication_count_v1_with_http_info(pki_electronicfundstransfer_id)

```ruby
begin
  # Retrieve Communication count
  data, status_code, headers = api_instance.electronicfundstransfer_get_communication_count_v1_with_http_info(pki_electronicfundstransfer_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ElectronicfundstransferGetCommunicationCountV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_communication_count_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_electronicfundstransfer_id** | **Integer** |  |  |

### Return type

[**ElectronicfundstransferGetCommunicationCountV1Response**](ElectronicfundstransferGetCommunicationCountV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## electronicfundstransfer_get_communication_list_v1

> <ElectronicfundstransferGetCommunicationListV1Response> electronicfundstransfer_get_communication_list_v1(pki_electronicfundstransfer_id)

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

api_instance = EzmaxApi::ObjectElectronicfundstransferApi.new
pki_electronicfundstransfer_id = 56 # Integer | 

begin
  # Retrieve Communication list
  result = api_instance.electronicfundstransfer_get_communication_list_v1(pki_electronicfundstransfer_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_communication_list_v1: #{e}"
end
```

#### Using the electronicfundstransfer_get_communication_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ElectronicfundstransferGetCommunicationListV1Response>, Integer, Hash)> electronicfundstransfer_get_communication_list_v1_with_http_info(pki_electronicfundstransfer_id)

```ruby
begin
  # Retrieve Communication list
  data, status_code, headers = api_instance.electronicfundstransfer_get_communication_list_v1_with_http_info(pki_electronicfundstransfer_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ElectronicfundstransferGetCommunicationListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_communication_list_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_electronicfundstransfer_id** | **Integer** |  |  |

### Return type

[**ElectronicfundstransferGetCommunicationListV1Response**](ElectronicfundstransferGetCommunicationListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## electronicfundstransfer_get_communicationrecipients_v1

> <ElectronicfundstransferGetCommunicationrecipientsV1Response> electronicfundstransfer_get_communicationrecipients_v1(pki_electronicfundstransfer_id)

Retrieve Electronicfundstransfer's Communicationrecipient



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

api_instance = EzmaxApi::ObjectElectronicfundstransferApi.new
pki_electronicfundstransfer_id = 56 # Integer | 

begin
  # Retrieve Electronicfundstransfer's Communicationrecipient
  result = api_instance.electronicfundstransfer_get_communicationrecipients_v1(pki_electronicfundstransfer_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_communicationrecipients_v1: #{e}"
end
```

#### Using the electronicfundstransfer_get_communicationrecipients_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ElectronicfundstransferGetCommunicationrecipientsV1Response>, Integer, Hash)> electronicfundstransfer_get_communicationrecipients_v1_with_http_info(pki_electronicfundstransfer_id)

```ruby
begin
  # Retrieve Electronicfundstransfer's Communicationrecipient
  data, status_code, headers = api_instance.electronicfundstransfer_get_communicationrecipients_v1_with_http_info(pki_electronicfundstransfer_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ElectronicfundstransferGetCommunicationrecipientsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_communicationrecipients_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_electronicfundstransfer_id** | **Integer** |  |  |

### Return type

[**ElectronicfundstransferGetCommunicationrecipientsV1Response**](ElectronicfundstransferGetCommunicationrecipientsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## electronicfundstransfer_get_communicationsenders_v1

> <ElectronicfundstransferGetCommunicationsendersV1Response> electronicfundstransfer_get_communicationsenders_v1(pki_electronicfundstransfer_id)

Retrieve Electronicfundstransfer's Communicationsender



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

api_instance = EzmaxApi::ObjectElectronicfundstransferApi.new
pki_electronicfundstransfer_id = 56 # Integer | 

begin
  # Retrieve Electronicfundstransfer's Communicationsender
  result = api_instance.electronicfundstransfer_get_communicationsenders_v1(pki_electronicfundstransfer_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_communicationsenders_v1: #{e}"
end
```

#### Using the electronicfundstransfer_get_communicationsenders_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ElectronicfundstransferGetCommunicationsendersV1Response>, Integer, Hash)> electronicfundstransfer_get_communicationsenders_v1_with_http_info(pki_electronicfundstransfer_id)

```ruby
begin
  # Retrieve Electronicfundstransfer's Communicationsender
  data, status_code, headers = api_instance.electronicfundstransfer_get_communicationsenders_v1_with_http_info(pki_electronicfundstransfer_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ElectronicfundstransferGetCommunicationsendersV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_communicationsenders_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_electronicfundstransfer_id** | **Integer** |  |  |

### Return type

[**ElectronicfundstransferGetCommunicationsendersV1Response**](ElectronicfundstransferGetCommunicationsendersV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## electronicfundstransfer_get_documenttypechecklist_v1

> <ElectronicfundstransferGetDocumenttypechecklistV1Response> electronicfundstransfer_get_documenttypechecklist_v1(pki_electronicfundstransfer_id)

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

api_instance = EzmaxApi::ObjectElectronicfundstransferApi.new
pki_electronicfundstransfer_id = 56 # Integer | 

begin
  # Retrieve Document type checklist
  result = api_instance.electronicfundstransfer_get_documenttypechecklist_v1(pki_electronicfundstransfer_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_documenttypechecklist_v1: #{e}"
end
```

#### Using the electronicfundstransfer_get_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ElectronicfundstransferGetDocumenttypechecklistV1Response>, Integer, Hash)> electronicfundstransfer_get_documenttypechecklist_v1_with_http_info(pki_electronicfundstransfer_id)

```ruby
begin
  # Retrieve Document type checklist
  data, status_code, headers = api_instance.electronicfundstransfer_get_documenttypechecklist_v1_with_http_info(pki_electronicfundstransfer_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ElectronicfundstransferGetDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_electronicfundstransfer_id** | **Integer** |  |  |

### Return type

[**ElectronicfundstransferGetDocumenttypechecklistV1Response**](ElectronicfundstransferGetDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## electronicfundstransfer_get_list_v1

> <ElectronicfundstransferGetListV1Response> electronicfundstransfer_get_list_v1(opts)

Retrieve Electronicfundstransfer list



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

api_instance = EzmaxApi::ObjectElectronicfundstransferApi.new
opts = {
  e_order_by: 'pkiElectronicfundstransferID_ASC', # String | Specify how you want the results to be sorted
  i_row_max: 56, # Integer | 
  i_row_offset: 56, # Integer | 
  accept_language: EzmaxApi::HeaderAcceptLanguage::, # HeaderAcceptLanguage | 
  s_filter: 's_filter_example' # String | 
}

begin
  # Retrieve Electronicfundstransfer list
  result = api_instance.electronicfundstransfer_get_list_v1(opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_list_v1: #{e}"
end
```

#### Using the electronicfundstransfer_get_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ElectronicfundstransferGetListV1Response>, Integer, Hash)> electronicfundstransfer_get_list_v1_with_http_info(opts)

```ruby
begin
  # Retrieve Electronicfundstransfer list
  data, status_code, headers = api_instance.electronicfundstransfer_get_list_v1_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ElectronicfundstransferGetListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_get_list_v1_with_http_info: #{e}"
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

[**ElectronicfundstransferGetListV1Response**](ElectronicfundstransferGetListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet


## electronicfundstransfer_import_into_edmv1

> <ElectronicfundstransferImportIntoEDMV1Response> electronicfundstransfer_import_into_edmv1(pki_electronicfundstransfer_id, electronicfundstransfer_import_into_edmv1_request)

Import attachments into the Electronicfundstransfer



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

api_instance = EzmaxApi::ObjectElectronicfundstransferApi.new
pki_electronicfundstransfer_id = 56 # Integer | 
electronicfundstransfer_import_into_edmv1_request = EzmaxApi::ElectronicfundstransferImportIntoEDMV1Request.new({a_obj_attachment: [EzmaxApi::CustomAttachmentImportIntoEDMRequest.new({e_attachment_source: 'Attachment', s_attachment_name: 'Document.pdf', s_attachment_category: 'Inscription', e_attachment_privacy: EzmaxApi::FieldEAttachmentPrivacy::ALL})]}) # ElectronicfundstransferImportIntoEDMV1Request | 

begin
  # Import attachments into the Electronicfundstransfer
  result = api_instance.electronicfundstransfer_import_into_edmv1(pki_electronicfundstransfer_id, electronicfundstransfer_import_into_edmv1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_import_into_edmv1: #{e}"
end
```

#### Using the electronicfundstransfer_import_into_edmv1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ElectronicfundstransferImportIntoEDMV1Response>, Integer, Hash)> electronicfundstransfer_import_into_edmv1_with_http_info(pki_electronicfundstransfer_id, electronicfundstransfer_import_into_edmv1_request)

```ruby
begin
  # Import attachments into the Electronicfundstransfer
  data, status_code, headers = api_instance.electronicfundstransfer_import_into_edmv1_with_http_info(pki_electronicfundstransfer_id, electronicfundstransfer_import_into_edmv1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ElectronicfundstransferImportIntoEDMV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_import_into_edmv1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_electronicfundstransfer_id** | **Integer** |  |  |
| **electronicfundstransfer_import_into_edmv1_request** | [**ElectronicfundstransferImportIntoEDMV1Request**](ElectronicfundstransferImportIntoEDMV1Request.md) |  |  |

### Return type

[**ElectronicfundstransferImportIntoEDMV1Response**](ElectronicfundstransferImportIntoEDMV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## electronicfundstransfer_sync_documenttypechecklist_v1

> <ElectronicfundstransferSyncDocumenttypechecklistV1Response> electronicfundstransfer_sync_documenttypechecklist_v1(pki_electronicfundstransfer_id, opts)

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

api_instance = EzmaxApi::ObjectElectronicfundstransferApi.new
pki_electronicfundstransfer_id = 56 # Integer | 
opts = {
  body: { ... } # Object | 
}

begin
  # Synchronize Document type checklist
  result = api_instance.electronicfundstransfer_sync_documenttypechecklist_v1(pki_electronicfundstransfer_id, opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_sync_documenttypechecklist_v1: #{e}"
end
```

#### Using the electronicfundstransfer_sync_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ElectronicfundstransferSyncDocumenttypechecklistV1Response>, Integer, Hash)> electronicfundstransfer_sync_documenttypechecklist_v1_with_http_info(pki_electronicfundstransfer_id, opts)

```ruby
begin
  # Synchronize Document type checklist
  data, status_code, headers = api_instance.electronicfundstransfer_sync_documenttypechecklist_v1_with_http_info(pki_electronicfundstransfer_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ElectronicfundstransferSyncDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectElectronicfundstransferApi->electronicfundstransfer_sync_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_electronicfundstransfer_id** | **Integer** |  |  |
| **body** | **Object** |  | [optional] |

### Return type

[**ElectronicfundstransferSyncDocumenttypechecklistV1Response**](ElectronicfundstransferSyncDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

