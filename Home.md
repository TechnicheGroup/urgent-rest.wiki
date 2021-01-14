# Urgent CMMS REST API

This is documentation for the [Urgent](https://urgent.technichegroup.com) CMMS / Asset Management Platform REST API and is aimed at users who wish to integrate with the platform.

# Endpoints
The endpoints for the staging and production systems will be supplied to you depending on your user & tenant that you are connecting to.

# Authentication & Authorization
Authentication uses HMAC. Each API user has a token and secret associated to their account, this is submitted in a header after being hashed with several other items and converted to base64 to create a _digest_. The _digest_ is recomputed on the server side and if it matches, the user is authenticated and the process moves on to the _authorization_ stage.

Our specific HMAC digest implementation will require the following elements:



| Item                   	| Purpose                                                                                                                                                                   	| Notes                                                                                                                                                                                                                                                                                                           	|
|------------------------	|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| HTTP VERB              	| In conjunction with the HTTP URI prevents the digest from being used to access another method.                                                                            	| GET, POST, PUT, DELETE depending on the method being called. UPPERCASE                                                                                                                                                                                                                                          	|
| HTTP URI               	| In conjunction with the HTTP Verb prevents the digest from being used to access another method.                                                                           	| URL path to the method without the protocol, domain and querystring. lowercase                                                                                                                                                                                                                                  	|
| UTC Date & Time        	| Prevents  the digest being used in replay attacks. It is used in place of a  cryptographic nonce as it does not require us to maintain a list of  previously used nonces. 	| ISO-8601  format (yyyy-mm-ddThh:mm:ssZ). Requires that the server times are  accurate. There will be a grace window, which will be governed by a  setting. This increases the possibility that the method can be used in a  replay attack, but only within a small defined window, which is deemed  acceptable. 	|
| The user's API secret. 	| Used as a component to identify the user.                                                                                                                                 	| Cannot be the password as the receiving party needs to know the secret in order to reconstruct the digest.                                                                                                                                                                                                      	|

The first three should be concatenated as a single string using UTF-8 with the "+" character as a seperator, and then hashed using HMAC-SHA256 with the API Secret as the key and base-64 encoded, which will create the digest.

The following HTTP headers should be submitted in addition to the standard ones.
| Header        	| Value                                                  	| Notes                                                                                                                                  	|
|---------------	|--------------------------------------------------------	|----------------------------------------------------------------------------------------------------------------------------------------	|
| X-Timestamp   	| The UTC date & time used in construction of the digest 	| To allow the receiving party to reconstruct the digest.                                                                                	|
| Authorization 	| TCN {API_TOKEN}:digest                                 	| TCN  is the service marker, {API_TOKEN} is user-specific, but is not the  username so that it can be revoked or rotated as applicable. 	|

###Example
In this example the user is sending a request to create task for the tenant "Test Tenant". The user has the token _"usertoken"_ and the secret _"usersecret"_.

| Parameter  	| Value                     	|
|------------	|---------------------------	|
| HTTP Verb  	| POST                      	|
| HTTP URL   	| /rest/tasks/test%20tenant 	|
| Timestamp  	| 2020-05-21T13:59:13Z      	|
| API Token  	| usertoken                 	|
| API Secret 	| usersecret                	|

The digest is formed of the following plain text: POST+/rest/tasks/test%20tenant+2020-05-21T13:59:13Z which is hashed with the user's secret and base-64 encoded to create the digest. For our example, that results in "XeX760LnMKb4IgAK6ix/2seEJt34cQ3VaidP8/qyFbs="

The headers are then set (note that this example will also include headers that are set automatically by the HTTP client)

`POST /rest/tasks/test%20tenant HTTP/1.1
Authorization: TCN usertoken:XeX760LnMKb4IgAK6ix/2seEJt34cQ3VaidP8/qyFbs=
Content-Type: application/json
X-Timestamp: 2020-05-21T13:59:13Z`

If authentication or authorization fails, the following HTTP status codes will be returned, depending on the error:
* 401 - Unauthorized. The user not recognised, digest badly formed etc.
* 403 - Forbidden. User was recognised but does not have access to the attempted method
* 405 - Method Not Allowed. An incorrect HTTP verb was used to access the method (POST vs PUT, etc)