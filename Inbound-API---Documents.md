# Documents
Currently documents can be uploaded for Tasks, Quotations and Sites. Other types will follow in a future update.

Documents are uploaded in a two-stage process.
1. First the document's metadata is uploaded (file name, size, mime type, etc)
1. This returns an unique identifier for that document.
1. This identifier is used to upload the raw bytes of the document

# Upload Document Metadata
Details the properties used when adding document metadata to the platform.
The URL _type_ parameter must be one of _task_ or _quote_ and the _identifier_ parameter is the task reference.

| Property           	| Notes                                                                                                                                                                                                      	|
|--------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| Filename           	| The original name of the file.                                                                                                                                                                             	|
| MimeType           	| The file's Mime Type                                                                                                                                                                                       	|
| FolderPath         	| Optional, if the destination has folders then the path can be specified   here, with each level separated by >. If not specified the file will be   uploaded into the root. Not applicable for Quotations. 	|
| ByteSize           	| The size of the document in bytes. The maximum size is determined on a tenant-by-tenant basis, although all tenants support at least 10MB documents.                                                                                                                                                                          	|
| DocumentCategories 	| The list of categories that should be applied to the document. See   Reference methods for more information. Not application for Quotations.                                                               	|
| Description 	| Optional, the file's description                                                               	|
| ValidFrom | Optional, when the file is valid from


## Request Examples
### Quotations
Added through the _/task/{tenant}/{identifier}/quotes_ method.
```js
{
  "AmountNet": 1000,
  "Notes": "Quote to install new unit",
  "FileMetadata": {
    "Filename": "AirCon_Quote_QA33.pdf",
    "ByteSize": 512000,
    "MimeType": "application/pdf"
  },
  "Description": "Test for Quotes",
  "ValidFrom": "2022-03-01"
}
```

### Tasks
Added through the _/documents/{tenant}/task/{identifier}_ method.
```js
{
  "Filename": "IMG_3394.png",
  "MimeType": "image/png",
  "ByteSize": 351534,
  "DocumentCategories": [
    "General"
  ],
  "Description": "Test for Tasks",
  "ValidFrom": "2022-03-02"
}
```

### Sites
Added through the _/documents/{tenant}/site/{identifier}_ method.
```js
{
  "Filename": "screenshot1.png",
  "MimeType": "image/png",
  "ByteSize": 132880,
  "DocumentCategories": [
    "General"
  ],
  "Description": "Photograph of signage",
  "ValidFrom": "2022-03-03",
  "FolderPath": "Photoghraphs > Signage"
}

```
A list of categories can be read using the [Reference List method passing in _document_ as the _type_ parameter](https://github.com/TechnicheGroup/urgent-rest/wiki/Inbound-API---Reference-Lists#document)