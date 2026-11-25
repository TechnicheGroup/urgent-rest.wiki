The Urgent platform also communicates outbound to send details of four operations that occur within it, these are:
* [Task Created](https://github.com/TechnicheGroup/urgent-rest/wiki/Outbound-API#task-created)
* [Task Status Changed](https://github.com/TechnicheGroup/urgent-rest/wiki/Outbound-API#task-status-changed)
* [task Note Added](https://github.com/TechnicheGroup/urgent-rest/wiki/Outbound-API#task-note-added)
* [Task Chased](https://github.com/TechnicheGroup/urgent-rest/wiki/Outbound-API#task-chased)
* [Task Changed](https://github.com/TechnicheGroup/urgent-rest/wiki/Outbound-API#task-changed)
* [Task Document Added](https://github.com/TechnicheGroup/urgent-rest/wiki/Outbound-API/#task-document-added)
* [Parent Task Created](https://github.com/TechnicheGroup/urgent-rest/wiki/Outbound-API/#parent-task-created)
* [Child Linked](https://github.com/TechnicheGroup/urgent-rest/wiki/Outbound-API/#child-linked)
* [Child Unlined](https://github.com/TechnicheGroup/urgent-rest/wiki/Outbound-API/#child-unlinked)

![List of Outbound API fields](https://github.com/TechnicheGroup/urgent-rest/blob/main/wiki-content/authorization/APIEndpoints.png)

# Endpoint Configuration
The endpoint for each method is configured in the user's profile in the API tab.
![API tab on User Profile](https://github.com/TechnicheGroup/urgent-rest/blob/main/wiki-content/authorization/APITab.png)

# Authentication

As of version 45.3.0, there are two types of authentication method for outbound processes. By default the Digest method is still the primary process, which is the existing process prior to this version. In this version, Auth Token authentication has been added which allows the user to configure their own authentication endpoint. Maintenance will create an outbound request to retrieve an authentication bearer token which will be added to the header of all subsequent outbound requests.

## Digest

The outbound process uses the same HMAC digest format as the inbound process ([guide](https://github.com/TechnicheGroup/urgent-rest/wiki/Inbound-API#authentication--authorization)) where tokens and secrets will be used when sending API requests to the end users. If you are not using the HMAC system to secure your endpoint the system currently requires something added to the token and secret fields.
![API Token and Secret for Outbound API requests](https://github.com/TechnicheGroup/urgent-rest/blob/main/wiki-content/authorization/APITokeSecretpng.png)

## Auth Token - _v45.3.0_

This process uses a client provided authentication endpoint, client ID and client secret to establish authentication.
<img width="545" height="149" alt="image" src="https://github.com/user-attachments/assets/dcc72b81-0ed0-4120-880b-2a76f1053b7a" />


# SSL Certificates
All endpoints must be SSL secured. They must be a valid, trusted certificate. The following items will be checked:
* The certificate chains to a trusted root
* The certificate is not expired (and other such things)
* The request hostname matches

# Recipients

The following logic is used to determine which users receive API notifications. All require that the relevant API Endpoint configuration method in the user profile is not blank
| User Type  	| Recipients                                                                                                                                                                               	|
|------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| Supplier   	| Any  users of the supplier or its parent that are assigned to the task and  have access to the site, either explicitly or through geographic areas and site channels,  and the user that created the task. 	|
| Site       	| Any site users that have access to that site or any of its parents, either explicitly or through geographic areas and site channels.                                                                       	|
| Management 	| Any users that have access to the site or any of its parents, either explicitly or through geographic areas and site channels.                                                                             	|

# Acknowledgement
The receiving service should reply with an HTTP 200 status code with a blank (not null) body. Any other responses will be treated as an error.

# Error Handling

Should a response be returned that does not meet the above criteria the request will be made repeatedly at regular intervals until a threshold is reached. after which the message is deemed a terminal failure and will be not retried. Instead, if the relevant user has the Email Failures flag set in their user profile and they have an email address set, the JSON will be emailed to the user along with the message returned by their server. It will not be possible to re-queue the notifications, the user must use the JSON provided to manually update the receiving system.

# Methods
## Task Created
Purpose: Notify a user when a new task is created and dispatched to a supplier.
Note, notifications for tasks in a NEW status are not sent via the API.

Method: POST
Request
The JSON response from the [Read Task](https://github.com/TechnicheGroup/urgent-rest/wiki/Inbound-API---Tasks#read-task) API will be sent.



## Task Status Changed
Purpose: Notify a user when a task's status has been changed.

Please note: If you have both a Task Create and a Task Status Changed endpoint set then you will receive the details through both endpoints for a new task or one that the Urgent system has determined it has not sent to your system before. This can cause multiple versions of the data (one containing the full data set of the Task for the Create and one smaller update for the Status Update) being sent to your system. 

Method: PUT

### Request
| Property                    	| Type     	| Max Length           	| Mandatory 	| Note                                                                                         	|
|-----------------------------	|----------	|----------------------	|-----------	|----------------------------------------------------------------------------------------------	|
| TaskIdentifier              	| GUID     	|                      	| Y         	|                                                                                              	|
| TaskReference               	| int      	|                      	| Y         	|                                                                                              	|
| Tenant                      	| string   	| 100                  	| Y         	|                                                                                              	|
| StatusChangeIdentifier      	| GUID     	|                      	| Y         	|                                                                                              	|
| Status                      	| string   	| 100                  	| Y         	| Name of status in user’s language                                                            	|
| StatusChangeDateTimeUtc     	| DateTime 	|                      	| Y         	|                                                                                              	|
| Note                        	| string   	| 2000                 	| N         	| Mandatory by status                                                                          	|
| TaskCompliance[]            	| array    	|                      	| N         	|                                                                                              	|
| TaskCompliance[]/Name       	| string   	| 250                  	| Y         	| Task Compliance question name                                                                	|
| TaskCompliance[]/Answer     	| string   	| depends on data type 	| Y         	| String representation of the appropriate data type. List options are text in user’s language 	|
| AssetDowntime/Reason        	| string   	| 255                  	| N         	| Asset Downtime Reason in text                                                                	|
| AssetDowntime/IsAssetBackUp 	| boolean? 	|                      	| N         	| Only if the task’s Asset Available To Make Sales is false.                                   	|

### Example
```js
{
  "TaskIdentifier": "f5e99171-db8a-42f5-9822-1385f055f42c",
  "TaskReference": 80027,
  "Tenant" : "Test Tenant",
  "StatusChangeIdentifier": "fd899952-a146-4739-bc1c-f422d5201ec6",
  "StatusChangeDateTimeUtc": "2020-05-29T10:47:34.915632Z",
  "Status": "Attended",
  "Note": "Technician John Doe now on site",
  "TaskCompliance": [{
    "Name": "TC_TrainedAndCompetent",
    "Answer": true
  }, {
    "Name": "TC_SafetyBadgeNumber",
    "Answer": "ABC-112"
  }],
  "AssetDowntime": null
}
```


## Task Note Added
Purpose: Notify a user when a note has been added to a task
Method: POST
### Request
| Property        	| Type     	| Max Length 	| Mandatory 	| Notes 	|
|-----------------	|----------	|------------	|-----------	|-------	|
| Tenant          	| string   	| 100        	| Y         	|       	|
| TaskReference   	| string   	| 100        	| Y         	|       	|
| NoteIdentifier  	| GUID     	|            	| Y         	|       	|
| Note            	| string   	| 2000       	| Y         	|       	|
| NoteDateTimeUtc 	| Datetime 	|            	| Y         	|       	|
	
### Example
```js 
{
  "Tenant": "Test Tenant",
  "TaskReference": 80027,
  "NoteIdentifier": "b7e0d728-c96b-4bc4-b9f6-8c2f8f833c76",
  "Note": "Technician John Doe will be on site today",
  "NoteDateTimeUtc": "2020-05-29T10:54:18.388505Z",
  "TaskIdentifier": "21a2c19e-7317-4b64-bf4e-6bbf1f51c4e8"
}
```


## Task Chased
Purpose: Notify a user when a task has been chased
Method: PUT
### Request
| Property          	| Type     	| Max Length 	| Mandatory 	| Notes 	|
|-------------------	|----------	|------------	|-----------	|-------	|
| Tenant            	| string   	| 100        	| Y         	|       	|
| TaskReference     	| int      	|            	| Y         	|       	|
| TaskIdentifier    	| GUID     	|            	| Y         	|       	|
| Note              	| string   	| 2000       	| Y         	|       	|
| ChasedDateTimeUtc 	| DateTime 	|            	| Y         	|       	|
| ChaseIdentifier   	| GUID     	|            	| Y         	|       	|

### Example
```js
{
  "Tenant": "Test Tenant",
  "TaskReference": 80027,
  "TaskIdentifier": "058e9c0a-44fb-46ca-9510-35f38ff82dfd",
  "Note": "Technician is over two hours late, please update.",
  "ChasedDateTimeUtc": "2020-05-29T10:57:58.225195Z",
  "ChaseIdentifier": "f0dcb615-ee3f-4d38-aa74-8e82f7e60618"
}
```

## Task Changed
Purpose: Notify a user when a new task is changed via the Change Task process.

Method: POST
Request
The JSON response from the [Read Task](https://github.com/TechnicheGroup/urgent-rest/wiki/Inbound-API---Tasks#read-task) API will be sent.



## Task Document Added
Purpose: Notify a user when a new task document they can view has been uploaded against the Task.

Method: POST
### Request
| Property          	| Type     	| Max Length 	| Mandatory 	| Notes 	|
|-------------------	|----------	|------------	|-----------	|-------	|
| Tenant             | string     	|            	| Y         	| The tenant the document belongs to     	|
| DocumentIdentifier    | Guid          |         	| Y         	| The unique document identifier for use in the [Download Document](https://github.com/TechnicheGroup/urgent-rest/wiki/Outbound-API/#task-document-added) endpoint 	|
| DocumentName          | string        | 250         	| Y         	| The document file name      	|
| DocumentMimeType      | string        | 150        	| Y         	| The MIME type of the document      	|
| DocumentCategories    | Array         | (max)       	| Y         	| A list of categories assigned to the document, each individual one can max out the character limit.      	|
| TaskReference         | long  	|            	| Y         	| The Task Reference that the document belongs to       	|
| TaskIdentifier        | GUID     	|            	| Y         	| The Task unique identifier that the document belongs to      	|
| DateCreatedUtc        | DateTime      |            	| Y         	| The date the document was uploaded in UTC      	|
| CreatedBy             | string     	|            	| Y         	| The user that uploaded the document      	|

### Example
```js
{
  "Tenant": "Test Tenant",
  "DocumentIdentifier": "58259A9D-4E96-4B6A-853E-26B6F145843C",
  "DocumentName": "Test Document 1.docx",
  "DocumentMimeType": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
  "DocumentCategories": ["General","Management Only","Sensitive","Reactive"],
  "TaskIdentifier": 1234567,
  "DateCreatedUtc": "2025-07-28 13:31:14.683",
  "CreatedBy": "Test User 1 (usertest01)"
}
```

## Parent Task Created
Purpose: When a group of Tasks are bundled together either through manual update or automatic bundling a Parent Task is generated. This endpoint will notify of the creation of this Task. A full Task output for the parent will be sent via the Task Created endpoint.

Method: POST
### Request
| Property          	| Type     	| Max Length 	| Mandatory 	| Notes 	|
|-------------------	|----------	|------------	|-----------	|-------	|
| ParentAggregateId     | Guid     	|            	| Y         	| The unique Task identifier for the parent |
| ParentReference       | long          |         	| Y         	| The Task Reference for the parent |
| DateCreatedUtc        | string        |          	| Y         	| The date the parent Task was created on, in UTC |
| ChildTasks            | Array         |         	| Y         	| List of currently assigned Child tasks      	|
| ChildTasks.ChildAggregateId      | Guid          |        	| Y         	| The child Task aggregate id     	|
| ChildTasks.ChildReference| long  	|            	| Y         	| The child Task Reference        	|

### Example
```js
{
  "ParentAggregateId": "D4C2D8D3-5121-46CF-85D3-7AC27002280C",
  "ParentReference": 123456,
  "DateCreatedUtc": "2025-07-28 13:31:14.683",
  "ChildTasks": [{
    "ChildAggregateId": "A7F9F4B1-F982-48F0-8855-6C356AE1DAD9",
    "ChildReference": 78901
  }, {
    "ChildAggregateId": "ED86CCE3-2ACD-41D8-B5D0-CCF63729F8F3",
    "ChildRef": "123456
  }]
}
```

## Child Linked
Purpose: When a Task is added to a Parent Task this will trigger and provide the details of what Task was added to become a Child Task.

Method: POST
### Request
| Property          	| Type     	| Max Length 	| Mandatory 	| Notes 	|
|-------------------	|----------	|------------	|-----------	|-------	|
| ParentAggregateId     | Guid     	|            	| Y         	| The unique Task identifier for the parent |
| ParentReference       | long          |         	| Y         	| The Task Reference for the parent |
| ChildAggregateId      | Guid          |        	| Y         	| The child Task aggregate id     	|
| ChildReference| long  	|            	| Y         	| The child Task Reference        	|
| DateLinkedUtc        | string |          	| Y         	| The date the child Task was linked to the parent, in UTC |

### Example
```js
{
  "ParentAggregateId": "D4C2D8D3-5121-46CF-85D3-7AC27002280C",
  "ParentReference": 123456,
  "ChildAggregateId": "A7F9F4B1-F982-48F0-8855-6C356AE1DAD9",
  "ChildReference": 78901,
  "DateLinkedUtc": "2025-07-28 13:31:14.683"
}
```

## Child Unlinked
Purpose: When a child Task is removed from a Parent Task this will trigger and provide the details of what Task was removed.

Method: POST
### Request
| Property          	| Type     	| Max Length 	| Mandatory 	| Notes 	|
|-------------------	|----------	|------------	|-----------	|-------	|
| ParentAggregateId     | Guid     	|            	| Y         	| The unique Task identifier for the parent |
| ParentReference       | long          |         	| Y         	| The Task Reference for the parent |
| ChildAggregateId      | Guid          |        	| Y         	| The child Task aggregate id     	|
| ChildReference| long  	|            	| Y         	| The child Task Reference        	|
| DateUnlinkedUtc        | string |          	| Y         	| The date the child Task was unlinked from the parent, in UTC |

### Example
```js
{
  "ParentAggregateId": "D4C2D8D3-5121-46CF-85D3-7AC27002280C",
  "ParentReference": 123456,
  "ChildAggregateId": "A7F9F4B1-F982-48F0-8855-6C356AE1DAD9",
  "ChildReference": 78901,
  "DateUnlinkedUtc": "2025-07-28 13:31:14.683"
}
```