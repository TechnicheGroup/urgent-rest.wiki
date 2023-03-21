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