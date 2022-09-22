You can create an authorization request to Alfred (`https://alfred-cg.herokuapp.com/oauth/authorize`). To do this, define the following parameters:
* _REQUIRED_ `response_type` (value must be set to _`code`_)
* _REQUIRED_ `client_id` (uid of your Alfred application)
* _OPTIONAL_ `redirect_uri` (uri to redirect after auth, must match your Alfred application `redirect_uri`)
* _OPTIONAL_ `scope` (the scope of the access request, must match your Alfred application `scopes`)
* _RECOMMENDED_ `state` (an opaque value used by the client to maintain state between the request and callback)

As a result, your request should look like this `https://alfred-cg.herokuapp.com/oauth/authorize?client_id=qwertyuiop&redirect_uri=https%3A%2F%2Flocalhost%3A3000&response_type=code&scope=user&state=123456`

! _Please note, when passing uri:_
* _use `https`_
* _replace all `/` to `%2F`_
* _replace all `:` to `%3A`_


