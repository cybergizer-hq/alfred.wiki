Alfred allows you to create applications and give users access to them. 
Options for creating an app:
* _REQUIRED_ `name`
* _REQUIRED_ `redirect_uri` (url to redirect after successful authentication)
* _OPTIONAL_ `scopes` (scope of the access)

After creation, alfred adds two more values to your application. You have to configure these settings in your client application or use them for requests:
* `uid`
* `secret`