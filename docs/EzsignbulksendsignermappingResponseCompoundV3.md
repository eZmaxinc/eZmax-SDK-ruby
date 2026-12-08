# EzmaxApi::EzsignbulksendsignermappingResponseCompoundV3

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_ezsignbulksendsignermapping_id** | **Integer** | The unique ID of the Ezsignbulksendsignermapping |  |
| **fki_ezsignbulksend_id** | **Integer** | The unique ID of the Ezsignbulksend |  |
| **fki_user_id** | **Integer** | The unique ID of the User | [optional] |
| **s_user_lastname** | **String** | The last name of the user | [optional] |
| **s_user_firstname** | **String** | The first name of the user | [optional] |
| **e_ezsignbulksendsignermapping_role** | [**FieldEEzsignbulksendsignermappingRole**](FieldEEzsignbulksendsignermappingRole.md) |  | [optional] |
| **s_ezsignbulksendsignermapping_description** | **String** | The description of the Ezsignbulksendsignermapping |  |

## Example

```ruby
require 'Ezmaxapi'

instance = EzmaxApi::EzsignbulksendsignermappingResponseCompoundV3.new(
  pki_ezsignbulksendsignermapping_id: 57,
  fki_ezsignbulksend_id: 8,
  fki_user_id: 70,
  s_user_lastname: Doe,
  s_user_firstname: John,
  e_ezsignbulksendsignermapping_role: null,
  s_ezsignbulksendsignermapping_description: Supervisor
)
```

