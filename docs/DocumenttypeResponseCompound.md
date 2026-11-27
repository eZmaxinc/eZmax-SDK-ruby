# EzmaxApi::DocumenttypeResponseCompound

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_documenttype_id** | **Integer** | The unique ID of the Documenttype |  |
| **obj_documenttype_name** | [**MultilingualDocumenttypeName**](MultilingualDocumenttypeName.md) |  |  |
| **e_documenttype_step** | [**ComputedEDocumenttypeStep**](ComputedEDocumenttypeStep.md) |  |  |
| **s_documenttype_defaultfilename** | **String** | The default filename for the document type |  |
| **b_documenttype_showagent** | **Boolean** | Whether the document type should be shown to the agent |  |
| **b_documenttype_isactive** | **Boolean** | Whether the documenttype is active or not |  |
| **b_documenttype_sale** | **Boolean** | Whether the document type applies to sale transactions | [optional] |
| **b_documenttype_rental** | **Boolean** | Whether the document type applies to rental transactions | [optional] |
| **b_documenttype_reference** | **Boolean** | Whether the document type is a reference document | [optional] |
| **b_documenttype_mortgagereference** | **Boolean** | Whether the document type is a mortgage reference | [optional] |
| **b_documenttype_evaluation** | **Boolean** | Whether the document type applies to evaluation transactions | [optional] |
| **b_documenttype_consultation** | **Boolean** | Whether the document type applies to consultation transactions | [optional] |
| **b_documenttype_otherservices** | **Boolean** | Whether the document type applies to other services | [optional] |
| **b_documenttype_foreclosedsale** | **Boolean** | Whether the document type applies to foreclosed sale transactions | [optional] |
| **b_documenttype_commercialfunding** | **Boolean** | Whether the document type applies to commercial funding transactions | [optional] |
| **b_documenttype_canafe** | **Boolean** | Whether the document type applies to Canafe transactions | [optional] |
| **e_documenttype_ezcom** | [**FieldEDocumenttypeEzcom**](FieldEDocumenttypeEzcom.md) |  | [optional] |
| **e_documenttype_privacydefault** | [**FieldEDocumenttypePrivacydefault**](FieldEDocumenttypePrivacydefault.md) |  | [optional] |
| **e_documenttype_statusdefault** | [**FieldEDocumenttypeStatusdefault**](FieldEDocumenttypeStatusdefault.md) |  | [optional] |
| **e_documenttype_salebyowner** | [**FieldEDocumenttypeSalebyowner**](FieldEDocumenttypeSalebyowner.md) |  | [optional] |
| **e_documenttype_saledisplaybyrole** | [**FieldEDocumenttypeSaledisplaybyrole**](FieldEDocumenttypeSaledisplaybyrole.md) |  | [optional] |
| **e_documenttype_transactiontype** | [**FieldEDocumenttypeTransactiontype**](FieldEDocumenttypeTransactiontype.md) |  | [optional] |
| **e_documenttype_repossession** | [**FieldEDocumenttypeRepossession**](FieldEDocumenttypeRepossession.md) |  | [optional] |
| **a_fki_inscriptiontype_id** | **Array&lt;Integer&gt;** |  |  |

## Example

```ruby
require 'Ezmaxapi'

instance = EzmaxApi::DocumenttypeResponseCompound.new(
  pki_documenttype_id: 172,
  obj_documenttype_name: null,
  e_documenttype_step: null,
  s_documenttype_defaultfilename: invoice.pdf,
  b_documenttype_showagent: true,
  b_documenttype_isactive: true,
  b_documenttype_sale: true,
  b_documenttype_rental: true,
  b_documenttype_reference: true,
  b_documenttype_mortgagereference: true,
  b_documenttype_evaluation: true,
  b_documenttype_consultation: true,
  b_documenttype_otherservices: true,
  b_documenttype_foreclosedsale: true,
  b_documenttype_commercialfunding: true,
  b_documenttype_canafe: true,
  e_documenttype_ezcom: null,
  e_documenttype_privacydefault: null,
  e_documenttype_statusdefault: null,
  e_documenttype_salebyowner: null,
  e_documenttype_saledisplaybyrole: null,
  e_documenttype_transactiontype: null,
  e_documenttype_repossession: null,
  a_fki_inscriptiontype_id: null
)
```

