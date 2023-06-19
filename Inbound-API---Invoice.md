# Create Invoice
These notes go alongside the swagger definition to help the user determine the value of fields to submit

| Path                     | Notes                                                                                       |
|--------------------------|---------------------------------------------------------------------------------------------|
| PurchaseOrderNumber      | May be nmandatory depending on tenant configuration                                         |
| SupplierReference        | A supplier's reference for the invoice. Must be unique for that   contractor on that tenant |
| SupplierName             | The name of the supplier. Must match the record in Urgent.                                  |
| Lines[]                  | An array of lines in the invoice                                                            |
| Lines[].Description      |                                                                                             |
| Lines[].Name             |                                                                                             |
| Lines[].LineType         | One of "labour", "labor", "materials",   "travel", "other"                                  |
| Lines[].Quantity         | Decimal                                                                                     |
| Lines[].UnitCost         | Net value of a single unit                                                                  |
| Lines[].UnitType         | One of "each", "hour"                                                                      |
| Lines[].TotalAmountNet   | Net value of the line                                                                       |
| Lines[].TotalAmountGross | Gross value of the line                                                                     |
| Lines[].TotalAmountTax   | Tax value of the line                                                                       |
| Lines[].TaskReference    | Urgent task invoice, must be eligible to invoice for the current api user                   |
| Documents[]              | An array of documents being uploaded. May be mandatory depending on   tenant configuration  |
| Documents[].Filename     |                                                                                             |
| Documents[].MimeType     |                                                                                             |
| Documents[].ByteSize     |                                                                                             |

## Request Example
```js
{
    "PurchaseOrderNumber": "PO-2022-06-09-D",
    "SupplierReference": "Ref-2022-06-09-D",
    "SupplierName": "AMCE Inc",
    "Lines": [
        {
        "Description": "Materials for task",
        "Name": "3 widgets",
        "LineType": "materials",
        "Quantity": 3,
        "UnitCost": 10.00,
        "UnitType": "each",
        "TotalAmountNet": 30.00,
        "TotalAmountGross": 36.00,
        "TotalAmountTax": 6.00,
        "TaskReference": 10123
        }
    ],
    "Documents":
    [
        {
            "Filename": "Inv_10123.pdf",
            "ByteSize": "100000",
            "MimeType": "application/pdf"
        }
    ]
}
```

## Response Examples
### Success Example
Indicates that the request was successful and the invoice was created. The document identifiers are then used to upload the raw bytes or the document (see Swagger documentation)
```js
{
  "Messages": [],
  "InvoiceReference": 15974,
  "DocumentIdentifiers": [
    "167e2c46-2670-44fb-a96d-a6ea0ee4a93e",
    "fc222e84-426e-4f00-abf6-369f4352eee9"
  ] 
}
```

### Failure example
Indicates that the invoice was not created
```js
{
  "Messages": [{
    "Key": "BrokenRule_Invoice_Task_NotEligibleForInvoicing",
    "Value": "The selected task is not eligible for invoicing"
  }],
  "InvoiceReference": null,
  "DocumentIdentifiers": [] 
}
```

# Search Invoices
The following are search criteria that can be used to search for invoices in the Urgent platform. Search results are only returned for sites and suppliers that your user has access to.
| Path                  | Notes                                                                                          |
|-----------------------|------------------------------------------------------------------------------------------------|
| TaskReferences[]      | An Array of Urgent Task References                                                             |
| InvoiceReferences[]   | An Array of Urgent Invoice Handling References                                                 |
| Statuses[]            | An array of statuses that the invoice is in. See Workflow endpoints                            |
| Suppliers[]           | An array of Supplier Names                                                                     |
| Sites[]               | An array of Site Codes. See Site endpoints                                                     |
| Dates                 | Searching by dates                                                                             |
| Dates.CreatedFromUtc  | Search by the date the invoice was created in Urgent. Time is adjusted to   00:00:00 UTC       |
| Dates.CreatedToUtc    | Search by the date the invoice was created in Urgent. Time is adjusted to   23:59:59 UTC       |
| Dates.ModifiedFromUtc | Search by the date the invoice was last modified in Urgent. Time is   adjusted to 00:00:00 UTC |
| Dates.ModifiedToUtc   | Search by the date the invoice was last modified in Urgent. Time is   adjusted to 23:59:59 UTC |
| StartIndex            | Zero-based search index                                                                        |
| EndIndex              | A max of 100 results can be returned.                                                          |


# Change External Invoice Reference

_/financial/{tenant}/{urgentId}/ExternalInvoiceReference_

This method allows you to update the External Reference of a given Invoice.

| **Property** |                        **Notes**                        |
|:------------:|:-------------------------------------------------------:|
| externalId   | The number for the external reference to be updated to. |

## Request Example
```js
{
  "externalId": 123456
}
```

# Change Invoice Status

_/financial/{tenant}/{urgentId}/status_

This method allows you to update the status of a given Invoice which is currently in a closed status.

| **Property** |                                                            **Notes**                                                            |
|:------------:|:-------------------------------------------------------------------------------------------------------------------------------:|
| status       | The name of the status to transition to. It must be a valid destination status from the current status and be of a closed type. |

## Request Example
```js
{
  "status": "Invoice Paid"
}
```