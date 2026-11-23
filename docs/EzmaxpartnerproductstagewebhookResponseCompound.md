# EzmaxApi::EzmaxpartnerproductstagewebhookResponseCompound

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_ezmaxpartnerproductstagewebhook_id** | **Integer** | The unique ID of the Ezmaxpartnerproductstagewebhook | [optional] |
| **fki_ezmaxpartnerproductstage_id** | **Integer** | The unique ID of the Ezmaxpartnerproductstage |  |
| **s_ezmaxpartnerproductstage_code** | **String** | The code of the sEzmaxpartnerproductstage | [optional] |
| **e_ezmaxpartnerproductstagewebhook_module** | [**FieldEEzmaxpartnerproductstagewebhookModule**](FieldEEzmaxpartnerproductstagewebhookModule.md) |  |  |
| **e_ezmaxpartnerproductstagewebhook_ezmaxpartnerevent** | [**FieldEEzmaxpartnerproductstagewebhookEzmaxpartnerevent**](FieldEEzmaxpartnerproductstagewebhookEzmaxpartnerevent.md) |  | [optional] |
| **e_ezmaxpartnerproductstagewebhook_ezsignevent** | [**FieldEEzmaxpartnerproductstagewebhookEzsignevent**](FieldEEzmaxpartnerproductstagewebhookEzsignevent.md) |  | [optional] |
| **e_ezmaxpartnerproductstagewebhook_managementevent** | [**FieldEEzmaxpartnerproductstagewebhookManagementevent**](FieldEEzmaxpartnerproductstagewebhookManagementevent.md) |  | [optional] |
| **e_ezmaxpartnerproductstagewebhook_realestateevent** | [**FieldEEzmaxpartnerproductstagewebhookRealestateevent**](FieldEEzmaxpartnerproductstagewebhookRealestateevent.md) |  | [optional] |
| **s_ezmaxpartnerproductstagewebhook_description** | **String** | The description of the Ezmaxpartnerproductstagewebhook | [optional] |
| **s_ezmaxpartnerproductstagewebhook_url** | **String** | The url of the Ezmaxpartnerproductstagewebhook | [optional] |
| **s_ezmaxpartnerproductstagewebhook_emailfailed** | **String** | The emailfailed of the Ezmaxpartnerproductstagewebhook | [optional] |

## Example

```ruby
require 'Ezmaxapi'

instance = EzmaxApi::EzmaxpartnerproductstagewebhookResponseCompound.new(
  pki_ezmaxpartnerproductstagewebhook_id: 182,
  fki_ezmaxpartnerproductstage_id: 16,
  s_ezmaxpartnerproductstage_code: Default,
  e_ezmaxpartnerproductstagewebhook_module: null,
  e_ezmaxpartnerproductstagewebhook_ezmaxpartnerevent: null,
  e_ezmaxpartnerproductstagewebhook_ezsignevent: null,
  e_ezmaxpartnerproductstagewebhook_managementevent: null,
  e_ezmaxpartnerproductstagewebhook_realestateevent: null,
  s_ezmaxpartnerproductstagewebhook_description: Default,
  s_ezmaxpartnerproductstagewebhook_url: https://www.example.com,
  s_ezmaxpartnerproductstagewebhook_emailfailed: email@example.com
)
```

