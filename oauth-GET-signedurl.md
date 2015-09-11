# [(oauth-GET-signedurl url ckey csecret utoken usecret)](../blob/master/modules/oauth/oauth.scm)

Returns a signed url for an authenticated GET request.

| Parameter |  Description |
|:--------:|-------------|
|url|URL to authenticate|
|ckey|Consumer key string|
|csecret|Consumer secret string|
|utoken|User token string|
|usecret|User secret string|


### Example
```
> (oauth-GET-signedurl "https://test?a=1" "consumerkey" "consumersecret" "usertoken" "usersecret")              
"https://test/?a=1&oauth_consumer_key=consumerkey&oauth_nonce=8vIr6xkphbFYsg1Koa7T&oauth_signature_method=HMAC-SHA1&oauth_timestamp=1442001468&oauth_token=usertoken&oauth_version=1.0&oauth_signature=VZsgiQ55mxEjk3JzDeJXwste0uM%3D"
```

