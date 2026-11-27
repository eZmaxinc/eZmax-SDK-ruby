# EzmaxApi::ObjectEmployeeApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**employee_batch_download_v1**](ObjectEmployeeApi.md#employee_batch_download_v1) | **POST** /1/object/employee/{pkiEmployeeID}/batchDownload | Download multiples attachments from a Employee |
| [**employee_get_attachments_v1**](ObjectEmployeeApi.md#employee_get_attachments_v1) | **GET** /1/object/employee/{pkiEmployeeID}/getAttachments | Retrieve Employee&#39;s attachments |
| [**employee_get_communication_count_v1**](ObjectEmployeeApi.md#employee_get_communication_count_v1) | **GET** /1/object/employee/{pkiEmployeeID}/getCommunicationCount | Retrieve Communication count |
| [**employee_get_communication_list_v1**](ObjectEmployeeApi.md#employee_get_communication_list_v1) | **GET** /1/object/employee/{pkiEmployeeID}/getCommunicationList | Retrieve Communication list |
| [**employee_get_communicationrecipients_v1**](ObjectEmployeeApi.md#employee_get_communicationrecipients_v1) | **GET** /1/object/employee/{pkiEmployeeID}/getCommunicationrecipients | Retrieve Communication recipients |
| [**employee_get_communicationsenders_v1**](ObjectEmployeeApi.md#employee_get_communicationsenders_v1) | **GET** /1/object/employee/{pkiEmployeeID}/getCommunicationsenders | Retrieve Communication senders |
| [**employee_get_documenttypechecklist_v1**](ObjectEmployeeApi.md#employee_get_documenttypechecklist_v1) | **GET** /1/object/employee/{pkiEmployeeID}/getDocumenttypechecklist | Retrieve Document type checklist |
| [**employee_get_list_v1**](ObjectEmployeeApi.md#employee_get_list_v1) | **GET** /1/object/employee/getList | Retrieve Employee list |
| [**employee_import_into_edmv1**](ObjectEmployeeApi.md#employee_import_into_edmv1) | **POST** /1/object/employee/{pkiEmployeeID}/importIntoEDM | Import attachments into the Employee |
| [**employee_sync_documenttypechecklist_v1**](ObjectEmployeeApi.md#employee_sync_documenttypechecklist_v1) | **POST** /1/object/employee/{pkiEmployeeID}/syncDocumenttypechecklist | Synchronize Document type checklist |


## employee_batch_download_v1

> File employee_batch_download_v1(pki_employee_id, employee_batch_download_v1_request)

Download multiples attachments from a Employee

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

api_instance = EzmaxApi::ObjectEmployeeApi.new
pki_employee_id = 56 # Integer | 
employee_batch_download_v1_request = EzmaxApi::EmployeeBatchDownloadV1Request.new({a_pki_attachment_id: [1]}) # EmployeeBatchDownloadV1Request | 

begin
  # Download multiples attachments from a Employee
  result = api_instance.employee_batch_download_v1(pki_employee_id, employee_batch_download_v1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_batch_download_v1: #{e}"
end
```

#### Using the employee_batch_download_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> employee_batch_download_v1_with_http_info(pki_employee_id, employee_batch_download_v1_request)

```ruby
begin
  # Download multiples attachments from a Employee
  data, status_code, headers = api_instance.employee_batch_download_v1_with_http_info(pki_employee_id, employee_batch_download_v1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_batch_download_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_employee_id** | **Integer** |  |  |
| **employee_batch_download_v1_request** | [**EmployeeBatchDownloadV1Request**](EmployeeBatchDownloadV1Request.md) |  |  |

### Return type

**File**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/zip, text/xml, application/json


## employee_get_attachments_v1

> <EmployeeGetAttachmentsV1Response> employee_get_attachments_v1(pki_employee_id)

Retrieve Employee's attachments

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

api_instance = EzmaxApi::ObjectEmployeeApi.new
pki_employee_id = 56 # Integer | 

begin
  # Retrieve Employee's attachments
  result = api_instance.employee_get_attachments_v1(pki_employee_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_attachments_v1: #{e}"
end
```

#### Using the employee_get_attachments_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmployeeGetAttachmentsV1Response>, Integer, Hash)> employee_get_attachments_v1_with_http_info(pki_employee_id)

```ruby
begin
  # Retrieve Employee's attachments
  data, status_code, headers = api_instance.employee_get_attachments_v1_with_http_info(pki_employee_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmployeeGetAttachmentsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_attachments_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_employee_id** | **Integer** |  |  |

### Return type

[**EmployeeGetAttachmentsV1Response**](EmployeeGetAttachmentsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## employee_get_communication_count_v1

> <EmployeeGetCommunicationCountV1Response> employee_get_communication_count_v1(pki_employee_id)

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

api_instance = EzmaxApi::ObjectEmployeeApi.new
pki_employee_id = 56 # Integer | 

begin
  # Retrieve Communication count
  result = api_instance.employee_get_communication_count_v1(pki_employee_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_communication_count_v1: #{e}"
end
```

#### Using the employee_get_communication_count_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmployeeGetCommunicationCountV1Response>, Integer, Hash)> employee_get_communication_count_v1_with_http_info(pki_employee_id)

```ruby
begin
  # Retrieve Communication count
  data, status_code, headers = api_instance.employee_get_communication_count_v1_with_http_info(pki_employee_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmployeeGetCommunicationCountV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_communication_count_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_employee_id** | **Integer** |  |  |

### Return type

[**EmployeeGetCommunicationCountV1Response**](EmployeeGetCommunicationCountV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## employee_get_communication_list_v1

> <EmployeeGetCommunicationListV1Response> employee_get_communication_list_v1(pki_employee_id)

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

api_instance = EzmaxApi::ObjectEmployeeApi.new
pki_employee_id = 56 # Integer | 

begin
  # Retrieve Communication list
  result = api_instance.employee_get_communication_list_v1(pki_employee_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_communication_list_v1: #{e}"
end
```

#### Using the employee_get_communication_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmployeeGetCommunicationListV1Response>, Integer, Hash)> employee_get_communication_list_v1_with_http_info(pki_employee_id)

```ruby
begin
  # Retrieve Communication list
  data, status_code, headers = api_instance.employee_get_communication_list_v1_with_http_info(pki_employee_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmployeeGetCommunicationListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_communication_list_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_employee_id** | **Integer** |  |  |

### Return type

[**EmployeeGetCommunicationListV1Response**](EmployeeGetCommunicationListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## employee_get_communicationrecipients_v1

> <EmployeeGetCommunicationrecipientsV1Response> employee_get_communicationrecipients_v1(pki_employee_id)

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

api_instance = EzmaxApi::ObjectEmployeeApi.new
pki_employee_id = 56 # Integer | 

begin
  # Retrieve Communication recipients
  result = api_instance.employee_get_communicationrecipients_v1(pki_employee_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_communicationrecipients_v1: #{e}"
end
```

#### Using the employee_get_communicationrecipients_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmployeeGetCommunicationrecipientsV1Response>, Integer, Hash)> employee_get_communicationrecipients_v1_with_http_info(pki_employee_id)

```ruby
begin
  # Retrieve Communication recipients
  data, status_code, headers = api_instance.employee_get_communicationrecipients_v1_with_http_info(pki_employee_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmployeeGetCommunicationrecipientsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_communicationrecipients_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_employee_id** | **Integer** |  |  |

### Return type

[**EmployeeGetCommunicationrecipientsV1Response**](EmployeeGetCommunicationrecipientsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## employee_get_communicationsenders_v1

> <EmployeeGetCommunicationsendersV1Response> employee_get_communicationsenders_v1(pki_employee_id)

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

api_instance = EzmaxApi::ObjectEmployeeApi.new
pki_employee_id = 56 # Integer | 

begin
  # Retrieve Communication senders
  result = api_instance.employee_get_communicationsenders_v1(pki_employee_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_communicationsenders_v1: #{e}"
end
```

#### Using the employee_get_communicationsenders_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmployeeGetCommunicationsendersV1Response>, Integer, Hash)> employee_get_communicationsenders_v1_with_http_info(pki_employee_id)

```ruby
begin
  # Retrieve Communication senders
  data, status_code, headers = api_instance.employee_get_communicationsenders_v1_with_http_info(pki_employee_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmployeeGetCommunicationsendersV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_communicationsenders_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_employee_id** | **Integer** |  |  |

### Return type

[**EmployeeGetCommunicationsendersV1Response**](EmployeeGetCommunicationsendersV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## employee_get_documenttypechecklist_v1

> <EmployeeGetDocumenttypechecklistV1Response> employee_get_documenttypechecklist_v1(pki_employee_id)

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

api_instance = EzmaxApi::ObjectEmployeeApi.new
pki_employee_id = 56 # Integer | 

begin
  # Retrieve Document type checklist
  result = api_instance.employee_get_documenttypechecklist_v1(pki_employee_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_documenttypechecklist_v1: #{e}"
end
```

#### Using the employee_get_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmployeeGetDocumenttypechecklistV1Response>, Integer, Hash)> employee_get_documenttypechecklist_v1_with_http_info(pki_employee_id)

```ruby
begin
  # Retrieve Document type checklist
  data, status_code, headers = api_instance.employee_get_documenttypechecklist_v1_with_http_info(pki_employee_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmployeeGetDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_employee_id** | **Integer** |  |  |

### Return type

[**EmployeeGetDocumenttypechecklistV1Response**](EmployeeGetDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## employee_get_list_v1

> <EmployeeGetListV1Response> employee_get_list_v1(opts)

Retrieve Employee list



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

api_instance = EzmaxApi::ObjectEmployeeApi.new
opts = {
  e_order_by: 'pkiEmployeeID_ASC', # String | Specify how you want the results to be sorted
  i_row_max: 56, # Integer | 
  i_row_offset: 56, # Integer | 
  accept_language: EzmaxApi::HeaderAcceptLanguage::, # HeaderAcceptLanguage | 
  s_filter: 's_filter_example' # String | 
}

begin
  # Retrieve Employee list
  result = api_instance.employee_get_list_v1(opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_list_v1: #{e}"
end
```

#### Using the employee_get_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmployeeGetListV1Response>, Integer, Hash)> employee_get_list_v1_with_http_info(opts)

```ruby
begin
  # Retrieve Employee list
  data, status_code, headers = api_instance.employee_get_list_v1_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmployeeGetListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_get_list_v1_with_http_info: #{e}"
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

[**EmployeeGetListV1Response**](EmployeeGetListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet


## employee_import_into_edmv1

> <EmployeeImportIntoEDMV1Response> employee_import_into_edmv1(pki_employee_id, employee_import_into_edmv1_request)

Import attachments into the Employee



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

api_instance = EzmaxApi::ObjectEmployeeApi.new
pki_employee_id = 56 # Integer | 
employee_import_into_edmv1_request = EzmaxApi::EmployeeImportIntoEDMV1Request.new({a_obj_attachment: [EzmaxApi::CustomAttachmentImportIntoEDMRequest.new({e_attachment_source: 'Attachment', s_attachment_name: 'Document.pdf', s_attachment_category: 'Inscription', e_attachment_privacy: EzmaxApi::FieldEAttachmentPrivacy::ALL})]}) # EmployeeImportIntoEDMV1Request | 

begin
  # Import attachments into the Employee
  result = api_instance.employee_import_into_edmv1(pki_employee_id, employee_import_into_edmv1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_import_into_edmv1: #{e}"
end
```

#### Using the employee_import_into_edmv1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmployeeImportIntoEDMV1Response>, Integer, Hash)> employee_import_into_edmv1_with_http_info(pki_employee_id, employee_import_into_edmv1_request)

```ruby
begin
  # Import attachments into the Employee
  data, status_code, headers = api_instance.employee_import_into_edmv1_with_http_info(pki_employee_id, employee_import_into_edmv1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmployeeImportIntoEDMV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_import_into_edmv1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_employee_id** | **Integer** |  |  |
| **employee_import_into_edmv1_request** | [**EmployeeImportIntoEDMV1Request**](EmployeeImportIntoEDMV1Request.md) |  |  |

### Return type

[**EmployeeImportIntoEDMV1Response**](EmployeeImportIntoEDMV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## employee_sync_documenttypechecklist_v1

> <EmployeeSyncDocumenttypechecklistV1Response> employee_sync_documenttypechecklist_v1(pki_employee_id, opts)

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

api_instance = EzmaxApi::ObjectEmployeeApi.new
pki_employee_id = 56 # Integer | 
opts = {
  body: { ... } # Object | 
}

begin
  # Synchronize Document type checklist
  result = api_instance.employee_sync_documenttypechecklist_v1(pki_employee_id, opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_sync_documenttypechecklist_v1: #{e}"
end
```

#### Using the employee_sync_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmployeeSyncDocumenttypechecklistV1Response>, Integer, Hash)> employee_sync_documenttypechecklist_v1_with_http_info(pki_employee_id, opts)

```ruby
begin
  # Synchronize Document type checklist
  data, status_code, headers = api_instance.employee_sync_documenttypechecklist_v1_with_http_info(pki_employee_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmployeeSyncDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEmployeeApi->employee_sync_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_employee_id** | **Integer** |  |  |
| **body** | **Object** |  | [optional] |

### Return type

[**EmployeeSyncDocumenttypechecklistV1Response**](EmployeeSyncDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

