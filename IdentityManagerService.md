### IdentityManagerService

The `IIdentityManagerService` interface abstracts the identity management library that IdentityManager will use. It is configured via the `IdentityManagerFactory` function on the `IdentityManagerConfiguration` and is requested on each HTTP request into IdentityManager.

#### Design

The design of the `IIdentityManagerService` interface revolves around users, roles and metadata. 

The users are the identities to be managed with IdentityManager. 

The roles in IdentityManager are role definitions and are optional. Role definitions simply provide a convenience in the user interface to populate a list when editing a user.

Metadata provides information about which operations are allowed on users and roles (create/delete) and what data the users and roles support (for editing and validation). This metadata drives the IdentityManager user interface as well as the RESTful API.

##### Users

A user in IdentityManager is assumed to have a unique identifier (known as the _subject_), optionally a _username_ (the value used to authenticate), and optionally a display name (known simply as _name_). All of these data types are determined by the identity management library, but are modeled as `string` in IdentityManager for flexibility. These values are used when displaying the list of users.

In addition to the values described above, users will contain additional data which is categorized in two ways: _claims_ and _properties_.

###### Claims

_Claims_ are simply key/value pairs that represent the data associated with the user. Claims allow for any key/value pair and any number of claims are allowed. This allows the manipulation of arbitrary data on the user and this data can then be used by an application, assuming the correct claim types and values are used. From the user interface and RESTful API, claims can only be added or removed.

In an `IIdentityManagerService` implementation, the IdentityManager claims are typically mapped to the traditional `Claim` concept and class in .NET. This means that they are typically stored as key/value pairs in the underlying database, but could technically be stored in any way desired.

###### Properties

_Properties_ are similar to claims in that they are a key/value pair and model data associated with the user. The main difference, though, is that properties have metadata (with the `PropertyMetadata` class). The metadata defines a fixed set of properties that is associated with a user. This metadata also contains the data type of the property as well as a flag indicating if it is required. From the user interface and RESTful API, properties can only be set.

Properties are an abstraction and can be stored in any way desired in the actual identity management system. A property could be stored as a claim or as a .NET property of an entity class (and thus a column in a database table), or in any other way desired. 

IdentityManager properties are intended to either model .NET properties of entity classes used by the underlying identity management system, or to draw special attention (or even require) a certain type of claim that is expected on a user. In short, a property is simply a way to display a value when editing a user that has special importance, or requirements. The concept of property in IdentityManager allows control in how the value is presented and manipulated in the user interface.

##### Roles

Roles follow a similar pattern to the design of users.

A role in IdentityManager is assumed to have a unique identifier (known as the _subject_), optionally a display name (known simply as _name_), and optionally a _description_ (verbose text describing the purpose of the role). All of these data types are determined by the identity management library, but are modeled as `string` in IdentityManager for flexibility. These values are used when displaying the list of roles.

Roles can also contain properties (as described above), but do not have claims.

###### Roles and Users

Roles are not treated in any special way on users. Rather, roles are simply a type of claim and as such as treated as such by the `IIdentityManagerService` interface semantics. The user interface, though, does treat roles separately: when editing a user a separate roles tab will be displayed. It will list all of the role definitions as defined by the roles from the `IIdentityManagerService`, and then will enable/disable the associated checkbox if the user has a role claim for the corresponding role. When the value is changed, then the role claim is added or removed via the claim API on the `IIdentityManagerService`.

##### Metadata

Metadata defines the operations and properties allowed on users and roles.

For users it indicates:
* If users can be created
* If users can be deleted
* If claims are allowed in the user interface and API
* The `PropertyMetadata` when creating users
* The `PropertyMetadata` when editing users

And for roles, it indicates:
* If roles can be created
* If roles can be deleted
* The `PropertyMetadata` when creating roles
* The `PropertyMetadata` when editing roles
* The role claim type to use from the user's claims collection

#### APIs

There are three types of APIs that the `IIdentityManagerService` interface is comprised of:
* metadata
   * `GetMetadataAsync` : returns `IdentityManagerMetadata` which describes what operations and data are supported for users and roles.
* user related operations
   * `CreateUserAsync` : Creates a user.
   * `DeleteUserAsync` : Deletes a user.
   * `QueryUsersAsync` : Queries users; supports paging and filtering.
   * `GetUserAsync` : Gets a user's details.
   * `SetUserPropertyAsync` : Updates a property on a user.
   * `AddUserClaimAsync` : Adds a claim on a user.
   * `RemoveUserClaimAsync` : Removes a claim from a user.
* role related operations
   * `CreateRoleAsync` : Creates a role.
   * `DeleteRoleAsync` : Deletes a role.
   * `QueryRolesAsync` : Queries roles; supports paging and filtering.
   * `GetRoleAsync` : Gets a roles's details.
   * `SetRolePropertyAsync` : Updates a property on a role.
