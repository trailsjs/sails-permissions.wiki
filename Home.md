## Concepts

#### Users, Roles, and Permissions
A `User` is granted permission to perform an action on an object if they have a `Role` which has the requested `Permission`. A user object must have at least one role, and may have many.

TODO complete

### Inheritance
- A role object inherits the permissions granted by its parents. Since its parents will also inherit the permissions of their parents, a role grants its users the permissions that it defines as well as those defined by all of its parents and grandparents.

#### Inheritance Example
- Role A: grants read, create on `Account`
- Role B: grants delete on `Account` and `Customer`
- Role C: *inherits* Role B, grants update on `Customer`

User **alice** has roles A and B, and User **bob** has only role C.
##### Alice can:
| Account | Customer
|:---|:--|
| create, read, delete | delete

##### Bob can:
| Account | Customer
|:--|:--|
| delete | update, delete

## API

#### [`Role`](https://github.com/tjwebb/xtuple-api/blob/master/api/models/Role.js)
| column | description |
|:--|:--|
name | The name of this role
children | Roles that inherit their permissions from this Role
parents | Roles that this Role inherits its permissions from
users | Users who have this Role
permissions | Permissions that this Role grants to its users

#### [`Permission`](https://github.com/tjwebb/xtuple-api/blob/master/api/models/Permission.js)
| column | description |
|:--|:--|
| method | 'create', 'read', 'update', 'delete', or method name
| model | the `Model` that this permission applies to
| attribute | the model attribute that this permission applies to; '*' by default
