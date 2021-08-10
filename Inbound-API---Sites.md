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

## Request Examples

### Minimum Request
```js
{
  "SiteCode": "TCNEMEA",
  "Name": "Techniche EMEA Limited",
  "Address": {
    "Line1": "Techniche EMEA Limited",
    "Town": "Milton Keynes"
  },
  "GeographicArea": "01-0A-OB",
  "SiteChannel": "01-01",
  "WorkingHours": "24/7"
}
```

### Full Request
```js
{
  "SiteCode": "TCNEMEA",
  "ParentCode": "WTNSTD",
  "Name": "Techniche EMEA Limited",
  "Path": "Witan Studios (WTNSTD) > Techniche EMEA Limited (TCNEMEA)",
  "Address": {
    "Line1": "Techniche EMEA Limited",
    "Line2": "Studio C/2, Witan Studios",
    "Line3": "324 Witan Gate West",
    "Town": "Milton Keynes",
    "County": "Buckinghamshire",
    "Country": "United Kingdom",
    "PostalCode": "MK9 1EJ"
  },
  "Location": {
    "Latitude": -0.767,
    "Longitude": 52.0386
  },
  "Email": "info@technichegroup.com",
  "Telephone": "+44 (0) 1908 038 560",
  "GeographicArea": "01-0A-OB",
  "SiteChannel": "01-01",
  "Hazards": [
    "Electrical",
    "Working At Heights",
    "Crocodiles"
  ],
  "Notes": [
    {
      "StartDate": "2021-04-01T00:00:00",
      "EndDate": "2030-04-01T00:00:00",
      "IsWarningNote": false,
      "Note": "Serviced office"
    }
  ],
  "CustomFields": [],
  "WorkingHours": "24/7"
}
```

# Update Site
Update Site uses the same properties as Create Site.