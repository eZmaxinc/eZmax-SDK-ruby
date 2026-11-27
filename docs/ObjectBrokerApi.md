# EzmaxApi::ObjectBrokerApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**broker_batch_download_v1**](ObjectBrokerApi.md#broker_batch_download_v1) | **POST** /1/object/broker/{pkiBrokerID}/batchDownload | Download multiples attachments from a Broker |
| [**broker_get_attachments_v1**](ObjectBrokerApi.md#broker_get_attachments_v1) | **GET** /1/object/broker/{pkiBrokerID}/getAttachments | Retrieve Broker&#39;s attachments |
| [**broker_get_autocomplete_v2**](ObjectBrokerApi.md#broker_get_autocomplete_v2) | **GET** /2/object/broker/getAutocomplete/{sSelector} | Retrieve Brokers and IDs |
| [**broker_get_communication_count_v1**](ObjectBrokerApi.md#broker_get_communication_count_v1) | **GET** /1/object/broker/{pkiBrokerID}/getCommunicationCount | Retrieve Communication count |
| [**broker_get_communication_list_v1**](ObjectBrokerApi.md#broker_get_communication_list_v1) | **GET** /1/object/broker/{pkiBrokerID}/getCommunicationList | Retrieve Communication list |
| [**broker_get_communicationrecipients_v1**](ObjectBrokerApi.md#broker_get_communicationrecipients_v1) | **GET** /1/object/broker/{pkiBrokerID}/getCommunicationrecipients | Retrieve Communication recipients |
| [**broker_get_communicationsenders_v1**](ObjectBrokerApi.md#broker_get_communicationsenders_v1) | **GET** /1/object/broker/{pkiBrokerID}/getCommunicationsenders | Retrieve Communication senders |
| [**broker_get_documenttypechecklist_v1**](ObjectBrokerApi.md#broker_get_documenttypechecklist_v1) | **GET** /1/object/broker/{pkiBrokerID}/getDocumenttypechecklist | Retrieve Document type checklist |
| [**broker_get_list_v1**](ObjectBrokerApi.md#broker_get_list_v1) | **GET** /1/object/broker/getList | Retrieve Broker list |
| [**broker_import_into_edmv1**](ObjectBrokerApi.md#broker_import_into_edmv1) | **POST** /1/object/broker/{pkiBrokerID}/importIntoEDM | Import attachments into the Broker |
| [**broker_sync_documenttypechecklist_v1**](ObjectBrokerApi.md#broker_sync_documenttypechecklist_v1) | **POST** /1/object/broker/{pkiBrokerID}/syncDocumenttypechecklist | Synchronize Document type checklist |


## broker_batch_download_v1

> File broker_batch_download_v1(pki_broker_id, broker_batch_download_v1_request)

Download multiples attachments from a Broker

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

api_instance = EzmaxApi::ObjectBrokerApi.new
pki_broker_id = 56 # Integer | 
broker_batch_download_v1_request = EzmaxApi::BrokerBatchDownloadV1Request.new({a_pki_attachment_id: [1]}) # BrokerBatchDownloadV1Request | 

begin
  # Download multiples attachments from a Broker
  result = api_instance.broker_batch_download_v1(pki_broker_id, broker_batch_download_v1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_batch_download_v1: #{e}"
end
```

#### Using the broker_batch_download_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> broker_batch_download_v1_with_http_info(pki_broker_id, broker_batch_download_v1_request)

```ruby
begin
  # Download multiples attachments from a Broker
  data, status_code, headers = api_instance.broker_batch_download_v1_with_http_info(pki_broker_id, broker_batch_download_v1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_batch_download_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_broker_id** | **Integer** |  |  |
| **broker_batch_download_v1_request** | [**BrokerBatchDownloadV1Request**](BrokerBatchDownloadV1Request.md) |  |  |

### Return type

**File**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/zip, text/xml, application/json


## broker_get_attachments_v1

> <BrokerGetAttachmentsV1Response> broker_get_attachments_v1(pki_broker_id)

Retrieve Broker's attachments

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

api_instance = EzmaxApi::ObjectBrokerApi.new
pki_broker_id = 56 # Integer | 

begin
  # Retrieve Broker's attachments
  result = api_instance.broker_get_attachments_v1(pki_broker_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_attachments_v1: #{e}"
end
```

#### Using the broker_get_attachments_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BrokerGetAttachmentsV1Response>, Integer, Hash)> broker_get_attachments_v1_with_http_info(pki_broker_id)

```ruby
begin
  # Retrieve Broker's attachments
  data, status_code, headers = api_instance.broker_get_attachments_v1_with_http_info(pki_broker_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BrokerGetAttachmentsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_attachments_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_broker_id** | **Integer** |  |  |

### Return type

[**BrokerGetAttachmentsV1Response**](BrokerGetAttachmentsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## broker_get_autocomplete_v2

> <BrokerGetAutocompleteV2Response> broker_get_autocomplete_v2(s_selector, opts)

Retrieve Brokers and IDs

Get the list of Broker to be used in a dropdown or autocomplete control.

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

api_instance = EzmaxApi::ObjectBrokerApi.new
s_selector = 'All' # String | The type of Brokers to return
opts = {
  e_filter_active: 'All', # String | Specify which results we want to display.
  s_query: 's_query_example', # String | Allow to filter the returned results
  accept_language: EzmaxApi::HeaderAcceptLanguage:: # HeaderAcceptLanguage | 
}

begin
  # Retrieve Brokers and IDs
  result = api_instance.broker_get_autocomplete_v2(s_selector, opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_autocomplete_v2: #{e}"
end
```

#### Using the broker_get_autocomplete_v2_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BrokerGetAutocompleteV2Response>, Integer, Hash)> broker_get_autocomplete_v2_with_http_info(s_selector, opts)

```ruby
begin
  # Retrieve Brokers and IDs
  data, status_code, headers = api_instance.broker_get_autocomplete_v2_with_http_info(s_selector, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BrokerGetAutocompleteV2Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_autocomplete_v2_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **s_selector** | **String** | The type of Brokers to return |  |
| **e_filter_active** | **String** | Specify which results we want to display. | [optional][default to &#39;Active&#39;] |
| **s_query** | **String** | Allow to filter the returned results | [optional] |
| **accept_language** | [**HeaderAcceptLanguage**](.md) |  | [optional] |

### Return type

[**BrokerGetAutocompleteV2Response**](BrokerGetAutocompleteV2Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## broker_get_communication_count_v1

> <BrokerGetCommunicationCountV1Response> broker_get_communication_count_v1(pki_broker_id)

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

api_instance = EzmaxApi::ObjectBrokerApi.new
pki_broker_id = 56 # Integer | 

begin
  # Retrieve Communication count
  result = api_instance.broker_get_communication_count_v1(pki_broker_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_communication_count_v1: #{e}"
end
```

#### Using the broker_get_communication_count_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BrokerGetCommunicationCountV1Response>, Integer, Hash)> broker_get_communication_count_v1_with_http_info(pki_broker_id)

```ruby
begin
  # Retrieve Communication count
  data, status_code, headers = api_instance.broker_get_communication_count_v1_with_http_info(pki_broker_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BrokerGetCommunicationCountV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_communication_count_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_broker_id** | **Integer** |  |  |

### Return type

[**BrokerGetCommunicationCountV1Response**](BrokerGetCommunicationCountV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## broker_get_communication_list_v1

> <BrokerGetCommunicationListV1Response> broker_get_communication_list_v1(pki_broker_id)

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

api_instance = EzmaxApi::ObjectBrokerApi.new
pki_broker_id = 56 # Integer | 

begin
  # Retrieve Communication list
  result = api_instance.broker_get_communication_list_v1(pki_broker_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_communication_list_v1: #{e}"
end
```

#### Using the broker_get_communication_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BrokerGetCommunicationListV1Response>, Integer, Hash)> broker_get_communication_list_v1_with_http_info(pki_broker_id)

```ruby
begin
  # Retrieve Communication list
  data, status_code, headers = api_instance.broker_get_communication_list_v1_with_http_info(pki_broker_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BrokerGetCommunicationListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_communication_list_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_broker_id** | **Integer** |  |  |

### Return type

[**BrokerGetCommunicationListV1Response**](BrokerGetCommunicationListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## broker_get_communicationrecipients_v1

> <BrokerGetCommunicationrecipientsV1Response> broker_get_communicationrecipients_v1(pki_broker_id)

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

api_instance = EzmaxApi::ObjectBrokerApi.new
pki_broker_id = 56 # Integer | 

begin
  # Retrieve Communication recipients
  result = api_instance.broker_get_communicationrecipients_v1(pki_broker_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_communicationrecipients_v1: #{e}"
end
```

#### Using the broker_get_communicationrecipients_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BrokerGetCommunicationrecipientsV1Response>, Integer, Hash)> broker_get_communicationrecipients_v1_with_http_info(pki_broker_id)

```ruby
begin
  # Retrieve Communication recipients
  data, status_code, headers = api_instance.broker_get_communicationrecipients_v1_with_http_info(pki_broker_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BrokerGetCommunicationrecipientsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_communicationrecipients_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_broker_id** | **Integer** |  |  |

### Return type

[**BrokerGetCommunicationrecipientsV1Response**](BrokerGetCommunicationrecipientsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## broker_get_communicationsenders_v1

> <BrokerGetCommunicationsendersV1Response> broker_get_communicationsenders_v1(pki_broker_id)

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

api_instance = EzmaxApi::ObjectBrokerApi.new
pki_broker_id = 56 # Integer | 

begin
  # Retrieve Communication senders
  result = api_instance.broker_get_communicationsenders_v1(pki_broker_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_communicationsenders_v1: #{e}"
end
```

#### Using the broker_get_communicationsenders_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BrokerGetCommunicationsendersV1Response>, Integer, Hash)> broker_get_communicationsenders_v1_with_http_info(pki_broker_id)

```ruby
begin
  # Retrieve Communication senders
  data, status_code, headers = api_instance.broker_get_communicationsenders_v1_with_http_info(pki_broker_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BrokerGetCommunicationsendersV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_communicationsenders_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_broker_id** | **Integer** |  |  |

### Return type

[**BrokerGetCommunicationsendersV1Response**](BrokerGetCommunicationsendersV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## broker_get_documenttypechecklist_v1

> <BrokerGetDocumenttypechecklistV1Response> broker_get_documenttypechecklist_v1(pki_broker_id)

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

api_instance = EzmaxApi::ObjectBrokerApi.new
pki_broker_id = 56 # Integer | 

begin
  # Retrieve Document type checklist
  result = api_instance.broker_get_documenttypechecklist_v1(pki_broker_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_documenttypechecklist_v1: #{e}"
end
```

#### Using the broker_get_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BrokerGetDocumenttypechecklistV1Response>, Integer, Hash)> broker_get_documenttypechecklist_v1_with_http_info(pki_broker_id)

```ruby
begin
  # Retrieve Document type checklist
  data, status_code, headers = api_instance.broker_get_documenttypechecklist_v1_with_http_info(pki_broker_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BrokerGetDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_broker_id** | **Integer** |  |  |

### Return type

[**BrokerGetDocumenttypechecklistV1Response**](BrokerGetDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## broker_get_list_v1

> <BrokerGetListV1Response> broker_get_list_v1(opts)

Retrieve Broker list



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

api_instance = EzmaxApi::ObjectBrokerApi.new
opts = {
  e_order_by: 'pkiBrokerID_ASC', # String | Specify how you want the results to be sorted
  i_row_max: 56, # Integer | 
  i_row_offset: 56, # Integer | 
  accept_language: EzmaxApi::HeaderAcceptLanguage::, # HeaderAcceptLanguage | 
  s_filter: 's_filter_example' # String | 
}

begin
  # Retrieve Broker list
  result = api_instance.broker_get_list_v1(opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_list_v1: #{e}"
end
```

#### Using the broker_get_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BrokerGetListV1Response>, Integer, Hash)> broker_get_list_v1_with_http_info(opts)

```ruby
begin
  # Retrieve Broker list
  data, status_code, headers = api_instance.broker_get_list_v1_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BrokerGetListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_get_list_v1_with_http_info: #{e}"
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

[**BrokerGetListV1Response**](BrokerGetListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet


## broker_import_into_edmv1

> <BrokerImportIntoEDMV1Response> broker_import_into_edmv1(pki_broker_id, broker_import_into_edmv1_request)

Import attachments into the Broker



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

api_instance = EzmaxApi::ObjectBrokerApi.new
pki_broker_id = 56 # Integer | 
broker_import_into_edmv1_request = EzmaxApi::BrokerImportIntoEDMV1Request.new({a_obj_attachment: [EzmaxApi::CustomAttachmentImportIntoEDMRequest.new({e_attachment_source: 'Attachment', s_attachment_name: 'Document.pdf', s_attachment_category: 'Inscription', e_attachment_privacy: EzmaxApi::FieldEAttachmentPrivacy::ALL})]}) # BrokerImportIntoEDMV1Request | 

begin
  # Import attachments into the Broker
  result = api_instance.broker_import_into_edmv1(pki_broker_id, broker_import_into_edmv1_request)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_import_into_edmv1: #{e}"
end
```

#### Using the broker_import_into_edmv1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BrokerImportIntoEDMV1Response>, Integer, Hash)> broker_import_into_edmv1_with_http_info(pki_broker_id, broker_import_into_edmv1_request)

```ruby
begin
  # Import attachments into the Broker
  data, status_code, headers = api_instance.broker_import_into_edmv1_with_http_info(pki_broker_id, broker_import_into_edmv1_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BrokerImportIntoEDMV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_import_into_edmv1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_broker_id** | **Integer** |  |  |
| **broker_import_into_edmv1_request** | [**BrokerImportIntoEDMV1Request**](BrokerImportIntoEDMV1Request.md) |  |  |

### Return type

[**BrokerImportIntoEDMV1Response**](BrokerImportIntoEDMV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## broker_sync_documenttypechecklist_v1

> <BrokerSyncDocumenttypechecklistV1Response> broker_sync_documenttypechecklist_v1(pki_broker_id, opts)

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

api_instance = EzmaxApi::ObjectBrokerApi.new
pki_broker_id = 56 # Integer | 
opts = {
  body: { ... } # Object | 
}

begin
  # Synchronize Document type checklist
  result = api_instance.broker_sync_documenttypechecklist_v1(pki_broker_id, opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_sync_documenttypechecklist_v1: #{e}"
end
```

#### Using the broker_sync_documenttypechecklist_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BrokerSyncDocumenttypechecklistV1Response>, Integer, Hash)> broker_sync_documenttypechecklist_v1_with_http_info(pki_broker_id, opts)

```ruby
begin
  # Synchronize Document type checklist
  data, status_code, headers = api_instance.broker_sync_documenttypechecklist_v1_with_http_info(pki_broker_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BrokerSyncDocumenttypechecklistV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectBrokerApi->broker_sync_documenttypechecklist_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_broker_id** | **Integer** |  |  |
| **body** | **Object** |  | [optional] |

### Return type

[**BrokerSyncDocumenttypechecklistV1Response**](BrokerSyncDocumenttypechecklistV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

