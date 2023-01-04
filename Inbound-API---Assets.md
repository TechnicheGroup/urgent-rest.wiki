# Create Assets
The following details the properties available when creating an asset. Note that many of them are optional. Due to the Asset Tag Number being optional, the response returns a GUID which is used to identify the asset in other parts of the API, such as Scheduled Tasks Inspections and Reactive Tasks.

| Path                     	| Notes                                                                                                                                                                                                                                                                               	|
|--------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| SiteCode                 	| The site code to attached the asset to. See Sites for more info.                                                                                                                                                                                                                    	|
| MatrixCode               	| The asset matrix item code used to categorize the asset. See Matrix for   more info.                                                                                                                                                                                                	|
| Manufacturer             	| The asset manufacturer. Must already exist in the system. See   Manufacturer methods for more info                                                                                                                                                                                  	|
| Model                    	| The asset model. Must already exist in the system. See Model methods for   more info.                                                                                                                                                                                               	|
| SerialNumber             	| The asset's serial number. Optional                                                                                                                                                                                                                                                 	|
| AssetTag                 	| The asset's tag number. Optional - the system may generate one   automatically depending on the tenant's configuration                                                                                                                                                              	|
| Description              	| Free text description                                                                                                                                                                                                                                                               	|
| Quantity                 	| Quantity. Integer, optional.                                                                                                                                                                                                                                                        	|
| InstallationDate         	| The asset's installation date. The time component is ignore. Optional                                                                                                                                                                                                               	|
| PurchaseDate             	| The asset's purchase date. The time component is ignored. Optional                                                                                                                                                                                                                  	|
| PurchaseValue            	| The value of the asset upon purchase. Optional.                                                                                                                                                                                                                                     	|
| CurrentValue             	| The current value of the asset. Optional                                                                                                                                                                                                                                            	|
| YearOfManufacture        	| The year the asset was manufactured. Integer, optional                                                                                                                                                                                                                              	|
| LifeSpan                 	| The lifespan of the asset. Optional                                                                                                                                                                                                                                                 	|
| LifeSpan.Value           	| The number representing the asset's life span. Integer, optional. E.g. if   the lifespan is 20 years then this should be "20"                                                                                                                                                       	|
| LifeSpan.Unit            	| The unit representing the asset's lifespan. Should be one of Days, Months   or Years.                                                                                                                                                                                               	|
| Category                 	| The asset's category. One of the Asset Category reference list options.   See References for more info. Optional                                                                                                                                                                    	|
| Owner                    	| The asset's owner. One of the Asset Owner reference list options. See   References for more info. Optional                                                                                                                                                                          	|
| Location                 	| The asset's location. One of the Asset Location reference list   options. See References for more info. Optional                                                                                                                                                                    	|
| LocationDetail           	| Free text detail on the asset's location                                                                                                                                                                                                                                            	|
| Status                   	| The asset's status. One of the Asset Status reference list   options. See References for more info. Optional                                                                                                                                                                        	|
| MaintenanceProvider      	| The asset's maintenance provider. One of the Asset Maintenance   Provider reference list options. See References for more info. Optional                                                                                                                                            	|
| ServiceCompany           	| Ths asset's Service Company. Must already exist in the system.   Optional                                                                                                                                                                                                           	|
| SellerCompany            	| The asset's seller company. Must already exist in the system.   Optional                                                                                                                                                                                                            	|
| Warranty                 	| Information about the asset's warranty.                                                                                                                                                                                                                                             	|
| Warranty.Company         	| The provider of the repairs when under warranty. Must already   exist in the system. If the asset is under warranty and the company is   associated with a maintenance supplier then the task will be dispatched them   them instead of the normally-assigned maintenance supplier. 	|
| Warranty.CommercialOwner 	| The company that commercially owns the warranty. Must already   exist in the system. Optional                                                                                                                                                                                       	|
| Warranty.PeriodValue     	| The period of the warranty. Optional Integer. If the warranty   lasts for three years then this value should be "3"                                                                                                                                                                 	|
| Warranty.PeriodUnit      	| The unit representing the asset's warranty. One of Day, Month   or Year                                                                                                                                                                                                             	|
| Condition                	| The current operational condition of the asset. One of the Asset   Condition reference list options. See References for more info.                                                                                                                                                             	|
| ConditionComment         	| Free text description of the asset's current conidition                                                                                                                                                                                                                             	|
| Visual Condition  (V30)          | The current visual condition of the asset. One of the Asset Condition reference list options. See References for more info.                                                                                                                                                             	|
| CustomFields[]           	| Custom Fields for the asset. Listing is determined by the output of the [Custom Field](https://github.com/TechnicheGroup/urgent-rest/wiki/Inbound-API---Custom-Fields#custom-fields) methods                                                                                                                                                                                                                                                       	|
| CustomFields[].Name      	| The name of the custom field.                                                                                                                                                                                                                                                       	|
| CustomFields[].Text      	| Ignored when creating or updating an asset                                                                                                                                                                                                                                          	|
| CustomFields[].Answer    	| The value of the custom field.                                                                                                                                                                                                                                                      	|
| CustomFields[].Type      	| Ignored when creating or updating an asset                                                                                                                                                                                                                                          	|
| CustomFields[].Question  	| Ignored when creating or updating an asset                                                                                                                                                                                                                                          	|

## Requests
### Minimum Request
The following details the minimum information required to create an asset in the Urgent Platform
```js
{
  "SiteCode": "R732",
  "MatrixCode": "04-04-01-A0",
  "Manufacturer": "ACME Inc",
  "Model": "AC001/X"
}
```
# Read Assets
Details on each of the properties that can be returned when reading assets via the REST API for the site and matrix item

| Path                     	| Notes                                                                                                                                                                                                                                                                               	|
|--------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| AssetIdentifier              | GUID representing the asset       |                                                                                                                                                                                                             
| ParentAssetIdentifier       | GUID representing the parent asset |                                                                                                                                                                                                      
| SiteCode       | Identifier of the asset's site |                                                                                                                                                                                                                
| MatrixCode | The code of the asset's matrix item, unique to the tenant |                                                                                                                                                                                                       
| Manufacturer| Name of the asset's manufacturer |
| Model | Model of the asset |
| SerialNumber | Asset's serial number  |
| AssetTag | Asset's TAG number |
| Description | Asset's description |
| Quantity | Quantity of the asset |
| InstallationDate | When the asset was installed |
| PurchaseDate| When the asset was purchased |
| PurchaseValue| Purchase value of the asset |
| YearOfManufacture | Year of manufacturer of the asset |
| Lifespan | life span of the asset in terms of unit and value, e.g. 2 years  |
| Category| Category of the asset |
| Owner| Owner of the asset |
| Location| Asset's location |
| LocationDetail | Detail of the asset's location |
| Status | Status of the asset |
| MaintenanceProvider | Maintenance provider of the asset |
| ServiceCompany | Asset's service company |
| SellerCompany | Asset's seller company |
| Warranty | Warranty of the asset including the company and the period (e.g. 2 years) |
| Condition | Operational Condition of the asset |
| VisualCondition | Visual Condition of the asset (V30) |
| ConditionComments | Condition comments of the asset |
| AssetDowntimeInHours (V30) | The total number of Hours the Asset has been flagged as being down (Unavailable to make sales) for its current lifespan. Combined with AssetDowntimeInMinutes to give an overall hh:mm total |
| AssetDowntimeInMinutes (V30) | The total number of Minutes the Asset has been flagged as being down (Unavailable to make sales) for its current lifespan. Combined with AssetDowntimeInHours to give an overall hh:mm total |
| CustomFields[].Name | Name of the custom field |
| CustomFields[].Text| Text of the custom field |
| CustomFields[].Answer | Answer of the custom field |
| CustomFields[].Type | Type of the custom field |
| CustomFields[].Parent | Parent of the custom field |
| Document[].AggregateId | GUID representing the document |
| Document[].FileName | Filename of the document |
| Document[].MimeType | Mime type of the document |
| Document[].FolderPath | Folder path of the document |
| Document[].FileSize | File size of the document |
| Document[].DocumentCategories | Document categories of the document |