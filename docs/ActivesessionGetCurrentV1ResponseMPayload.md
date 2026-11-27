# EzmaxApi::ActivesessionGetCurrentV1ResponseMPayload

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **e_activesession_usertype** | [**FieldEActivesessionUsertype**](FieldEActivesessionUsertype.md) |  |  |
| **e_activesession_origin** | [**FieldEActivesessionOrigin**](FieldEActivesessionOrigin.md) |  |  |
| **e_activesession_weekdaystart** | [**FieldEActivesessionWeekdaystart**](FieldEActivesessionWeekdaystart.md) |  |  |
| **fki_language_id** | **Integer** | The unique ID of the Language.  Valid values:  |Value|Description| |-|-| |1|French| |2|English| |  |
| **fki_company_id** | **Integer** | The unique ID of the Company |  |
| **s_company_name_x** | **String** | The Name of the Company in the language of the requester |  |
| **fki_department_id** | **Integer** | The unique ID of the Department |  |
| **s_department_name_x** | **String** | The Name of the Department in the language of the requester |  |
| **b_activesession_debug** | **Boolean** | Whether the active session is in debug or not |  |
| **b_activesession_issuperadmin** | **Boolean** | Whether the active session is superadmin or not |  |
| **b_activesession_attachment** | **Boolean** | Whether the user can access attachments when their session is cloned | [optional] |
| **b_activesession_canafe** | **Boolean** | Can access canafe when we clone a user | [optional] |
| **b_activesession_financial** | **Boolean** | Can access financial element when we clone a user | [optional] |
| **b_activesession_realestatecompleted** | **Boolean** | Can access closed realestate folders when we clone a user | [optional] |
| **e_activesession_ezsign** | [**FieldEActivesessionEzsign**](FieldEActivesessionEzsign.md) |  | [optional] |
| **e_activesession_ezsignaccess** | [**FieldEActivesessionEzsignaccess**](FieldEActivesessionEzsignaccess.md) |  |  |
| **e_activesession_ezsignprepaid** | [**FieldEActivesessionEzsignprepaid**](FieldEActivesessionEzsignprepaid.md) |  | [optional] |
| **e_activesession_realestateinprogress** | [**FieldEActivesessionRealestateinprogress**](FieldEActivesessionRealestateinprogress.md) |  | [optional] |
| **pks_customer_code** | **String** | The customer code assigned to your account |  |
| **fki_systemconfigurationtype_id** | **Integer** | The unique ID of the Systemconfigurationtype |  |
| **fki_signature_id** | **Integer** | The unique ID of the Signature | [optional] |
| **fki_ezsignuser_id** | **Integer** | The unique ID of the Ezsignuser | [optional] |
| **b_systemconfiguration_ezsignpaidbyoffice** | **Boolean** | Whether if Ezsign is paid by the company or not | [optional] |
| **e_systemconfiguration_ezsignofficeplan** | [**FieldESystemconfigurationEzsignofficeplan**](FieldESystemconfigurationEzsignofficeplan.md) |  | [optional] |
| **e_user_ezsignaccess** | [**FieldEUserEzsignaccess**](FieldEUserEzsignaccess.md) |  |  |
| **e_user_ezsignprepaid** | [**FieldEUserEzsignprepaid**](FieldEUserEzsignprepaid.md) |  | [optional] |
| **b_user_ezsigntrial** | **Boolean** | Whether the User&#39;s eZsign subscription is a trial | [optional] |
| **b_user_ezsigntemplaterolegrouping** | **Boolean** | Whether we group or not the Ezsigntemplate roles | [optional] |
| **dt_user_ezsignprepaidexpiration** | **String** | The eZsign prepaid expiration date | [optional] |
| **dt_user_npsrequest** | **String** | The date at which the NPS questionnaire will be show | [optional] |
| **a_pki_permission_id** | **Array&lt;Integer&gt;** | An array of permissions granted to the user or api key |  |
| **obj_user_real** | [**ActivesessionResponseCompoundUser**](ActivesessionResponseCompoundUser.md) |  |  |
| **obj_user_cloned** | [**ActivesessionResponseCompoundUser**](ActivesessionResponseCompoundUser.md) |  | [optional] |
| **obj_apikey** | [**ActivesessionResponseCompoundApikey**](ActivesessionResponseCompoundApikey.md) |  | [optional] |
| **a_e_module_internalname** | **Array&lt;String&gt;** | An Array of Registered modules.  These are the modules that are Licensed to be used by the User or the API Key. |  |
| **b_activesession_maillinglistrequest** | **Boolean** | If you need to ask which mailing lists this user wants to subscribe to | [optional] |

## Example

```ruby
require 'Ezmaxapi'

instance = EzmaxApi::ActivesessionGetCurrentV1ResponseMPayload.new(
  e_activesession_usertype: null,
  e_activesession_origin: null,
  e_activesession_weekdaystart: null,
  fki_language_id: 2,
  fki_company_id: 1,
  s_company_name_x: Acme inc.,
  fki_department_id: 21,
  s_department_name_x: Head Office,
  b_activesession_debug: false,
  b_activesession_issuperadmin: false,
  b_activesession_attachment: false,
  b_activesession_canafe: false,
  b_activesession_financial: false,
  b_activesession_realestatecompleted: false,
  e_activesession_ezsign: null,
  e_activesession_ezsignaccess: null,
  e_activesession_ezsignprepaid: null,
  e_activesession_realestateinprogress: null,
  pks_customer_code: demo,
  fki_systemconfigurationtype_id: 28,
  fki_signature_id: 12,
  fki_ezsignuser_id: 94,
  b_systemconfiguration_ezsignpaidbyoffice: true,
  e_systemconfiguration_ezsignofficeplan: null,
  e_user_ezsignaccess: null,
  e_user_ezsignprepaid: null,
  b_user_ezsigntrial: false,
  b_user_ezsigntemplaterolegrouping: true,
  dt_user_ezsignprepaidexpiration: 2020-12-31,
  dt_user_npsrequest: 2020-12-31,
  a_pki_permission_id: null,
  obj_user_real: null,
  obj_user_cloned: null,
  obj_apikey: null,
  a_e_module_internalname: null,
  b_activesession_maillinglistrequest: true
)
```

