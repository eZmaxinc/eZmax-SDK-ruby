# EzmaxApi::ObjectEzmaxpartnerproductstageApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**ezmaxpartnerproductstage_get_ezmaxpartnerproductstagepermissions_v1**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstage_get_ezmaxpartnerproductstagepermissions_v1) | **GET** /1/object/ezmaxpartnerproductstage/{pkiEzmaxpartnerproductstageID}/getEzmaxpartnerproductstagepermissions | Retrieve an existing Ezmaxpartnerproductstage&#39;s Ezmaxpartnerproductstagepermissions |
| [**ezmaxpartnerproductstage_get_ezmaxpartnerproductstagewebhooks_v1**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstage_get_ezmaxpartnerproductstagewebhooks_v1) | **GET** /1/object/ezmaxpartnerproductstage/{pkiEzmaxpartnerproductstageID}/getEzmaxpartnerproductstagewebhooks | Retrieve an existing Ezmaxpartnerproductstage&#39;s Ezmaxpartnerproductstagewebhooks |
| [**ezmaxpartnerproductstage_get_list_v1**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstage_get_list_v1) | **GET** /1/object/ezmaxpartnerproductstage/getList | Retrieve Ezmaxpartnerproductstage list |
| [**ezmaxpartnerproductstage_get_object_v2**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstage_get_object_v2) | **GET** /2/object/ezmaxpartnerproductstage/{pkiEzmaxpartnerproductstageID} | Retrieve an existing Ezmaxpartnerproductstage |
| [**ezmaxpartnerproductstage_subscribe_v1**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstage_subscribe_v1) | **POST** /1/object/ezmaxpartnerproductstage/{pkiEzmaxpartnerproductstageID}/subscribe | Subscribe to the Ezmaxpartnerproductstage |
| [**ezmaxpartnerproductstage_unsubscribe_v1**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstage_unsubscribe_v1) | **POST** /1/object/ezmaxpartnerproductstage/{pkiEzmaxpartnerproductstageID}/unsubscribe | Unsubscribe to the Ezmaxpartnerproductstage |


## ezmaxpartnerproductstage_get_ezmaxpartnerproductstagepermissions_v1

> <EzmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1Response> ezmaxpartnerproductstage_get_ezmaxpartnerproductstagepermissions_v1(pki_ezmaxpartnerproductstage_id)

Retrieve an existing Ezmaxpartnerproductstage's Ezmaxpartnerproductstagepermissions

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

api_instance = EzmaxApi::ObjectEzmaxpartnerproductstageApi.new
pki_ezmaxpartnerproductstage_id = 56 # Integer | 

begin
  # Retrieve an existing Ezmaxpartnerproductstage's Ezmaxpartnerproductstagepermissions
  result = api_instance.ezmaxpartnerproductstage_get_ezmaxpartnerproductstagepermissions_v1(pki_ezmaxpartnerproductstage_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_get_ezmaxpartnerproductstagepermissions_v1: #{e}"
end
```

#### Using the ezmaxpartnerproductstage_get_ezmaxpartnerproductstagepermissions_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EzmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1Response>, Integer, Hash)> ezmaxpartnerproductstage_get_ezmaxpartnerproductstagepermissions_v1_with_http_info(pki_ezmaxpartnerproductstage_id)

```ruby
begin
  # Retrieve an existing Ezmaxpartnerproductstage's Ezmaxpartnerproductstagepermissions
  data, status_code, headers = api_instance.ezmaxpartnerproductstage_get_ezmaxpartnerproductstagepermissions_v1_with_http_info(pki_ezmaxpartnerproductstage_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EzmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_get_ezmaxpartnerproductstagepermissions_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_ezmaxpartnerproductstage_id** | **Integer** |  |  |

### Return type

[**EzmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1Response**](EzmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## ezmaxpartnerproductstage_get_ezmaxpartnerproductstagewebhooks_v1

> <EzmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1Response> ezmaxpartnerproductstage_get_ezmaxpartnerproductstagewebhooks_v1(pki_ezmaxpartnerproductstage_id)

Retrieve an existing Ezmaxpartnerproductstage's Ezmaxpartnerproductstagewebhooks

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

api_instance = EzmaxApi::ObjectEzmaxpartnerproductstageApi.new
pki_ezmaxpartnerproductstage_id = 56 # Integer | 

begin
  # Retrieve an existing Ezmaxpartnerproductstage's Ezmaxpartnerproductstagewebhooks
  result = api_instance.ezmaxpartnerproductstage_get_ezmaxpartnerproductstagewebhooks_v1(pki_ezmaxpartnerproductstage_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_get_ezmaxpartnerproductstagewebhooks_v1: #{e}"
end
```

#### Using the ezmaxpartnerproductstage_get_ezmaxpartnerproductstagewebhooks_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EzmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1Response>, Integer, Hash)> ezmaxpartnerproductstage_get_ezmaxpartnerproductstagewebhooks_v1_with_http_info(pki_ezmaxpartnerproductstage_id)

```ruby
begin
  # Retrieve an existing Ezmaxpartnerproductstage's Ezmaxpartnerproductstagewebhooks
  data, status_code, headers = api_instance.ezmaxpartnerproductstage_get_ezmaxpartnerproductstagewebhooks_v1_with_http_info(pki_ezmaxpartnerproductstage_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EzmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_get_ezmaxpartnerproductstagewebhooks_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_ezmaxpartnerproductstage_id** | **Integer** |  |  |

### Return type

[**EzmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1Response**](EzmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## ezmaxpartnerproductstage_get_list_v1

> <EzmaxpartnerproductstageGetListV1Response> ezmaxpartnerproductstage_get_list_v1(opts)

Retrieve Ezmaxpartnerproductstage list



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

api_instance = EzmaxApi::ObjectEzmaxpartnerproductstageApi.new
opts = {
  e_order_by: 'pkiEzmaxpartnerproductstageID_ASC', # String | Specify how you want the results to be sorted
  i_row_max: 56, # Integer | 
  i_row_offset: 56, # Integer | 
  accept_language: EzmaxApi::HeaderAcceptLanguage::, # HeaderAcceptLanguage | 
  s_filter: 's_filter_example' # String | 
}

begin
  # Retrieve Ezmaxpartnerproductstage list
  result = api_instance.ezmaxpartnerproductstage_get_list_v1(opts)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_get_list_v1: #{e}"
end
```

#### Using the ezmaxpartnerproductstage_get_list_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EzmaxpartnerproductstageGetListV1Response>, Integer, Hash)> ezmaxpartnerproductstage_get_list_v1_with_http_info(opts)

```ruby
begin
  # Retrieve Ezmaxpartnerproductstage list
  data, status_code, headers = api_instance.ezmaxpartnerproductstage_get_list_v1_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EzmaxpartnerproductstageGetListV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_get_list_v1_with_http_info: #{e}"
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

[**EzmaxpartnerproductstageGetListV1Response**](EzmaxpartnerproductstageGetListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet


## ezmaxpartnerproductstage_get_object_v2

> <EzmaxpartnerproductstageGetObjectV2Response> ezmaxpartnerproductstage_get_object_v2(pki_ezmaxpartnerproductstage_id)

Retrieve an existing Ezmaxpartnerproductstage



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

api_instance = EzmaxApi::ObjectEzmaxpartnerproductstageApi.new
pki_ezmaxpartnerproductstage_id = 56 # Integer | The unique ID of the Ezmaxpartnerproductstage

begin
  # Retrieve an existing Ezmaxpartnerproductstage
  result = api_instance.ezmaxpartnerproductstage_get_object_v2(pki_ezmaxpartnerproductstage_id)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_get_object_v2: #{e}"
end
```

#### Using the ezmaxpartnerproductstage_get_object_v2_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EzmaxpartnerproductstageGetObjectV2Response>, Integer, Hash)> ezmaxpartnerproductstage_get_object_v2_with_http_info(pki_ezmaxpartnerproductstage_id)

```ruby
begin
  # Retrieve an existing Ezmaxpartnerproductstage
  data, status_code, headers = api_instance.ezmaxpartnerproductstage_get_object_v2_with_http_info(pki_ezmaxpartnerproductstage_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EzmaxpartnerproductstageGetObjectV2Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_get_object_v2_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_ezmaxpartnerproductstage_id** | **Integer** | The unique ID of the Ezmaxpartnerproductstage |  |

### Return type

[**EzmaxpartnerproductstageGetObjectV2Response**](EzmaxpartnerproductstageGetObjectV2Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## ezmaxpartnerproductstage_subscribe_v1

> <EzmaxpartnerproductstageSubscribeV1Response> ezmaxpartnerproductstage_subscribe_v1(pki_ezmaxpartnerproductstage_id, body)

Subscribe to the Ezmaxpartnerproductstage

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

api_instance = EzmaxApi::ObjectEzmaxpartnerproductstageApi.new
pki_ezmaxpartnerproductstage_id = 56 # Integer | 
body = { ... } # Object | 

begin
  # Subscribe to the Ezmaxpartnerproductstage
  result = api_instance.ezmaxpartnerproductstage_subscribe_v1(pki_ezmaxpartnerproductstage_id, body)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_subscribe_v1: #{e}"
end
```

#### Using the ezmaxpartnerproductstage_subscribe_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EzmaxpartnerproductstageSubscribeV1Response>, Integer, Hash)> ezmaxpartnerproductstage_subscribe_v1_with_http_info(pki_ezmaxpartnerproductstage_id, body)

```ruby
begin
  # Subscribe to the Ezmaxpartnerproductstage
  data, status_code, headers = api_instance.ezmaxpartnerproductstage_subscribe_v1_with_http_info(pki_ezmaxpartnerproductstage_id, body)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EzmaxpartnerproductstageSubscribeV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_subscribe_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_ezmaxpartnerproductstage_id** | **Integer** |  |  |
| **body** | **Object** |  |  |

### Return type

[**EzmaxpartnerproductstageSubscribeV1Response**](EzmaxpartnerproductstageSubscribeV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## ezmaxpartnerproductstage_unsubscribe_v1

> <EzmaxpartnerproductstageUnsubscribeV1Response> ezmaxpartnerproductstage_unsubscribe_v1(pki_ezmaxpartnerproductstage_id, body)

Unsubscribe to the Ezmaxpartnerproductstage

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

api_instance = EzmaxApi::ObjectEzmaxpartnerproductstageApi.new
pki_ezmaxpartnerproductstage_id = 56 # Integer | 
body = { ... } # Object | 

begin
  # Unsubscribe to the Ezmaxpartnerproductstage
  result = api_instance.ezmaxpartnerproductstage_unsubscribe_v1(pki_ezmaxpartnerproductstage_id, body)
  p result
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_unsubscribe_v1: #{e}"
end
```

#### Using the ezmaxpartnerproductstage_unsubscribe_v1_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EzmaxpartnerproductstageUnsubscribeV1Response>, Integer, Hash)> ezmaxpartnerproductstage_unsubscribe_v1_with_http_info(pki_ezmaxpartnerproductstage_id, body)

```ruby
begin
  # Unsubscribe to the Ezmaxpartnerproductstage
  data, status_code, headers = api_instance.ezmaxpartnerproductstage_unsubscribe_v1_with_http_info(pki_ezmaxpartnerproductstage_id, body)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EzmaxpartnerproductstageUnsubscribeV1Response>
rescue EzmaxApi::ApiError => e
  puts "Error when calling ObjectEzmaxpartnerproductstageApi->ezmaxpartnerproductstage_unsubscribe_v1_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_ezmaxpartnerproductstage_id** | **Integer** |  |  |
| **body** | **Object** |  |  |

### Return type

[**EzmaxpartnerproductstageUnsubscribeV1Response**](EzmaxpartnerproductstageUnsubscribeV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

