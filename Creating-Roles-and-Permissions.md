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

## Creating Permissions
Creating a Role is super easy. By default, new Roles have no Permissions. To grant new Permissions to a Role, just create Permission objects just like any other sails.js model, and associate it with a Role.

Let's say you want to grant Users with the role `collaborator` with the ability to `create` and `read` all `Project` and `Issue` objects.

```js
Promise.bind({ }, Role.findOne({ name: 'collaborator' })
  .then(function (role) {
    this.role = role;
    return Model.find({ name: [ 'Project', 'Issue' ] });
  })
  .each(function (model) {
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
  .spread(createPermission, readPermission) {
    console.log('new create permission', createPermission);
    console.log('new read permission', readPermission);
  })
  .catch(function (error) 
    console.error(error);
  });
```