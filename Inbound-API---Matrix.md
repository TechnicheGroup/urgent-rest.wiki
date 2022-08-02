In Urgent a Matrix is used as a generic hierarchical method of categorization within the platform.

## Matrix Types
The types of matrix supported by the platform can be returned via the _/matrices/{tenant}_ method. The values of this method can be used to feed into the next method to get the content of the matrix. The matrices in use by a tenant vary depending on their specific configuration. The table below details all the types of matrix in the Urgent platform, and those in bold would be used by the majority of tenants.

| Type                    	| Notes                                                                                          	|
|-------------------------	|------------------------------------------------------------------------------------------------	|
| **Asset**                   	| Categorization of Assets                                                                       	|
| Event                   	| Logging of non-maintenance activities                                                          	|
| **Geographic Area**         	| Geographic categorization of sites                                                             	|
| Licenses and Permits    	| Categorization of a site's operating permits                                                   	|
| **Reactive**                	| Categorization of reactive maintenance issues                                                  	|
| Safety                  	| Categorizaton of safety audits                                                                 	|
| **Scheduled**               	| Categorization of scheduled works, usually critical, compliance,   statutory, recommended etc. 	|
| **Scheduled Task Category** 	| Type of scheduled task, typically Planned, Inspection etc.                                     	|
| **Site Channel**            	| Business unit categorization of sites                                                          	|
| Survey                  	| Categorization of Site Surveys                                                                 	|


# Read Matrix
This method returns the name and the active flag for each matrix, and for each item within the matrix, the text, a unique code and the active flag which is used throughout the platform, for example, when creating a reactive task.  To find the individual hierarchy levels of a matrix item, simply split (and trim) the text it at the > character.

The optional includeInActive query string parameter is used to specify whether in-active matrices or matrix items are returned has been added for v28.

```js
{
  "Code": "0B-01-01-01",
  "Text": "HVAC > Air Conditioning > Chiller > Repair Required",
  "IsActive": true
}
```

# Read Matrix Mappings
This method returns a list of reactive matrices and the asset and task resolution matrices (V29) available as options based on the partial/complete reactive matrix code

```js
{
  "ReactiveMatrixCode": "0B-01-01-01",
  "AssetMatrixCodes": [
  {
      "01-01-01-01",
      "01-01-01-02"
  }],
  "TaskResolutionCauseMatrixCodes": [
  {
      "01-01-01-01",
      "01-01-01-02"
  }],
  "TaskResolutionRemedyMatrixCodes": [
  {
      "01-01-01-01",
      "01-01-01-02"
  }]
}
```