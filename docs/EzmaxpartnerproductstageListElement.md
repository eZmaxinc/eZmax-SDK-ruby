# EzmaxApi::EzmaxpartnerproductstageListElement

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_ezmaxpartnerproductstage_id** | **Integer** | The unique ID of the Ezmaxpartnerproductstage |  |
| **efks_ezmaxcustomer_code** | **String** | The Ezmaxcustomer code |  |
| **fki_ezmaxpartnerproduct_id** | **Integer** | The unique ID of the Ezmaxpartnerproduct |  |
| **s_ezmaxpartnerproduct_name_x** | **String** | The name of the Ezmaxpartnerproduct in the language of the requester |  |
| **s_ezmaxpartnerproduct_shortdescription_x** | **String** | The short description of the Ezmaxpartnerproduct in the language of the requester |  |
| **s_ezmaxpartnerproduct_logourl_x** | **String** | The url of the logo in the language of the requester |  |
| **fki_ezmaxpartner_id** | **Integer** | The unique ID of the Ezmaxpartner |  |
| **s_ezmaxpartner_name_x** | **String** | The name of the Ezmaxpartner in the language of the requester |  |
| **e_ezmaxpartnerproductstage_code** | [**FieldEEzmaxpartnerproductstageCode**](FieldEEzmaxpartnerproductstageCode.md) |  |  |
| **e_ezmaxpartnerproductstage_installationtype** | [**FieldEEzmaxpartnerproductstageInstallationtype**](FieldEEzmaxpartnerproductstageInstallationtype.md) |  |  |
| **b_ezmaxpartnerproductstage_published** | **Boolean** | Whether the Ezmaxpartnerproducstage is published or not |  |
| **b_ezmaxpartnerproductstage_installed** | **Boolean** | Whether the Ezmaxpartnerproductstage is installed or not |  |

## Example

```ruby
require 'Ezmaxapi'

instance = EzmaxApi::EzmaxpartnerproductstageListElement.new(
  pki_ezmaxpartnerproductstage_id: 16,
  efks_ezmaxcustomer_code: demo,
  fki_ezmaxpartnerproduct_id: 16,
  s_ezmaxpartnerproduct_name_x: eZsign,
  s_ezmaxpartnerproduct_shortdescription_x: This is a software to e-sign documents,
  s_ezmaxpartnerproduct_logourl_x: http://www.website.com/avatar.jpg,
  fki_ezmaxpartner_id: 12,
  s_ezmaxpartner_name_x: eZmax,
  e_ezmaxpartnerproductstage_code: null,
  e_ezmaxpartnerproductstage_installationtype: null,
  b_ezmaxpartnerproductstage_published: false,
  b_ezmaxpartnerproductstage_installed: false
)
```

