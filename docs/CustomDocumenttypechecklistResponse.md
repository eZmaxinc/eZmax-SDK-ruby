# EzmaxApi::CustomDocumenttypechecklistResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pki_documenttypechecklist_id** | **Integer** | The unique ID of the Documenttypechecklist |  |
| **fki_documenttype_id** | **Integer** | The unique ID of the Documenttype | [optional] |
| **fki_adjustment_id** | **Integer** | The unique ID of the Adjustment | [optional] |
| **fki_agent_id** | **Integer** | The unique ID of the Agent. | [optional] |
| **fki_bankaccount_id** | **Integer** | The unique ID of the Bankaccount | [optional] |
| **fki_broker_id** | **Integer** | The unique ID of the Broker. | [optional] |
| **fki_buyercontract_id** | **Integer** | The unique ID of the Buyercontract | [optional] |
| **fki_commissionadvance_id** | **Integer** | The unique ID of the Commissionadvance | [optional] |
| **fki_communication_id** | **Integer** | The unique ID of the Communication. | [optional] |
| **fki_customer_id** | **Integer** | The unique ID of the Customer. | [optional] |
| **fki_customertemplate_id** | **Integer** | The unique ID of the Customertemplate | [optional] |
| **fki_deposit_id** | **Integer** | The unique ID of the Deposit | [optional] |
| **fki_deposittransitcheque_id** | **Integer** | The unique ID of the Deposittransitcheque | [optional] |
| **fki_disclosure_id** | **Integer** | The unique ID of the Disclosure | [optional] |
| **fki_electronicfundstransfer_id** | **Integer** | The unique ID of the Electronicfundstransfer | [optional] |
| **fki_employee_id** | **Integer** | The unique ID of the Employee. | [optional] |
| **fki_externalbroker_id** | **Integer** | The unique ID of the Externalbroker. | [optional] |
| **fki_ezsignfolder_id** | **Integer** | The unique ID of the Ezsignfolder | [optional] |
| **fki_folder_id** | **Integer** | The unique ID of the Folder | [optional] |
| **fki_inscription_id** | **Integer** | The unique ID of the Inscription. | [optional] |
| **fki_inscriptionnotauthenticated_id** | **Integer** | The unique ID of the Inscriptionnotauthenticated. | [optional] |
| **fki_inscriptiontemp_id** | **Integer** | The unique ID of the Inscriptiontemp | [optional] |
| **fki_invoice_id** | **Integer** | The unique ID of the Invoice. | [optional] |
| **fki_lead_id** | **Integer** | The unique ID of the Lead | [optional] |
| **fki_notary_id** | **Integer** | The unique ID of the Notary. | [optional] |
| **fki_officetaxreport_id** | **Integer** | The unique ID of the Officetaxreport | [optional] |
| **fki_otherincome_id** | **Integer** | The unique ID of the Otherincome | [optional] |
| **fki_paymentpreparation_id** | **Integer** | The unique ID of the Paymentpreparation | [optional] |
| **fki_purchase_id** | **Integer** | The unique ID of the Purchase | [optional] |
| **fki_reconciliation_id** | **Integer** | The unique ID of the Reconciliation | [optional] |
| **fki_rejectedoffertopurchase_id** | **Integer** | The unique ID of the Rejectedoffertopurchase | [optional] |
| **fki_salary_id** | **Integer** | The unique ID of the Salary | [optional] |
| **fki_supplier_id** | **Integer** | The unique ID of the Supplier. | [optional] |
| **fki_tranqcontract_id** | **Integer** | The unique ID of the Tranqcontract | [optional] |
| **e_documenttypechecklist_status** | [**FieldEDocumenttypechecklistStatus**](FieldEDocumenttypechecklistStatus.md) |  |  |
| **t_documenttypechecklist_comment** | **String** | The comment of the Documenttypechecklist | [optional] |

## Example

```ruby
require 'Ezmaxapi'

instance = EzmaxApi::CustomDocumenttypechecklistResponse.new(
  pki_documenttypechecklist_id: 191,
  fki_documenttype_id: 172,
  fki_adjustment_id: 202,
  fki_agent_id: 1,
  fki_bankaccount_id: 46,
  fki_broker_id: 26,
  fki_buyercontract_id: 38,
  fki_commissionadvance_id: 115,
  fki_communication_id: 1,
  fki_customer_id: 18,
  fki_customertemplate_id: 152,
  fki_deposit_id: 54,
  fki_deposittransitcheque_id: 251,
  fki_disclosure_id: 51,
  fki_electronicfundstransfer_id: 1262,
  fki_employee_id: 31,
  fki_externalbroker_id: 1,
  fki_ezsignfolder_id: 33,
  fki_folder_id: 81,
  fki_inscription_id: 17,
  fki_inscriptionnotauthenticated_id: 24,
  fki_inscriptiontemp_id: 2445,
  fki_invoice_id: 1,
  fki_lead_id: 117,
  fki_notary_id: 1,
  fki_officetaxreport_id: 200,
  fki_otherincome_id: 142,
  fki_paymentpreparation_id: 124,
  fki_purchase_id: 155,
  fki_reconciliation_id: 140,
  fki_rejectedoffertopurchase_id: 532,
  fki_salary_id: 73,
  fki_supplier_id: 1,
  fki_tranqcontract_id: 39,
  e_documenttypechecklist_status: null,
  t_documenttypechecklist_comment: This document is optional.
)
```

