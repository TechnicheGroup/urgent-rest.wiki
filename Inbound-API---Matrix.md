In Urgent a Matrix is used as a generic hierarchical method of categorization within the platform.

## Matrix Types
The types of matrix supported by the platform can be returned via the _/matrices/{tenant}_ method. The values of this method can be used to feed into the next method to get the content of the matrix. (Maintain the case and URL encode e.g. _Site%20Channel_) The matrices in use by a tenant vary depending on their specific configuration. The table below details all the types of matrix in the Urgent platform, and those in bold would be used by the majority of tenants.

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
This method returns the text and a unique code for each matrix item which is used throughout the platform, for example when creating a reactive task.
To find the individual hierarchy levels of a matrix item, simply split (and trim) the text it at the > character.

```js
{
"Code": "01-09-01-01",
"Text": "General Reactive > Chiller > Electrical Supply > No Power"
}
```

