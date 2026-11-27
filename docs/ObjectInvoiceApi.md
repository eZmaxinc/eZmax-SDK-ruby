# EzmaxApi::ObjectInvoiceApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**invoice_batch_download_v1**](ObjectInvoiceApi.md#invoice_batch_download_v1) | **POST** /1/object/invoice/{pkiInvoiceID}/batchDownload | Download multiples attachments from an Invoice |
| [**invoice_get_attachments_v1**](ObjectInvoiceApi.md#invoice_get_attachments_v1) | **GET** /1/object/invoice/{pkiInvoiceID}/getAttachments | Retrieve Invoice&#39;s Attachments |
| [**invoice_get_communication_count_v1**](ObjectInvoiceApi.md#invoice_get_communication_count_v1) | **GET** /1/object/invoice/{pkiInvoiceID}/getCommunicationCount | Retrieve Communication count |
| [**invoice_get_communication_list_v1**](ObjectInvoiceApi.md#invoice_get_communication_list_v1) | **GET** /1/object/invoice/{pkiInvoiceID}/getCommunicationList | Retrieve Communication list |
| [**invoice_get_communicationrecipients_v1**](ObjectInvoiceApi.md#invoice_get_communicationrecipients_v1) | **GET** /1/object/invoice/{pkiInvoiceID}/getCommunicationrecipients | Retrieve Invoice&#39;s Communicationrecipient |
| [**invoice_get_communicationsenders_v1**](ObjectInvoiceApi.md#invoice_get_communicationsenders_v1) | **GET** /1/object/invoice/{pkiInvoiceID}/getCommunicationsenders | Retrieve Invoice&#39;s Communicationsender |
| [**invoice_get_documenttypechecklist_v1**](ObjectInvoiceApi.md#invoice_get_documenttypechecklist_v1) | **GET** /1/object/invoice/{pkiInvoiceID}/getDocumenttypechecklist | Retrieve Document type checklist |
| [**invoice_get_list_v1**](ObjectInvoiceApi.md#invoice_get_list_v1) | **GET** /1/object/invoice/getList | Retrieve Invoice list |
| [**invoice_import_into_edmv1**](ObjectInvoiceApi.md#invoice_import_into_edmv1) | **POST** /1/object/invoice/{pkiInvoiceID}/importIntoEDM | Import attachments into the Invoice |
| [**invoice_sync_documenttypechecklist_v1**](ObjectInvoiceApi.md#invoice_sync_documenttypechecklist_v1) | **POST** /1/object/invoice/{pkiInvoiceID}/syncDocumenttypechecklist | Synchronize Document type checklist |


## invoice_batch_download_v1

> File invoice_batch_download_v1(pki_invoice_id, invoice_batch_download_v1_request)

Download multiples attachments from an Invoice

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

api_instance = EzmaxApi::ObjectInvoiceApi.new
pki_invoice_id = 56 # Integer | 
invoice_batch_download_v1_request = EzmaxApi::InvoiceBatchDownloadV1Request.new({a_pki_attachment_id: [1]}) # InvoiceBatchDownloadV1Request | 

begin
  # Download multiples attachments from an Invoice
  result = api_instance.invoice_batch_download_v1(pki_invoice_id, invoice_batch_download_v1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_batch_download_v1: #{e}"
end
```

#### Using the invoice_batch_download_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> invoice_batch_download_v1_with_http_info(pki_invoice_id, invoice_batch_download_v1_request)

```ruby
begin
  # Download multiples attachments from an Invoice
  data, status_code, headers = api_instance.invoice_batch_download_v1_with_http_info(pki_invoice_id, invoice_batch_download_v1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_batch_download_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_invoice_id** | **Integer** |  |  |
| **invoice_batch_download_v1_request** | [**InvoiceBatchDownloadV1Request**](InvoiceBatchDownloadV1Request.md) |  |  |

### Return type

**File**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/zip, text/xml, application/json


## invoice_get_attachments_v1

> <InvoiceGetAttachmentsV1Response> invoice_get_attachments_v1(pki_invoice_id)

Retrieve Invoice's Attachments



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

api_instance = EzmaxApi::ObjectInvoiceApi.new
pki_invoice_id = 56 # Integer | 

begin
  # Retrieve Invoice's Attachments
  result = api_instance.invoice_get_attachments_v1(pki_invoice_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_attachments_v1: #{e}"
end
```

#### Using the invoice_get_attachments_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoiceGetAttachmentsV1Response>, Integer, Hash)> invoice_get_attachments_v1_with_http_info(pki_invoice_id)

```ruby
begin
  # Retrieve Invoice's Attachments
  data, status_code, headers = api_instance.invoice_get_attachments_v1_with_http_info(pki_invoice_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoiceGetAttachmentsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_attachments_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_invoice_id** | **Integer** |  |  |

### Return type

[**InvoiceGetAttachmentsV1Response**](InvoiceGetAttachmentsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## invoice_get_communication_count_v1

> <InvoiceGetCommunicationCountV1Response> invoice_get_communication_count_v1(pki_invoice_id)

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

api_instance = EzmaxApi::ObjectInvoiceApi.new
pki_invoice_id = 56 # Integer | 

begin
  # Retrieve Communication count
  result = api_instance.invoice_get_communication_count_v1(pki_invoice_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_communication_count_v1: #{e}"
end
```

#### Using the invoice_get_communication_count_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoiceGetCommunicationCountV1Response>, Integer, Hash)> invoice_get_communication_count_v1_with_http_info(pki_invoice_id)

```ruby
begin
  # Retrieve Communication count
  data, status_code, headers = api_instance.invoice_get_communication_count_v1_with_http_info(pki_invoice_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoiceGetCommunicationCountV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_communication_count_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_invoice_id** | **Integer** |  |  |

### Return type

[**InvoiceGetCommunicationCountV1Response**](InvoiceGetCommunicationCountV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## invoice_get_communication_list_v1

> <InvoiceGetCommunicationListV1Response> invoice_get_communication_list_v1(pki_invoice_id)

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

api_instance = EzmaxApi::ObjectInvoiceApi.new
pki_invoice_id = 56 # Integer | 

begin
  # Retrieve Communication list
  result = api_instance.invoice_get_communication_list_v1(pki_invoice_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_communication_list_v1: #{e}"
end
```

#### Using the invoice_get_communication_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoiceGetCommunicationListV1Response>, Integer, Hash)> invoice_get_communication_list_v1_with_http_info(pki_invoice_id)

```ruby
begin
  # Retrieve Communication list
  data, status_code, headers = api_instance.invoice_get_communication_list_v1_with_http_info(pki_invoice_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoiceGetCommunicationListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_communication_list_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_invoice_id** | **Integer** |  |  |

### Return type

[**InvoiceGetCommunicationListV1Response**](InvoiceGetCommunicationListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## invoice_get_communicationrecipients_v1

> <InvoiceGetCommunicationrecipientsV1Response> invoice_get_communicationrecipients_v1(pki_invoice_id)

Retrieve Invoice's Communicationrecipient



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

api_instance = EzmaxApi::ObjectInvoiceApi.new
pki_invoice_id = 56 # Integer | 

begin
  # Retrieve Invoice's Communicationrecipient
  result = api_instance.invoice_get_communicationrecipients_v1(pki_invoice_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_communicationrecipients_v1: #{e}"
end
```

#### Using the invoice_get_communicationrecipients_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoiceGetCommunicationrecipientsV1Response>, Integer, Hash)> invoice_get_communicationrecipients_v1_with_http_info(pki_invoice_id)

```ruby
begin
  # Retrieve Invoice's Communicationrecipient
  data, status_code, headers = api_instance.invoice_get_communicationrecipients_v1_with_http_info(pki_invoice_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoiceGetCommunicationrecipientsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_communicationrecipients_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_invoice_id** | **Integer** |  |  |

### Return type

[**InvoiceGetCommunicationrecipientsV1Response**](InvoiceGetCommunicationrecipientsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## invoice_get_communicationsenders_v1

> <InvoiceGetCommunicationsendersV1Response> invoice_get_communicationsenders_v1(pki_invoice_id)

Retrieve Invoice's Communicationsender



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

api_instance = EzmaxApi::ObjectInvoiceApi.new
pki_invoice_id = 56 # Integer | 

begin
  # Retrieve Invoice's Communicationsender
  result = api_instance.invoice_get_communicationsenders_v1(pki_invoice_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_communicationsenders_v1: #{e}"
end
```

#### Using the invoice_get_communicationsenders_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoiceGetCommunicationsendersV1Response>, Integer, Hash)> invoice_get_communicationsenders_v1_with_http_info(pki_invoice_id)

```ruby
begin
  # Retrieve Invoice's Communicationsender
  data, status_code, headers = api_instance.invoice_get_communicationsenders_v1_with_http_info(pki_invoice_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoiceGetCommunicationsendersV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_communicationsenders_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_invoice_id** | **Integer** |  |  |

### Return type

[**InvoiceGetCommunicationsendersV1Response**](InvoiceGetCommunicationsendersV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## invoice_get_documenttypechecklist_v1

> <InvoiceGetDocumenttypechecklistV1Response> invoice_get_documenttypechecklist_v1(pki_invoice_id)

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

api_instance = EzmaxApi::ObjectInvoiceApi.new
pki_invoice_id = 56 # Integer | 

begin
  # Retrieve Document type checklist
  result = api_instance.invoice_get_documenttypechecklist_v1(pki_invoice_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_documenttypechecklist_v1: #{e}"
end
```

#### Using the invoice_get_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoiceGetDocumenttypechecklistV1Response>, Integer, Hash)> invoice_get_documenttypechecklist_v1_with_http_info(pki_invoice_id)

```ruby
begin
  # Retrieve Document type checklist
  data, status_code, headers = api_instance.invoice_get_documenttypechecklist_v1_with_http_info(pki_invoice_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoiceGetDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_invoice_id** | **Integer** |  |  |

### Return type

[**InvoiceGetDocumenttypechecklistV1Response**](InvoiceGetDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## invoice_get_list_v1

> <InvoiceGetListV1Response> invoice_get_list_v1(opts)

Retrieve Invoice list

Enum values that can be filtered in query parameter *sFilter*:  | Variable | Valid values | |---|---| | eInvoiceType | Commission<br>CommissionAdvance<br>Financed<br>Manual<br>Monthly |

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

api_instance = EzmaxApi::ObjectInvoiceApi.new
opts = {
  e_order_by: 'pkiInvoiceID_ASC', # String | Specify how you want the results to be sorted
  i_row_max: 56, # Integer | 
  i_row_offset: 56, # Integer | 
  accept_language: EzmaxApi::HeaderAcceptLanguage::, # HeaderAcceptLanguage | 
  s_filter: 's_filter_example' # String | 
}

begin
  # Retrieve Invoice list
  result = api_instance.invoice_get_list_v1(opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_list_v1: #{e}"
end
```

#### Using the invoice_get_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoiceGetListV1Response>, Integer, Hash)> invoice_get_list_v1_with_http_info(opts)

```ruby
begin
  # Retrieve Invoice list
  data, status_code, headers = api_instance.invoice_get_list_v1_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoiceGetListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_get_list_v1_with_http_info: #{e}"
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

[**InvoiceGetListV1Response**](InvoiceGetListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet


## invoice_import_into_edmv1

> <InvoiceImportIntoEDMV1Response> invoice_import_into_edmv1(pki_invoice_id, invoice_import_into_edmv1_request)

Import attachments into the Invoice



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

api_instance = EzmaxApi::ObjectInvoiceApi.new
pki_invoice_id = 56 # Integer | 
invoice_import_into_edmv1_request = EzmaxApi::InvoiceImportIntoEDMV1Request.new({a_obj_attachment: [EzmaxApi::CustomAttachmentImportIntoEDMRequest.new({e_attachment_source: 'Attachment', s_attachment_name: 'Document.pdf', s_attachment_category: 'Inscription', e_attachment_privacy: EzmaxApi::FieldEAttachmentPrivacy::ALL})]}) # InvoiceImportIntoEDMV1Request | 

begin
  # Import attachments into the Invoice
  result = api_instance.invoice_import_into_edmv1(pki_invoice_id, invoice_import_into_edmv1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_import_into_edmv1: #{e}"
end
```

#### Using the invoice_import_into_edmv1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoiceImportIntoEDMV1Response>, Integer, Hash)> invoice_import_into_edmv1_with_http_info(pki_invoice_id, invoice_import_into_edmv1_request)

```ruby
begin
  # Import attachments into the Invoice
  data, status_code, headers = api_instance.invoice_import_into_edmv1_with_http_info(pki_invoice_id, invoice_import_into_edmv1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoiceImportIntoEDMV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_import_into_edmv1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_invoice_id** | **Integer** |  |  |
| **invoice_import_into_edmv1_request** | [**InvoiceImportIntoEDMV1Request**](InvoiceImportIntoEDMV1Request.md) |  |  |

### Return type

[**InvoiceImportIntoEDMV1Response**](InvoiceImportIntoEDMV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## invoice_sync_documenttypechecklist_v1

> <InvoiceSyncDocumenttypechecklistV1Response> invoice_sync_documenttypechecklist_v1(pki_invoice_id, opts)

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

api_instance = EzmaxApi::ObjectInvoiceApi.new
pki_invoice_id = 56 # Integer | 
opts = {
  body: { ... } # Object | 
}

begin
  # Synchronize Document type checklist
  result = api_instance.invoice_sync_documenttypechecklist_v1(pki_invoice_id, opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_sync_documenttypechecklist_v1: #{e}"
end
```

#### Using the invoice_sync_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoiceSyncDocumenttypechecklistV1Response>, Integer, Hash)> invoice_sync_documenttypechecklist_v1_with_http_info(pki_invoice_id, opts)

```ruby
begin
  # Synchronize Document type checklist
  data, status_code, headers = api_instance.invoice_sync_documenttypechecklist_v1_with_http_info(pki_invoice_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoiceSyncDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectInvoiceApi->invoice_sync_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_invoice_id** | **Integer** |  |  |
| **body** | **Object** |  | [optional] |

### Return type

[**InvoiceSyncDocumenttypechecklistV1Response**](InvoiceSyncDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

