To set or rotate the tokens and secrets your application uses to authenticate with the Urgent REST API you need to log in to the Urgent platform using the credentials supplied to you.

Then, click the "user" icon in the top right-hand corner, as highlighted in this image:
![Auth 1](https://github.com/TechnicheGroup/urgent-rest/blob/main/wiki-content/authorization/auth-1.png)

From there, click the "API" tab, as highlighted in this image:
![Auth 2](https://github.com/TechnicheGroup/urgent-rest/blob/main/wiki-content/authorization/auth-2.png)

Finally, click the rotate icons next to the API Token and Secret. Note that the secret should be copied down as soon as it has been rotated as it cannot be displayed again.
![Auth 3](https://github.com/TechnicheGroup/urgent-rest/blob/main/wiki-content/authorization/auth-3.png)

Rotating either of the values will have the _immediate_ effect of locking out the account from being used with the old Token and Secret, so make sure that you really want to do this and that your own endpoints are ready to accept the new Token and Secret.


