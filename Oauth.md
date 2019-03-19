#*Oauth*

![](https://www.sohamkamani.com/node-oauth-37076b4d79602c984e15c9a9eb60b7a9.svg)

## /*<a href="https://github.com/login/oauth/authorize?client_id=myclientid123&redirect_uri=http://localhost:8080/oauth/redirect">*

Redirects client to Github Oauth page when authenticated sends request token to 'redirect_url' for further processing

## **POST: https://github.com/login/oauth/access_token**
include the returned request token from the last request in this POST request to Github, the returned value is the access_token.