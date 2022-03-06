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

### RBAC with JWT Tokens 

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
<tr><td>

The cache and logger parameters must always be provided, even if the user
wants to use the default.

```go
db.Open(addr, db.DefaultCache, zap.NewNop())
db.Open(addr, db.DefaultCache, log)
db.Open(addr, false /* cache */, zap.NewNop())
db.Open(addr, false /* cache */, log)
```

</td><td>

Options are provided only if needed.

```go
db.Open(addr)
db.Open(addr, db.WithLogger(log))
db.Open(addr, db.WithCache(false))
db.Open(
  addr,
  db.WithCache(false),
  db.WithLogger(log),
)
```

</td></tr>
</tbody></table>
