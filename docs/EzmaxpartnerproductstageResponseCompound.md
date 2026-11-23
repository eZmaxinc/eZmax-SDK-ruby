# EzmaxApi::EzmaxpartnerproductstageResponseCompound

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_ezmaxpartnerproductstage_id** | **Integer** | The unique ID of the Ezmaxpartnerproductstage |  |
| **fki_ezmaxpartnerproduct_id** | **Integer** | The unique ID of the Ezmaxpartnerproduct |  |
| **e_ezmaxpartnerproductstage_code** | [**FieldEEzmaxpartnerproductstageCode**](FieldEEzmaxpartnerproductstageCode.md) |  |  |
| **e_ezmaxpartnerproductstage_installationtype** | [**FieldEEzmaxpartnerproductstageInstallationtype**](FieldEEzmaxpartnerproductstageInstallationtype.md) |  |  |
| **b_ezmaxpartnerproductstage_published** | **Boolean** | Whether the Ezmaxpartnerproducstage is published or not |  |
| **b_ezmaxpartnerproductstage_installed** | **Boolean** | Whether the Ezmaxpartnerproductstage is installed or not |  |
| **obj_ezmaxpartnerproductstagesubscription** | [**EzmaxpartnerproductstagesubscriptionResponse**](EzmaxpartnerproductstagesubscriptionResponse.md) |  | [optional] |

## Example

```ruby
require 'Ezmaxapi'

instance = EzmaxApi::EzmaxpartnerproductstageResponseCompound.new(
  pki_ezmaxpartnerproductstage_id: 16,
  fki_ezmaxpartnerproduct_id: 16,
  e_ezmaxpartnerproductstage_code: null,
  e_ezmaxpartnerproductstage_installationtype: null,
  b_ezmaxpartnerproductstage_published: false,
  b_ezmaxpartnerproductstage_installed: false,
  obj_ezmaxpartnerproductstagesubscription: null
)
```

