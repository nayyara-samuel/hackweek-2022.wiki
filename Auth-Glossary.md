## Authorization Server
The Authorization Server (AS) is in charge of creating and approving the authorization and the authentication of users and clients. Authorization Servers are usually used in OAuth workflows.

### Authentication 
Authentication is the process of verifying that a user or client is actually who they say they are. Authentication requires presenting a secret such as a password which only the user/client has possession of. 

The authorization server authenticates users/clients and generates a signed token such as a JWT with the identity of the user/client. This allows a dependent service to trust the token - dependent services never participate in authentication itself. 

### Authorization 
Authorization is the process of verifying what users and clients have access to. Authorization information is stored in the authorization server in the form of permissions and included in a JWT, but it has no meaning to the authorizations server.

Authorization instead happens in dependent services as most authorization decisions fall under business logic decisions. For example, an API that manages tags might look for a permission: `tag-read` or `tag-write` to decided if a user should be allowed to perform certain CRUD operations against it. 

**Authorization Server Responsibility**
```
User Identity + N-factor Proof of Identity ->  Authorization Server -> JWT (Identity + Permissions)
```

**Business Service  Responsibility**
```
JWT (Identity + Permissions) -> Verify JWT -> Permissions Enforcement
```

## JWT 
JSON Web Token (JWT) is a short-lived token that contains user identity and authorization information. JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. 

JWTs are vended by the authorization server and signed using the server's JWKS (JSON Web Key Set).

### Why?

* **Stateless**: JWTs can be used as self-contained stateless token i.e a JWT contains information that can be used by a dependent service without any additional lookups needed. Compare this to an opaque token which does not encode information. 

* **Secure**: JWTs can be trusted by verifying the signature - any JWTs that are not signed correctly should never be trusted.

## RBAC
Role-Based Access Control (RBAC) is an approach to restricting system access to authorized users by assign them roles. The counterpart to this is assigning users individual permissions. 

### Why?

Individual permission assignment on users can become unwieldy as the number of possible permutations of permissions can be arbitrary. 

```
Permissions -> User
```

RBAC makes it easier to manage user permissions by creating templates for permissions i.e. roles that transitively given users permissions. 

``` 
Permissions -> Roles -> User
```

### RBAC & JWT

It is possible to store roles in JWT token but that defeats the statelessness of the JWT. Instead JWTs should store user permissions even if the authorization server uses RBAC. 

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```json
{
  "iss": "https://auth.greynoise.io/",
  "sub": "google-oauth2|101521626408772320537",
  "aud": [
    "https://api.greynoise.io",
    "https://greynoise2.auth0.com/userinfo"
  ],
  "iat": 1646586629,
  "exp": 1646673029,
  "azp": "t4qMeMgOoiWP1k8Bgh9c6Hw80wrbC2oR",
  "scope": "openid profile offline_access",
  "roles": [
    "alerts-admin",
    "admin",
  ]
}
```

</td><td>

```json
{
  "iss": "https://auth.greynoise.io/",
  "sub": "google-oauth2|101521626408772320537",
  "aud": [
    "https://api.greynoise.io",
    "https://greynoise2.auth0.com/userinfo"
  ],
  "iat": 1646586629,
  "exp": 1646673029,
  "azp": "t4qMeMgOoiWP1k8Bgh9c6Hw80wrbC2oR",
  "scope": "openid profile offline_access",
  "permissions": [
     "admin",
     "alerts-daily",
     "alerts-weekly"
  ]
}
```

</td></tr>
</tbody></table>
