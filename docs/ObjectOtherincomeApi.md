# EzmaxApi::ObjectOtherincomeApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**otherincome_batch_download_v1**](ObjectOtherincomeApi.md#otherincome_batch_download_v1) | **POST** /1/object/otherincome/{pkiOtherincomeID}/batchDownload | Download multiples attachments from a Otherincome |
| [**otherincome_get_attachments_v1**](ObjectOtherincomeApi.md#otherincome_get_attachments_v1) | **GET** /1/object/otherincome/{pkiOtherincomeID}/getAttachments | Retrieve Otherincome&#39;s attachments |
| [**otherincome_get_communication_count_v1**](ObjectOtherincomeApi.md#otherincome_get_communication_count_v1) | **GET** /1/object/otherincome/{pkiOtherincomeID}/getCommunicationCount | Retrieve Communication count |
| [**otherincome_get_communication_list_v1**](ObjectOtherincomeApi.md#otherincome_get_communication_list_v1) | **GET** /1/object/otherincome/{pkiOtherincomeID}/getCommunicationList | Retrieve Communication list |
| [**otherincome_get_communicationrecipients_v1**](ObjectOtherincomeApi.md#otherincome_get_communicationrecipients_v1) | **GET** /1/object/otherincome/{pkiOtherincomeID}/getCommunicationrecipients | Retrieve Otherincome&#39;s Communicationrecipient |
| [**otherincome_get_communicationsenders_v1**](ObjectOtherincomeApi.md#otherincome_get_communicationsenders_v1) | **GET** /1/object/otherincome/{pkiOtherincomeID}/getCommunicationsenders | Retrieve Otherincome&#39;s Communicationsender |
| [**otherincome_get_documenttypechecklist_v1**](ObjectOtherincomeApi.md#otherincome_get_documenttypechecklist_v1) | **GET** /1/object/otherincome/{pkiOtherincomeID}/getDocumenttypechecklist | Retrieve Document type checklist |
| [**otherincome_get_list_v1**](ObjectOtherincomeApi.md#otherincome_get_list_v1) | **GET** /1/object/otherincome/getList | Retrieve Otherincome list |
| [**otherincome_import_into_edmv1**](ObjectOtherincomeApi.md#otherincome_import_into_edmv1) | **POST** /1/object/otherincome/{pkiOtherincomeID}/importIntoEDM | Import attachments into the Otherincome |
| [**otherincome_sync_documenttypechecklist_v1**](ObjectOtherincomeApi.md#otherincome_sync_documenttypechecklist_v1) | **POST** /1/object/otherincome/{pkiOtherincomeID}/syncDocumenttypechecklist | Synchronize Document type checklist |


## otherincome_batch_download_v1

> File otherincome_batch_download_v1(pki_otherincome_id, otherincome_batch_download_v1_request)

Download multiples attachments from a Otherincome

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

api_instance = EzmaxApi::ObjectOtherincomeApi.new
pki_otherincome_id = 56 # Integer | 
otherincome_batch_download_v1_request = EzmaxApi::OtherincomeBatchDownloadV1Request.new({a_pki_attachment_id: [1]}) # OtherincomeBatchDownloadV1Request | 

begin
  # Download multiples attachments from a Otherincome
  result = api_instance.otherincome_batch_download_v1(pki_otherincome_id, otherincome_batch_download_v1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_batch_download_v1: #{e}"
end
```

#### Using the otherincome_batch_download_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> otherincome_batch_download_v1_with_http_info(pki_otherincome_id, otherincome_batch_download_v1_request)

```ruby
begin
  # Download multiples attachments from a Otherincome
  data, status_code, headers = api_instance.otherincome_batch_download_v1_with_http_info(pki_otherincome_id, otherincome_batch_download_v1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_batch_download_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_otherincome_id** | **Integer** |  |  |
| **otherincome_batch_download_v1_request** | [**OtherincomeBatchDownloadV1Request**](OtherincomeBatchDownloadV1Request.md) |  |  |

### Return type

**File**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/zip, text/xml, application/json


## otherincome_get_attachments_v1

> <OtherincomeGetAttachmentsV1Response> otherincome_get_attachments_v1(pki_otherincome_id)

Retrieve Otherincome's attachments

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

api_instance = EzmaxApi::ObjectOtherincomeApi.new
pki_otherincome_id = 56 # Integer | 

begin
  # Retrieve Otherincome's attachments
  result = api_instance.otherincome_get_attachments_v1(pki_otherincome_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_attachments_v1: #{e}"
end
```

#### Using the otherincome_get_attachments_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OtherincomeGetAttachmentsV1Response>, Integer, Hash)> otherincome_get_attachments_v1_with_http_info(pki_otherincome_id)

```ruby
begin
  # Retrieve Otherincome's attachments
  data, status_code, headers = api_instance.otherincome_get_attachments_v1_with_http_info(pki_otherincome_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OtherincomeGetAttachmentsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_attachments_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_otherincome_id** | **Integer** |  |  |

### Return type

[**OtherincomeGetAttachmentsV1Response**](OtherincomeGetAttachmentsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## otherincome_get_communication_count_v1

> <OtherincomeGetCommunicationCountV1Response> otherincome_get_communication_count_v1(pki_otherincome_id)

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

api_instance = EzmaxApi::ObjectOtherincomeApi.new
pki_otherincome_id = 56 # Integer | 

begin
  # Retrieve Communication count
  result = api_instance.otherincome_get_communication_count_v1(pki_otherincome_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_communication_count_v1: #{e}"
end
```

#### Using the otherincome_get_communication_count_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OtherincomeGetCommunicationCountV1Response>, Integer, Hash)> otherincome_get_communication_count_v1_with_http_info(pki_otherincome_id)

```ruby
begin
  # Retrieve Communication count
  data, status_code, headers = api_instance.otherincome_get_communication_count_v1_with_http_info(pki_otherincome_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OtherincomeGetCommunicationCountV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_communication_count_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_otherincome_id** | **Integer** |  |  |

### Return type

[**OtherincomeGetCommunicationCountV1Response**](OtherincomeGetCommunicationCountV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## otherincome_get_communication_list_v1

> <OtherincomeGetCommunicationListV1Response> otherincome_get_communication_list_v1(pki_otherincome_id)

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

api_instance = EzmaxApi::ObjectOtherincomeApi.new
pki_otherincome_id = 56 # Integer | 

begin
  # Retrieve Communication list
  result = api_instance.otherincome_get_communication_list_v1(pki_otherincome_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_communication_list_v1: #{e}"
end
```

#### Using the otherincome_get_communication_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OtherincomeGetCommunicationListV1Response>, Integer, Hash)> otherincome_get_communication_list_v1_with_http_info(pki_otherincome_id)

```ruby
begin
  # Retrieve Communication list
  data, status_code, headers = api_instance.otherincome_get_communication_list_v1_with_http_info(pki_otherincome_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OtherincomeGetCommunicationListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_communication_list_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_otherincome_id** | **Integer** |  |  |

### Return type

[**OtherincomeGetCommunicationListV1Response**](OtherincomeGetCommunicationListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## otherincome_get_communicationrecipients_v1

> <OtherincomeGetCommunicationrecipientsV1Response> otherincome_get_communicationrecipients_v1(pki_otherincome_id)

Retrieve Otherincome's Communicationrecipient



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

api_instance = EzmaxApi::ObjectOtherincomeApi.new
pki_otherincome_id = 56 # Integer | 

begin
  # Retrieve Otherincome's Communicationrecipient
  result = api_instance.otherincome_get_communicationrecipients_v1(pki_otherincome_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_communicationrecipients_v1: #{e}"
end
```

#### Using the otherincome_get_communicationrecipients_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OtherincomeGetCommunicationrecipientsV1Response>, Integer, Hash)> otherincome_get_communicationrecipients_v1_with_http_info(pki_otherincome_id)

```ruby
begin
  # Retrieve Otherincome's Communicationrecipient
  data, status_code, headers = api_instance.otherincome_get_communicationrecipients_v1_with_http_info(pki_otherincome_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OtherincomeGetCommunicationrecipientsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_communicationrecipients_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_otherincome_id** | **Integer** |  |  |

### Return type

[**OtherincomeGetCommunicationrecipientsV1Response**](OtherincomeGetCommunicationrecipientsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## otherincome_get_communicationsenders_v1

> <OtherincomeGetCommunicationsendersV1Response> otherincome_get_communicationsenders_v1(pki_otherincome_id)

Retrieve Otherincome's Communicationsender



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

api_instance = EzmaxApi::ObjectOtherincomeApi.new
pki_otherincome_id = 56 # Integer | 

begin
  # Retrieve Otherincome's Communicationsender
  result = api_instance.otherincome_get_communicationsenders_v1(pki_otherincome_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_communicationsenders_v1: #{e}"
end
```

#### Using the otherincome_get_communicationsenders_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OtherincomeGetCommunicationsendersV1Response>, Integer, Hash)> otherincome_get_communicationsenders_v1_with_http_info(pki_otherincome_id)

```ruby
begin
  # Retrieve Otherincome's Communicationsender
  data, status_code, headers = api_instance.otherincome_get_communicationsenders_v1_with_http_info(pki_otherincome_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OtherincomeGetCommunicationsendersV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_communicationsenders_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_otherincome_id** | **Integer** |  |  |

### Return type

[**OtherincomeGetCommunicationsendersV1Response**](OtherincomeGetCommunicationsendersV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## otherincome_get_documenttypechecklist_v1

> <OtherincomeGetDocumenttypechecklistV1Response> otherincome_get_documenttypechecklist_v1(pki_otherincome_id)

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

api_instance = EzmaxApi::ObjectOtherincomeApi.new
pki_otherincome_id = 56 # Integer | 

begin
  # Retrieve Document type checklist
  result = api_instance.otherincome_get_documenttypechecklist_v1(pki_otherincome_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_documenttypechecklist_v1: #{e}"
end
```

#### Using the otherincome_get_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OtherincomeGetDocumenttypechecklistV1Response>, Integer, Hash)> otherincome_get_documenttypechecklist_v1_with_http_info(pki_otherincome_id)

```ruby
begin
  # Retrieve Document type checklist
  data, status_code, headers = api_instance.otherincome_get_documenttypechecklist_v1_with_http_info(pki_otherincome_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OtherincomeGetDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_otherincome_id** | **Integer** |  |  |

### Return type

[**OtherincomeGetDocumenttypechecklistV1Response**](OtherincomeGetDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## otherincome_get_list_v1

> <OtherincomeGetListV1Response> otherincome_get_list_v1(opts)

Retrieve Otherincome list

Enum values that can be filtered in query parameter *sFilter*:  | Variable | Valid values | |---|---| | eOtherincomeRemunerationtype | Dollars<br>DollarsTaxesIncluded |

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

api_instance = EzmaxApi::ObjectOtherincomeApi.new
opts = {
  e_order_by: 'pkiOtherincomeID_ASC', # String | Specify how you want the results to be sorted
  i_row_max: 56, # Integer | 
  i_row_offset: 56, # Integer | 
  accept_language: EzmaxApi::HeaderAcceptLanguage::, # HeaderAcceptLanguage | 
  s_filter: 's_filter_example' # String | 
}

begin
  # Retrieve Otherincome list
  result = api_instance.otherincome_get_list_v1(opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_list_v1: #{e}"
end
```

#### Using the otherincome_get_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OtherincomeGetListV1Response>, Integer, Hash)> otherincome_get_list_v1_with_http_info(opts)

```ruby
begin
  # Retrieve Otherincome list
  data, status_code, headers = api_instance.otherincome_get_list_v1_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OtherincomeGetListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_get_list_v1_with_http_info: #{e}"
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

[**OtherincomeGetListV1Response**](OtherincomeGetListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet


## otherincome_import_into_edmv1

> <OtherincomeImportIntoEDMV1Response> otherincome_import_into_edmv1(pki_otherincome_id, otherincome_import_into_edmv1_request)

Import attachments into the Otherincome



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

api_instance = EzmaxApi::ObjectOtherincomeApi.new
pki_otherincome_id = 56 # Integer | 
otherincome_import_into_edmv1_request = EzmaxApi::OtherincomeImportIntoEDMV1Request.new({a_obj_attachment: [EzmaxApi::CustomAttachmentImportIntoEDMRequest.new({e_attachment_source: 'Attachment', s_attachment_name: 'Document.pdf', s_attachment_category: 'Inscription', e_attachment_privacy: EzmaxApi::FieldEAttachmentPrivacy::ALL})]}) # OtherincomeImportIntoEDMV1Request | 

begin
  # Import attachments into the Otherincome
  result = api_instance.otherincome_import_into_edmv1(pki_otherincome_id, otherincome_import_into_edmv1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_import_into_edmv1: #{e}"
end
```

#### Using the otherincome_import_into_edmv1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OtherincomeImportIntoEDMV1Response>, Integer, Hash)> otherincome_import_into_edmv1_with_http_info(pki_otherincome_id, otherincome_import_into_edmv1_request)

```ruby
begin
  # Import attachments into the Otherincome
  data, status_code, headers = api_instance.otherincome_import_into_edmv1_with_http_info(pki_otherincome_id, otherincome_import_into_edmv1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OtherincomeImportIntoEDMV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_import_into_edmv1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_otherincome_id** | **Integer** |  |  |
| **otherincome_import_into_edmv1_request** | [**OtherincomeImportIntoEDMV1Request**](OtherincomeImportIntoEDMV1Request.md) |  |  |

### Return type

[**OtherincomeImportIntoEDMV1Response**](OtherincomeImportIntoEDMV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## otherincome_sync_documenttypechecklist_v1

> <OtherincomeSyncDocumenttypechecklistV1Response> otherincome_sync_documenttypechecklist_v1(pki_otherincome_id, opts)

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

api_instance = EzmaxApi::ObjectOtherincomeApi.new
pki_otherincome_id = 56 # Integer | 
opts = {
  body: { ... } # Object | 
}

begin
  # Synchronize Document type checklist
  result = api_instance.otherincome_sync_documenttypechecklist_v1(pki_otherincome_id, opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_sync_documenttypechecklist_v1: #{e}"
end
```

#### Using the otherincome_sync_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OtherincomeSyncDocumenttypechecklistV1Response>, Integer, Hash)> otherincome_sync_documenttypechecklist_v1_with_http_info(pki_otherincome_id, opts)

```ruby
begin
  # Synchronize Document type checklist
  data, status_code, headers = api_instance.otherincome_sync_documenttypechecklist_v1_with_http_info(pki_otherincome_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OtherincomeSyncDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectOtherincomeApi->otherincome_sync_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_otherincome_id** | **Integer** |  |  |
| **body** | **Object** |  | [optional] |

### Return type

[**OtherincomeSyncDocumenttypechecklistV1Response**](OtherincomeSyncDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

