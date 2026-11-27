# EzmaxApi::ObjectSalaryApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**salary_batch_download_v1**](ObjectSalaryApi.md#salary_batch_download_v1) | **POST** /1/object/salary/{pkiSalaryID}/batchDownload | Download multiples attachments from a Reconciliation |
| [**salary_get_attachments_v1**](ObjectSalaryApi.md#salary_get_attachments_v1) | **GET** /1/object/salary/{pkiSalaryID}/getAttachments | Retrieve Salary&#39;s attachments |
| [**salary_get_communication_count_v1**](ObjectSalaryApi.md#salary_get_communication_count_v1) | **GET** /1/object/salary/{pkiSalaryID}/getCommunicationCount | Retrieve Communication count |
| [**salary_get_communication_list_v1**](ObjectSalaryApi.md#salary_get_communication_list_v1) | **GET** /1/object/salary/{pkiSalaryID}/getCommunicationList | Retrieve Communication list |
| [**salary_get_communicationrecipients_v1**](ObjectSalaryApi.md#salary_get_communicationrecipients_v1) | **GET** /1/object/salary/{pkiSalaryID}/getCommunicationrecipients | Retrieve Communication recipients |
| [**salary_get_communicationsenders_v1**](ObjectSalaryApi.md#salary_get_communicationsenders_v1) | **GET** /1/object/salary/{pkiSalaryID}/getCommunicationsenders | Retrieve Communication senders |
| [**salary_get_documenttypechecklist_v1**](ObjectSalaryApi.md#salary_get_documenttypechecklist_v1) | **GET** /1/object/salary/{pkiSalaryID}/getDocumenttypechecklist | Retrieve Document type checklist |
| [**salary_get_list_v1**](ObjectSalaryApi.md#salary_get_list_v1) | **GET** /1/object/salary/getList | Retrieve Salary list |
| [**salary_import_into_edmv1**](ObjectSalaryApi.md#salary_import_into_edmv1) | **POST** /1/object/salary/{pkiSalaryID}/importIntoEDM | Import attachments into the Salary |
| [**salary_sync_documenttypechecklist_v1**](ObjectSalaryApi.md#salary_sync_documenttypechecklist_v1) | **POST** /1/object/salary/{pkiSalaryID}/syncDocumenttypechecklist | Synchronize Document type checklist |


## salary_batch_download_v1

> File salary_batch_download_v1(pki_salary_id, salary_batch_download_v1_request)

Download multiples attachments from a Reconciliation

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

api_instance = EzmaxApi::ObjectSalaryApi.new
pki_salary_id = 56 # Integer | 
salary_batch_download_v1_request = EzmaxApi::SalaryBatchDownloadV1Request.new({a_pki_attachment_id: [1]}) # SalaryBatchDownloadV1Request | 

begin
  # Download multiples attachments from a Reconciliation
  result = api_instance.salary_batch_download_v1(pki_salary_id, salary_batch_download_v1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_batch_download_v1: #{e}"
end
```

#### Using the salary_batch_download_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> salary_batch_download_v1_with_http_info(pki_salary_id, salary_batch_download_v1_request)

```ruby
begin
  # Download multiples attachments from a Reconciliation
  data, status_code, headers = api_instance.salary_batch_download_v1_with_http_info(pki_salary_id, salary_batch_download_v1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_batch_download_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_salary_id** | **Integer** |  |  |
| **salary_batch_download_v1_request** | [**SalaryBatchDownloadV1Request**](SalaryBatchDownloadV1Request.md) |  |  |

### Return type

**File**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/zip, text/xml, application/json


## salary_get_attachments_v1

> <SalaryGetAttachmentsV1Response> salary_get_attachments_v1(pki_salary_id)

Retrieve Salary's attachments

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

api_instance = EzmaxApi::ObjectSalaryApi.new
pki_salary_id = 56 # Integer | 

begin
  # Retrieve Salary's attachments
  result = api_instance.salary_get_attachments_v1(pki_salary_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_attachments_v1: #{e}"
end
```

#### Using the salary_get_attachments_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SalaryGetAttachmentsV1Response>, Integer, Hash)> salary_get_attachments_v1_with_http_info(pki_salary_id)

```ruby
begin
  # Retrieve Salary's attachments
  data, status_code, headers = api_instance.salary_get_attachments_v1_with_http_info(pki_salary_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SalaryGetAttachmentsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_attachments_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_salary_id** | **Integer** |  |  |

### Return type

[**SalaryGetAttachmentsV1Response**](SalaryGetAttachmentsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## salary_get_communication_count_v1

> <SalaryGetCommunicationCountV1Response> salary_get_communication_count_v1(pki_salary_id)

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

api_instance = EzmaxApi::ObjectSalaryApi.new
pki_salary_id = 56 # Integer | 

begin
  # Retrieve Communication count
  result = api_instance.salary_get_communication_count_v1(pki_salary_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_communication_count_v1: #{e}"
end
```

#### Using the salary_get_communication_count_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SalaryGetCommunicationCountV1Response>, Integer, Hash)> salary_get_communication_count_v1_with_http_info(pki_salary_id)

```ruby
begin
  # Retrieve Communication count
  data, status_code, headers = api_instance.salary_get_communication_count_v1_with_http_info(pki_salary_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SalaryGetCommunicationCountV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_communication_count_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_salary_id** | **Integer** |  |  |

### Return type

[**SalaryGetCommunicationCountV1Response**](SalaryGetCommunicationCountV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## salary_get_communication_list_v1

> <SalaryGetCommunicationListV1Response> salary_get_communication_list_v1(pki_salary_id)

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

api_instance = EzmaxApi::ObjectSalaryApi.new
pki_salary_id = 56 # Integer | 

begin
  # Retrieve Communication list
  result = api_instance.salary_get_communication_list_v1(pki_salary_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_communication_list_v1: #{e}"
end
```

#### Using the salary_get_communication_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SalaryGetCommunicationListV1Response>, Integer, Hash)> salary_get_communication_list_v1_with_http_info(pki_salary_id)

```ruby
begin
  # Retrieve Communication list
  data, status_code, headers = api_instance.salary_get_communication_list_v1_with_http_info(pki_salary_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SalaryGetCommunicationListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_communication_list_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_salary_id** | **Integer** |  |  |

### Return type

[**SalaryGetCommunicationListV1Response**](SalaryGetCommunicationListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## salary_get_communicationrecipients_v1

> <SalaryGetCommunicationrecipientsV1Response> salary_get_communicationrecipients_v1(pki_salary_id)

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

api_instance = EzmaxApi::ObjectSalaryApi.new
pki_salary_id = 56 # Integer | 

begin
  # Retrieve Communication recipients
  result = api_instance.salary_get_communicationrecipients_v1(pki_salary_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_communicationrecipients_v1: #{e}"
end
```

#### Using the salary_get_communicationrecipients_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SalaryGetCommunicationrecipientsV1Response>, Integer, Hash)> salary_get_communicationrecipients_v1_with_http_info(pki_salary_id)

```ruby
begin
  # Retrieve Communication recipients
  data, status_code, headers = api_instance.salary_get_communicationrecipients_v1_with_http_info(pki_salary_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SalaryGetCommunicationrecipientsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_communicationrecipients_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_salary_id** | **Integer** |  |  |

### Return type

[**SalaryGetCommunicationrecipientsV1Response**](SalaryGetCommunicationrecipientsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## salary_get_communicationsenders_v1

> <SalaryGetCommunicationsendersV1Response> salary_get_communicationsenders_v1(pki_salary_id)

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

api_instance = EzmaxApi::ObjectSalaryApi.new
pki_salary_id = 56 # Integer | 

begin
  # Retrieve Communication senders
  result = api_instance.salary_get_communicationsenders_v1(pki_salary_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_communicationsenders_v1: #{e}"
end
```

#### Using the salary_get_communicationsenders_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SalaryGetCommunicationsendersV1Response>, Integer, Hash)> salary_get_communicationsenders_v1_with_http_info(pki_salary_id)

```ruby
begin
  # Retrieve Communication senders
  data, status_code, headers = api_instance.salary_get_communicationsenders_v1_with_http_info(pki_salary_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SalaryGetCommunicationsendersV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_communicationsenders_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_salary_id** | **Integer** |  |  |

### Return type

[**SalaryGetCommunicationsendersV1Response**](SalaryGetCommunicationsendersV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## salary_get_documenttypechecklist_v1

> <SalaryGetDocumenttypechecklistV1Response> salary_get_documenttypechecklist_v1(pki_salary_id)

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

api_instance = EzmaxApi::ObjectSalaryApi.new
pki_salary_id = 56 # Integer | 

begin
  # Retrieve Document type checklist
  result = api_instance.salary_get_documenttypechecklist_v1(pki_salary_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_documenttypechecklist_v1: #{e}"
end
```

#### Using the salary_get_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SalaryGetDocumenttypechecklistV1Response>, Integer, Hash)> salary_get_documenttypechecklist_v1_with_http_info(pki_salary_id)

```ruby
begin
  # Retrieve Document type checklist
  data, status_code, headers = api_instance.salary_get_documenttypechecklist_v1_with_http_info(pki_salary_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SalaryGetDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_salary_id** | **Integer** |  |  |

### Return type

[**SalaryGetDocumenttypechecklistV1Response**](SalaryGetDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## salary_get_list_v1

> <SalaryGetListV1Response> salary_get_list_v1(opts)

Retrieve Salary list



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

api_instance = EzmaxApi::ObjectSalaryApi.new
opts = {
  e_order_by: 'pkiSalaryID_ASC', # String | Specify how you want the results to be sorted
  i_row_max: 56, # Integer | 
  i_row_offset: 56, # Integer | 
  accept_language: EzmaxApi::HeaderAcceptLanguage::, # HeaderAcceptLanguage | 
  s_filter: 's_filter_example' # String | 
}

begin
  # Retrieve Salary list
  result = api_instance.salary_get_list_v1(opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_list_v1: #{e}"
end
```

#### Using the salary_get_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SalaryGetListV1Response>, Integer, Hash)> salary_get_list_v1_with_http_info(opts)

```ruby
begin
  # Retrieve Salary list
  data, status_code, headers = api_instance.salary_get_list_v1_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SalaryGetListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_get_list_v1_with_http_info: #{e}"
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

[**SalaryGetListV1Response**](SalaryGetListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet


## salary_import_into_edmv1

> <SalaryImportIntoEDMV1Response> salary_import_into_edmv1(pki_salary_id, salary_import_into_edmv1_request)

Import attachments into the Salary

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

api_instance = EzmaxApi::ObjectSalaryApi.new
pki_salary_id = 56 # Integer | 
salary_import_into_edmv1_request = EzmaxApi::SalaryImportIntoEDMV1Request.new({a_obj_attachment: [EzmaxApi::CustomAttachmentImportIntoEDMRequest.new({e_attachment_source: 'Attachment', s_attachment_name: 'Document.pdf', s_attachment_category: 'Inscription', e_attachment_privacy: EzmaxApi::FieldEAttachmentPrivacy::ALL})]}) # SalaryImportIntoEDMV1Request | 

begin
  # Import attachments into the Salary
  result = api_instance.salary_import_into_edmv1(pki_salary_id, salary_import_into_edmv1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_import_into_edmv1: #{e}"
end
```

#### Using the salary_import_into_edmv1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SalaryImportIntoEDMV1Response>, Integer, Hash)> salary_import_into_edmv1_with_http_info(pki_salary_id, salary_import_into_edmv1_request)

```ruby
begin
  # Import attachments into the Salary
  data, status_code, headers = api_instance.salary_import_into_edmv1_with_http_info(pki_salary_id, salary_import_into_edmv1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SalaryImportIntoEDMV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_import_into_edmv1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_salary_id** | **Integer** |  |  |
| **salary_import_into_edmv1_request** | [**SalaryImportIntoEDMV1Request**](SalaryImportIntoEDMV1Request.md) |  |  |

### Return type

[**SalaryImportIntoEDMV1Response**](SalaryImportIntoEDMV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## salary_sync_documenttypechecklist_v1

> <SalarySyncDocumenttypechecklistV1Response> salary_sync_documenttypechecklist_v1(pki_salary_id, opts)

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

api_instance = EzmaxApi::ObjectSalaryApi.new
pki_salary_id = 56 # Integer | 
opts = {
  body: { ... } # Object | 
}

begin
  # Synchronize Document type checklist
  result = api_instance.salary_sync_documenttypechecklist_v1(pki_salary_id, opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_sync_documenttypechecklist_v1: #{e}"
end
```

#### Using the salary_sync_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SalarySyncDocumenttypechecklistV1Response>, Integer, Hash)> salary_sync_documenttypechecklist_v1_with_http_info(pki_salary_id, opts)

```ruby
begin
  # Synchronize Document type checklist
  data, status_code, headers = api_instance.salary_sync_documenttypechecklist_v1_with_http_info(pki_salary_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SalarySyncDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectSalaryApi->salary_sync_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_salary_id** | **Integer** |  |  |
| **body** | **Object** |  | [optional] |

### Return type

[**SalarySyncDocumenttypechecklistV1Response**](SalarySyncDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

