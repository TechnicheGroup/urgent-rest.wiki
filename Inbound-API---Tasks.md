# Create Task
These notes go alongside the swagger definition to help the user determine the value of fields to submit
| Property           	| Notes                                                                                                                                                                                                     	|
|--------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| ExternalIdentifier 	| Your reference for the task your   are creating. Must be unique to your user/entity                                                                                                                       	|
| InitiatorName      	| Name of the person or system   creating the task                                                                                                                                                          	|
| SiteCode           	| SiteCode where the task is   located                                                                                                                                                                      	|
| Description        	| Describe the issue of the task.   Include error codes, etc                                                                                                                                                	|
| DefectSource       	| The cause of the issue. Varies   per tenant, but typically Damage - Known Source, Damage - Unknown Source,   Unknown                                                                                      	|
| MatrixItemCode     	| Category of task                                                                                                                                                                                          	|
| Chargeability      	| Determines if the task is   chargeable or not. Most users will not have permission to use this field, so   should submit it as null to allow the platform rules engine to make the   determination.       	|
| Workflow           	| Determines which workflow the   task should use. Most users will not have permission to use this field, so   should submit it as null to allow the platform rules engine to make the   determination.     	|
| ServiceLevel       	| Determines service level   associated with the task. Most users will not have permission to use this   field, so should submit it as null to allow the platform rules engine to make   the determination. 	|
| Supplier           	| Determines the supplier   associated with the task. Most users will not have permission to use this   field, so should submit it as null to allow the platform rules engine to make   the determination.  	|
| Assets             	| List of GUIDs of assets to   associate with the task.                                                                                                                                                     	|
| IsAssetAvailable   	| Boolean to inform whether the   asset is still operational despite the fault. Can be null.                                                                                                                	|
| CustomFields       	| List of custom fields required   by the tenant for this task. Can be determined by the CustomFIeld API methods                                                                                            	|
| Relate             	| Can link the task being created   to an existing one. Type is either "child" or "related",   reference is the other task's reference number                                                               	|


## Request Examples
### Minimum Request

The following request shows the minimum data required to create a task via the REST api. The _InitiatorName_, _SiteCode_, _Description_ and _MatrixItemCode_ properties are all that is required. The assignments rules engine in Urgent will then make the determination for the remainder of the properties. Please note that individual tenants may have differing requirements for the _CustomFields_ property.
Requests with this level of information could be made by a Site or Supplier user.

```js
{
  "InitiatorName": "John Doe",
  "SiteCode": "R732",
  "Description": "Air conditioning unit is dripping water",
  "MatrixItemCode": "01-05-AC-01"
}
```

### Full Request
The following request shows all properties that can be used to create a task via the REST api.
Requests with this level of information would usually be made by a Management user.

```js
{
  "ExternalIdentifier": "T-10002",
  "InitiatorName": "John Doe",
  "SiteCode": "R732",
  "Description": "Air conditioning unit is dripping water",
  "DefectSource": "Asset Breakdown",
  "MatrixItemCode": "01-05-AC-01",
  "Chargeability": "Chargeable",
  "Workflow": "Reactive",
  "ServiceLevel": "P4",
  "Supplier": "AirCon Fixers Inc",
  "Assets": [
    "30aee389-860d-47ce-89dc-3d8b96766480"
  ],
  "IsAssetAvailable": true,
  "CustomFields": [
    {
      "Name": "RT_IsInsurance",
      "Answer": "FALSE"
    }
  ],
  "Relate": {
    "Type": "child",
    "Reference": "80042"
  }
}
```

# Change Task Status

| Property                	| Notes                                                                                                                                                                                                	|
|-------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| StatusName              	| The name of the status to transition to. It must be a valid destination   status from the current status.                                                                                            	|
| StatusChangeDateTimeUtc 	| UTC date and time that the status change was made, in ISO-8601 format.   Note that for most users and status changes this property ignore unless the   status' IsManualDateEnabled property is true. 	|
| Note                    	| A comment to go along with the status change. This may be mandatory,   depending on the tenant's configuration.                                                                                      	|
| TaskCompliance          	| Task Compliance Custom Fields to go along with the status change.                                                                                                                                    	|
| AssetDowntime           	| // TODO                                                                                                                                                                                              	|
## Request Examples
### Minimum Request
The following request is the minimum required to change a task's status.
Note that individual tenants may have varying requirements for the _TaskCompliance_ and _AssetDowntime_ properties.
```js
{
  "StatusName": "Contractor Complete"
}
```

### Full Request

The following request shows all properties that can be used to change the status of a task via the REST api.

```js
{
  "StatusName": "Contractor Complete",
  "StatusChangeDateTimeUtc": "2021-05-25T13:53:30.1247961Z",
  "Note": "Broken pipe to water egress",
  "TaskCompliance": [
    {
      "Name": "TC_Clean",
      "Answer": true
    },
    {
      "Name": "TC_SignOut",
      "Answer": true
    }
  ],
  "AssetDowntime": {
    "Reason": "Asset breakdown",
    "ReasonNote": "Broken pipe to water egress",
    "WorkingOnArrival": false,
    "IsAssetBackUp": true
  }
}
```