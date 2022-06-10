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