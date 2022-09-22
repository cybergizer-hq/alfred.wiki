After authorization in Alfred, it checks your token and, if it's valid, generates a json with your data. In the future, the backend receives this data by code to create a user in the client application.

User json format example:

```json
{

  "id": "1",

  "uid": "r5kFrwQie6GspyqU3rJkbpUQGY-wtEOtmhyipmfjyEh",

  "first_name": "John",

  "last_name": "Doe",

  "email": "john.doe@cybergizer.com",

  "dob": "2000-04-23",

  "avatar": "https://alfred-cg.herokuapp.com/rails/active_storage/database/....jpg"

}
```

Note: `avatar` uses a `user.avatar.service_url`. [service_url](https://apidock.com/rails/v6.0.0/ActiveStorage/Blob/service_url) returns the URL of the blob on the service
