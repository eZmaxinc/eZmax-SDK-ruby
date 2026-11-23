# EzmaxApi::EzmaxpartnerproductstagesubscriptionResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_ezmaxpartnerproductstagesubscription_id** | **Integer** | The unique ID of the Ezmaxpartnerproductstagesubscription |  |
| **fki_ezmaxpartnerproductstage_id** | **Integer** | The unique ID of the Ezmaxpartnerproductstage |  |
| **b_ezmaxpartnerproductstagesubscription_isinstalled** | **Boolean** | Whether the Ezmaxpartnerproductstagesubscription is installed or not |  |
| **obj_audit** | [**CommonAudit**](CommonAudit.md) |  |  |

## Example

```ruby
require 'Ezmaxapi'

instance = EzmaxApi::EzmaxpartnerproductstagesubscriptionResponse.new(
  pki_ezmaxpartnerproductstagesubscription_id: 16,
  fki_ezmaxpartnerproductstage_id: 16,
  b_ezmaxpartnerproductstagesubscription_isinstalled: false,
  obj_audit: null
)
```

