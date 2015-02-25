# <img src="http://cdn.tjw.io/images/sails-logo.png" height='43px' /> permissions

#### Overview
A `User` is allowed to perform an action on an object if they have a `Role` which has the requested `Permission`.

#### Permission
A `Permission` grants a `Role` the ability to perform a particular `action` on a `Model`.

#### Action
An `action` can be one of:
- create
- read
- update
- delete

#### Model
A `Model` is one of your defined Waterline collections; in sails.js, these are the modules inside `api/models`.

#### Role
`Role` links a `User` to a group of `Permission`. Many Users can share the same Role.

A `Permission` can only be granted to a single `Role`. (Permission->Role is many->one) For example, if two `Roles` want to permit the same action, two `Permission` objects must be created.