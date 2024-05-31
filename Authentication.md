Authentication is primarily done via an AccessToken that is refreshed everytime it is used. 
The AccessToken is sent over in any Request in a HTTP Header named `Token`, eg: `Token: ACCESSTOKEN`
The Accesstoken is a 30 Character long Alphanumeric String. It has a default timeout lifetime of 24 Hours.
The lifetime is currently not modifiable. The remaining lifetime is reset every time you use the Token to access any Resource.
An Accesstoken is only valid for the device/application that made the Login request that created that Token.
An Accesstoken is obtained via [Logging in](#Login)
Currently, all Endpoints are restricted, excluding `/login` and `/error`. `/register` is also restricted, a logged in user has to create the account for you.

> [!WARNING]
> You can disable Authentication on all Endpoints by Setting the ENV `disableAllAuth` to `true`.
> This will however remove all checks and make every endpoint (this includes POST, PUT, PATCH, DELETE) public for everone without any authentication.
> Only use this for testing purposes, or on fresh installs!

# HTTP Autentication
## Login
Login with the Credentials of an already existing account to obtain an accessToken. The same accessToken will be valid until it is expired (not used for a continuous 24 Hours).
An Accesstoken is only valid for the device/application that made the Login request that created that Token. The accesstoken is the only content in the responses body.

The Passwords are stored double hashed in the Database, hashed once on the Client/Frontend and once on the Server, preferably with different algorithms.

```mermaid
sequenceDiagram
	CookieStore->Client: getAccessToken -> None
	Client->>Server: login{username, hashedPWm}
	Server->>DB: checkUserAndPW{username, DoubleHashedPW}
	Server->>DB: saveAccessToken{accessToken}
	Server->>Client: {accessToken}
	Client->>CookieStore: save{accessToken}
```
### Request
URL: `POST: /login`
### Header
No special fields
### Body
```json
{
	"username": "USERNAME",
	"hashed": "PASSWORD_HASHED_IN_FRONTEND",
}
```
### Response
200 OK: "ACCESSTOKEN" - on login
401 Unauthorised: "Invalid username or password" - if the name or password was wrong
500 Internal Server Error: "Login failed because of unexpected data format" - when the hash functions that were used to save the passwords are not the same as the supported hash functions
500 Internal Server Error: ? : On any other Server Error
## Requesting Data
Use the accessToken that was given to you in the login response to access any restricted endpoints.
To authenticate add the Header `Token: YOUR_ACCESSTOKEN` to your HTTP Request Headers
```mermaid
sequenceDiagram
	CookieStore->>Client: getAccessToken
	Client->>Server: requestDate{accessToken}
	Server->>DB: checkToken{accessToken}
	Server->>DB: getData
	Server->>Client: {data}
```
## Logout
Closes your current session and revokes the accessToken used to authenticate this call, even if the lifetime has not yet run out.
```mermaid
sequenceDiagram
	participant CookieStore
	participant Client
	participant Server
	participant DB


	Client->>CookieStore: deleteAccessToken
	Client->>Server: logout{accessToken}
	Server->>DB: deleteAccessToken{accessToken}
	Server->>Client: success
```
### Request
URL: `POST: /logout`
### Header
`Token: ACCESSTOKEN`
### Body
No Body

### Response 
200 OK: "" - on successful deletion
## Force Logout (Account Logout)
Close all sessions of the User associated with this accessToken, all running sessions will need to log back in
```mermaid
sequenceDiagram
	participant CookieStore
	participant Client
	participant Server
	participant DB


	Client->>CookieStore: deleteAccessToken
	Client->>Server: logout{accessToken}
	Server->>DB: deleteALLAccessTokenForUserConnedtedToToken{accessToken}
	Server->>Client: success
```
### Request
URL: `POST: /forcelogout`
### Header
`Token: ACCESSTOKEN`
### Body
No Body
### Response 
200 OK: "" - on successful deletion
500 Internal Server Error: "Authenticated, but User could not be found!" - when the user for this accessToken could not be found, in this case, the accessToken that you used to make this request will still be valid!
## Register (Creating Users)

# Tables
The Authentication Data is spread over 3 Tables: 
- `sys-botuser` general information about the user, not directly security critical
- `sys-botlogin` for data that is only used for login and is very critical, like password hashes, 1:1 connected to BotUsers
- `sys-botuser-sessions` for managing accessTokens and session information, n:1 connected to BotUsers