# Create Site

These notes go alongside the swagger definition to help the user determine the value of fields to submit

| Property              	| Notes                                                                                                                                                                          	|
|-----------------------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| SiteCode              	| Identifier for the site. Unique across the tenant                                                                                                                              	|
| ParentCode            	| If the site is a child of another site, for example a room within a   building, then this should be the parent site's SiteCode.                                                	|
| Name                  	| The name of the site                                                                                                                                                           	|
| Address               	| Address object for the site.                                                                                                                                                   	|
| Address.Line1         	|                                                                                                                                                                                	|
| Address.Line2         	|                                                                                                                                                                                	|
| Address.Line3         	|                                                                                                                                                                                	|
| Address.Town          	|                                                                                                                                                                                	|
| Address.County        	| State or Country                                                                                                                                                               	|
| Address.Country       	|                                                                                                                                                                                	|
| Address.PostalCode    	| Postal Code or Zip Code                                                                                                                                                        	|
| Location              	|                                                                                                                                                                                	|
| Location.Latitude     	|                                                                                                                                                                                	|
| Location.Longitude    	|                                                                                                                                                                                	|
| Email                 	|                                                                                                                                                                                	|
| Telephone             	|                                                                                                                                                                                	|
| GeographicArea        	|                                                                                                                                                                                	|
| SiteChannel           	| Matrix Code of the relevant Matrix Item from the Read Matrix methods                                                                                                           	|
| Hazards[]             	| An array of safety hazards at the site. Reading the list of safety   hazards will be available in an upcoming release                                                          	|
| Notes[]               	| An array of site notes                                                                                                                                                         	|
| Notes[].StartDate     	| Optionally show the note between a set of dates an automatically hide it.   If StartDate is populated then EndDate must be populated too.                                      	|
| Notes[].EndDate       	| Optionally show the note between a set of dates an automatically hide it.   If EndDate is populated then StartDate must be populated too.                                      	|
| Notes[].IsWarningNote 	| Boolean to determine of the note is a Warning Note. Warning notes can   require users to confirm they have read and understood them prior to   performing certain task actions 	|
| Notes[].Note          	| The text of the note                                                                                                                                                           	|
| CustomFields[]        	| Custom fields for the Sites. See the Custom Field documentation for more   information.                                                                                        	|
| WorkingHours          	| The name of the Operating Hours object that defines the site's opening   hours. See the Working Hours method                                                                   	|