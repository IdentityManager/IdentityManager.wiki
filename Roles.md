### Roles

Roles, in IdentityManager, act as role definitions. They allow an administrator to define a set of roles that a user might be in and this is used as a convenience in the IdentityManager user interface. This is used simply to provide an easy to use checkbox list to add/remove role claims to/from users.

Roles follow a similar pattern to the design of [users](https://github.com/thinktecture/Thinktecture.IdentityManager/wiki/Users).

#### RoleSummary

A role in IdentityManager is assumed to have a unique identifier (known as the _subject_), optionally a display name (known simply as _name_), and optionally a _description_ (verbose text describing the purpose of the role). All of these data types are determined by the identity management library, but are modeled as `string` in IdentityManager for flexibility. 

These values are used when displaying the list of roles. When querying roles via `QueryRolesAsync`, the role summary information is returned as the `RoleSummary` class on the `QueryResult`. 

#### RoleDetail

Roles can also contain [properties](https://github.com/thinktecture/Thinktecture.IdentityManager/wiki/Properties), but do not have claims.

When getting a role via `GetRoleAsync`, the role's detailed information is returned as the `RoleDetail` class, which contains the [_properties_].
