# <img src="http://cdn.tjw.io/images/sails-logo.png" height='43px' /> permissions

## Creating Roles
By default, all new Users are given the `registered` role. Creating a new `Role` is just like creating any other sails.js object:

Let's say you want to create a new Role called `collaborator`, and assign it to User `tjwebb`:

```js
User.findOne({ username: 'tjwebb' })
  .then(function (user) {
    return Role.create({
      name: 'collaborator',
      users: [ user.id ]
    });
  .then(function (role) {
    console.log(role);
  })
  .catch(function (error) {
    console.error(error);
  });
```

You can also use the sails.js blueprint endpoints to accomplish the same thing, e.g. `GET /role/create?name=collaborator`. 

**Note:** When using the REST endpoints, make sure you are authenticated as a user who has sufficient Permissions to create new Roles! By default, the only user allowed to do this is [**the admin user**](https://github.com/tjwebb/sails-permissions#3-set-environment-variables).

## Creating Permissions
Creating a Role is super easy. By default, new Roles have no Permissions. To grant new Permissions to a Role, just create Permission objects just like any other sails.js model, and associate it with a Role.

Let's say you want to grant Users with the role `collaborator` with the ability to `create` and `read` all `Project` and `Issue` objects.

```js
Promise.bind({ }, Role.findOne({ name: 'collaborator' })
  .then(function (role) {
    this.role = role;
    return Model.find({ name: [ 'Project', 'Issue' ] });
  })
  .map(function (model) {
    return [
      Permission.create({
        model: model.id,
        action: 'create',
        role: this.role.id
      }),
      Permission.create({
        model: model.id,
        action: 'read',
        role: this.role.id
      })
    ];
  })
  .spread(function(createPermission, readPermission) {
    sails.log('new create permission', createPermission);
    sails.log('new read permission', readPermission);
  })
  .catch(sails.log.error);
```

## Revoking Permissions
Permissions are revoked simply by deleting the relevant `Permission` object.

Let's say we want to revoke the `create` Permission we just granted to the `collaborator` Role for `Project`.

```js
Promise.bind({ }, Role.findOne({ name: 'collaborator' })
  .then(function (role) {
    this.role = role;
    return Model.findOne({ name: 'Project' });
  })
  .then(function (model) {
    return Permission.destroy({
      model: model.id,
      action: 'read',
      role: role.id,
    });
  })
  .then(function () {
    sails.log('revoked "read" from "collaborator" on "Project"');
  })
  .catch(sails.log.error);
```