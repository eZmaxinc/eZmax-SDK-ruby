# EzmaxApi::ObjectLeadApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**lead_batch_download_v1**](ObjectLeadApi.md#lead_batch_download_v1) | **POST** /1/object/lead/{pkiLeadID}/batchDownload | Download multiples attachments from a Lead |
| [**lead_get_attachments_v1**](ObjectLeadApi.md#lead_get_attachments_v1) | **GET** /1/object/lead/{pkiLeadID}/getAttachments | Retrieve Lead&#39;s attachments |
| [**lead_get_communication_count_v1**](ObjectLeadApi.md#lead_get_communication_count_v1) | **GET** /1/object/lead/{pkiLeadID}/getCommunicationCount | Retrieve Communication count |
| [**lead_get_communication_list_v1**](ObjectLeadApi.md#lead_get_communication_list_v1) | **GET** /1/object/lead/{pkiLeadID}/getCommunicationList | Retrieve Communication list |
| [**lead_get_communicationrecipients_v1**](ObjectLeadApi.md#lead_get_communicationrecipients_v1) | **GET** /1/object/lead/{pkiLeadID}/getCommunicationrecipients | Retrieve Communication recipients |
| [**lead_get_communicationsenders_v1**](ObjectLeadApi.md#lead_get_communicationsenders_v1) | **GET** /1/object/lead/{pkiLeadID}/getCommunicationsenders | Retrieve Communication senders |
| [**lead_get_documenttypechecklist_v1**](ObjectLeadApi.md#lead_get_documenttypechecklist_v1) | **GET** /1/object/lead/{pkiLeadID}/getDocumenttypechecklist | Retrieve Document type checklist |
| [**lead_get_list_v1**](ObjectLeadApi.md#lead_get_list_v1) | **GET** /1/object/lead/getList | Retrieve Lead list |
| [**lead_import_into_edmv1**](ObjectLeadApi.md#lead_import_into_edmv1) | **POST** /1/object/lead/{pkiLeadID}/importIntoEDM | Import attachments into the Lead |
| [**lead_sync_documenttypechecklist_v1**](ObjectLeadApi.md#lead_sync_documenttypechecklist_v1) | **POST** /1/object/lead/{pkiLeadID}/syncDocumenttypechecklist | Synchronize Document type checklist |


## lead_batch_download_v1

> File lead_batch_download_v1(pki_lead_id, lead_batch_download_v1_request)

Download multiples attachments from a Lead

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

api_instance = EzmaxApi::ObjectLeadApi.new
pki_lead_id = 56 # Integer | 
lead_batch_download_v1_request = EzmaxApi::LeadBatchDownloadV1Request.new({a_pki_attachment_id: [1]}) # LeadBatchDownloadV1Request | 

begin
  # Download multiples attachments from a Lead
  result = api_instance.lead_batch_download_v1(pki_lead_id, lead_batch_download_v1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_batch_download_v1: #{e}"
end
```

#### Using the lead_batch_download_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> lead_batch_download_v1_with_http_info(pki_lead_id, lead_batch_download_v1_request)

```ruby
begin
  # Download multiples attachments from a Lead
  data, status_code, headers = api_instance.lead_batch_download_v1_with_http_info(pki_lead_id, lead_batch_download_v1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_batch_download_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_lead_id** | **Integer** |  |  |
| **lead_batch_download_v1_request** | [**LeadBatchDownloadV1Request**](LeadBatchDownloadV1Request.md) |  |  |

### Return type

**File**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/zip, text/xml, application/json


## lead_get_attachments_v1

> <LeadGetAttachmentsV1Response> lead_get_attachments_v1(pki_lead_id)

Retrieve Lead's attachments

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

api_instance = EzmaxApi::ObjectLeadApi.new
pki_lead_id = 56 # Integer | 

begin
  # Retrieve Lead's attachments
  result = api_instance.lead_get_attachments_v1(pki_lead_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_attachments_v1: #{e}"
end
```

#### Using the lead_get_attachments_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LeadGetAttachmentsV1Response>, Integer, Hash)> lead_get_attachments_v1_with_http_info(pki_lead_id)

```ruby
begin
  # Retrieve Lead's attachments
  data, status_code, headers = api_instance.lead_get_attachments_v1_with_http_info(pki_lead_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LeadGetAttachmentsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_attachments_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_lead_id** | **Integer** |  |  |

### Return type

[**LeadGetAttachmentsV1Response**](LeadGetAttachmentsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## lead_get_communication_count_v1

> <LeadGetCommunicationCountV1Response> lead_get_communication_count_v1(pki_lead_id)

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

api_instance = EzmaxApi::ObjectLeadApi.new
pki_lead_id = 56 # Integer | 

begin
  # Retrieve Communication count
  result = api_instance.lead_get_communication_count_v1(pki_lead_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_communication_count_v1: #{e}"
end
```

#### Using the lead_get_communication_count_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LeadGetCommunicationCountV1Response>, Integer, Hash)> lead_get_communication_count_v1_with_http_info(pki_lead_id)

```ruby
begin
  # Retrieve Communication count
  data, status_code, headers = api_instance.lead_get_communication_count_v1_with_http_info(pki_lead_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LeadGetCommunicationCountV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_communication_count_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_lead_id** | **Integer** |  |  |

### Return type

[**LeadGetCommunicationCountV1Response**](LeadGetCommunicationCountV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## lead_get_communication_list_v1

> <LeadGetCommunicationListV1Response> lead_get_communication_list_v1(pki_lead_id)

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

api_instance = EzmaxApi::ObjectLeadApi.new
pki_lead_id = 56 # Integer | 

begin
  # Retrieve Communication list
  result = api_instance.lead_get_communication_list_v1(pki_lead_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_communication_list_v1: #{e}"
end
```

#### Using the lead_get_communication_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LeadGetCommunicationListV1Response>, Integer, Hash)> lead_get_communication_list_v1_with_http_info(pki_lead_id)

```ruby
begin
  # Retrieve Communication list
  data, status_code, headers = api_instance.lead_get_communication_list_v1_with_http_info(pki_lead_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LeadGetCommunicationListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_communication_list_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_lead_id** | **Integer** |  |  |

### Return type

[**LeadGetCommunicationListV1Response**](LeadGetCommunicationListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## lead_get_communicationrecipients_v1

> <LeadGetCommunicationrecipientsV1Response> lead_get_communicationrecipients_v1(pki_lead_id)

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

api_instance = EzmaxApi::ObjectLeadApi.new
pki_lead_id = 56 # Integer | 

begin
  # Retrieve Communication recipients
  result = api_instance.lead_get_communicationrecipients_v1(pki_lead_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_communicationrecipients_v1: #{e}"
end
```

#### Using the lead_get_communicationrecipients_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LeadGetCommunicationrecipientsV1Response>, Integer, Hash)> lead_get_communicationrecipients_v1_with_http_info(pki_lead_id)

```ruby
begin
  # Retrieve Communication recipients
  data, status_code, headers = api_instance.lead_get_communicationrecipients_v1_with_http_info(pki_lead_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LeadGetCommunicationrecipientsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_communicationrecipients_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_lead_id** | **Integer** |  |  |

### Return type

[**LeadGetCommunicationrecipientsV1Response**](LeadGetCommunicationrecipientsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## lead_get_communicationsenders_v1

> <LeadGetCommunicationsendersV1Response> lead_get_communicationsenders_v1(pki_lead_id)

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

api_instance = EzmaxApi::ObjectLeadApi.new
pki_lead_id = 56 # Integer | 

begin
  # Retrieve Communication senders
  result = api_instance.lead_get_communicationsenders_v1(pki_lead_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_communicationsenders_v1: #{e}"
end
```

#### Using the lead_get_communicationsenders_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LeadGetCommunicationsendersV1Response>, Integer, Hash)> lead_get_communicationsenders_v1_with_http_info(pki_lead_id)

```ruby
begin
  # Retrieve Communication senders
  data, status_code, headers = api_instance.lead_get_communicationsenders_v1_with_http_info(pki_lead_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LeadGetCommunicationsendersV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_communicationsenders_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_lead_id** | **Integer** |  |  |

### Return type

[**LeadGetCommunicationsendersV1Response**](LeadGetCommunicationsendersV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## lead_get_documenttypechecklist_v1

> <LeadGetDocumenttypechecklistV1Response> lead_get_documenttypechecklist_v1(pki_lead_id)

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

api_instance = EzmaxApi::ObjectLeadApi.new
pki_lead_id = 56 # Integer | 

begin
  # Retrieve Document type checklist
  result = api_instance.lead_get_documenttypechecklist_v1(pki_lead_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_documenttypechecklist_v1: #{e}"
end
```

#### Using the lead_get_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LeadGetDocumenttypechecklistV1Response>, Integer, Hash)> lead_get_documenttypechecklist_v1_with_http_info(pki_lead_id)

```ruby
begin
  # Retrieve Document type checklist
  data, status_code, headers = api_instance.lead_get_documenttypechecklist_v1_with_http_info(pki_lead_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LeadGetDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_lead_id** | **Integer** |  |  |

### Return type

[**LeadGetDocumenttypechecklistV1Response**](LeadGetDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## lead_get_list_v1

> <LeadGetListV1Response> lead_get_list_v1(opts)

Retrieve Lead list

Enum values that can be filtered in query parameter *sFilter*:  | Variable | Valid values | |---|---| | eLeadStatus | New<br>Dispatching<br>Assigned<br>Lost<br>Won |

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

api_instance = EzmaxApi::ObjectLeadApi.new
opts = {
  e_order_by: 'pkiLeadID_ASC', # String | Specify how you want the results to be sorted
  i_row_max: 56, # Integer | 
  i_row_offset: 56, # Integer | 
  accept_language: EzmaxApi::HeaderAcceptLanguage::, # HeaderAcceptLanguage | 
  s_filter: 's_filter_example' # String | 
}

begin
  # Retrieve Lead list
  result = api_instance.lead_get_list_v1(opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_list_v1: #{e}"
end
```

#### Using the lead_get_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LeadGetListV1Response>, Integer, Hash)> lead_get_list_v1_with_http_info(opts)

```ruby
begin
  # Retrieve Lead list
  data, status_code, headers = api_instance.lead_get_list_v1_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LeadGetListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_get_list_v1_with_http_info: #{e}"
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

[**LeadGetListV1Response**](LeadGetListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet


## lead_import_into_edmv1

> <LeadImportIntoEDMV1Response> lead_import_into_edmv1(pki_lead_id, lead_import_into_edmv1_request)

Import attachments into the Lead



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

api_instance = EzmaxApi::ObjectLeadApi.new
pki_lead_id = 56 # Integer | 
lead_import_into_edmv1_request = EzmaxApi::LeadImportIntoEDMV1Request.new({a_obj_attachment: [EzmaxApi::CustomAttachmentImportIntoEDMRequest.new({e_attachment_source: 'Attachment', s_attachment_name: 'Document.pdf', s_attachment_category: 'Inscription', e_attachment_privacy: EzmaxApi::FieldEAttachmentPrivacy::ALL})]}) # LeadImportIntoEDMV1Request | 

begin
  # Import attachments into the Lead
  result = api_instance.lead_import_into_edmv1(pki_lead_id, lead_import_into_edmv1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_import_into_edmv1: #{e}"
end
```

#### Using the lead_import_into_edmv1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LeadImportIntoEDMV1Response>, Integer, Hash)> lead_import_into_edmv1_with_http_info(pki_lead_id, lead_import_into_edmv1_request)

```ruby
begin
  # Import attachments into the Lead
  data, status_code, headers = api_instance.lead_import_into_edmv1_with_http_info(pki_lead_id, lead_import_into_edmv1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LeadImportIntoEDMV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_import_into_edmv1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_lead_id** | **Integer** |  |  |
| **lead_import_into_edmv1_request** | [**LeadImportIntoEDMV1Request**](LeadImportIntoEDMV1Request.md) |  |  |

### Return type

[**LeadImportIntoEDMV1Response**](LeadImportIntoEDMV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## lead_sync_documenttypechecklist_v1

> <LeadSyncDocumenttypechecklistV1Response> lead_sync_documenttypechecklist_v1(pki_lead_id, opts)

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

api_instance = EzmaxApi::ObjectLeadApi.new
pki_lead_id = 56 # Integer | 
opts = {
  body: { ... } # Object | 
}

begin
  # Synchronize Document type checklist
  result = api_instance.lead_sync_documenttypechecklist_v1(pki_lead_id, opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_sync_documenttypechecklist_v1: #{e}"
end
```

#### Using the lead_sync_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LeadSyncDocumenttypechecklistV1Response>, Integer, Hash)> lead_sync_documenttypechecklist_v1_with_http_info(pki_lead_id, opts)

```ruby
begin
  # Synchronize Document type checklist
  data, status_code, headers = api_instance.lead_sync_documenttypechecklist_v1_with_http_info(pki_lead_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LeadSyncDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectLeadApi->lead_sync_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_lead_id** | **Integer** |  |  |
| **body** | **Object** |  | [optional] |

### Return type

[**LeadSyncDocumenttypechecklistV1Response**](LeadSyncDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

