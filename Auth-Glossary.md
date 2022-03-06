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
