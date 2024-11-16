The OauthManager is an easy way to get the user to authorize an oauth request without needing to setup an endpoint and panel page yourself.
It abstracts the user clicking the authorization link, authorizing your app, being redirected, and extracting the token.

What is left is a method that you give all required information to start an oauth flow, and it returns you the access token from the redirect.
You then can use that token to get the real access and refresh token.

# Requesting A new OauthGrantFlow
Call `OauthEndpoint.newOAuthGrantFlow(...)` with the name of the account, the name of the service connecting to, the oauth url via an OAuth2IdentityProvider, and a list of scopes

The account and service name are needed to display this information to the user, so that they know that account they are connecting to which service.

# Redirect Urls

All redirect urls are always `BOT_HOST_URL/auth/[SERVICE_NAME]`
so, a possible redirect url could look like `https://localhost:4771/auth/twitch`.

The service name can be chosen freely, but it needs to be consistent between the redirect url given to the auth endpoint, and the one specified at the auth server of the external service.

To get this url, use `OauthEndpoint.getRedirectUrl(...)`.

# Panel
Open Oauth requests are shown in a grid of cards like the health information. 
These cards can then be clicked and the user is redirected to the authorization page specified via the authorization url.

The Oauth redirect url, where all oauth flows get redirected to, requires no authentication. 
But Oauth flows that were not requested previously will be ignored. 

The panel url can be got via calling `OauthEndpoint.getOauthSetupUrl()`.

# Internal mechanisms

If an request is created, it is added to an internal list of open requests. 

This list is then used to serve requests for displaying in the panel. 

While the user completes the authorization the method call that started the request is busy waiting until the request completes. 
This is done because we cannot query (pull) the token ourself. We can only wait until the redirect comes in (push). 
These two control flows (in different directions) need to be merged together somehow.

This is accomplished via blocking until the request state is updated. 
Then the method continues, and returns the token. 

The blocking behaviour is supposed to provide an easier api, because the caller likely cannot proceed with the startup without the credentials. 
So, for most callers the alternative would be to implement the blocking and polling themselves.