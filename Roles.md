### Roles

Roles follow a similar pattern to the design of [users](https://github.com/thinktecture/Thinktecture.IdentityManager/wiki/Users).

A role in IdentityManager is assumed to have a unique identifier (known as the _subject_), optionally a display name (known simply as _name_), and optionally a _description_ (verbose text describing the purpose of the role). All of these data types are determined by the identity management library, but are modeled as `string` in IdentityManager for flexibility. These values are used when displaying the list of roles.

Roles can also contain [properties](https://github.com/thinktecture/Thinktecture.IdentityManager/wiki/Properties), but do not have claims.

#### RoleSummary

When querying roles via `QueryRolesAsync`, the role summary information is returned as the `RoleSummary` class on the `QueryResult`. 

#### RoleDetail

When getting a role via `GetRoleAsync`, the role's detailed information is returned as the `RoleDetail` class, which contains the [_properties_](https://github.com/thinktecture/Thinktecture.IdentityManager/wiki/Properties).

#### Roles and Users

Roles are not treated in any special way on users. Rather, roles are simply a type of claim and as such as treated as such by the `IIdentityManagerService` interface semantics.

The user interface, though, does treat roles separately: when editing a user a separate roles tab will be displayed. It will list all of the role definitions as defined by the roles from the `IIdentityManagerService`, and then will enable/disable the associated checkbox if the user has a role claim for the corresponding role. When the value is changed, then the role claim is added or removed via the claim API on the `IIdentityManagerService`.