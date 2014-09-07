### Users

A user represents the identity data that IdentityManager is designed to manage.

#### UserSummary

A user in IdentityManager is assumed to have a unique identifier (known as the _subject_), optionally a _username_ (the value used to authenticate), and optionally a display name (known simply as _name_). All of these data types are determined by the identity management library, but are modeled as `string` in IdentityManager for flexibility.

These values are used when displaying the list of users. When querying users via `QueryUsersAsync`, the user summary information is returned as the `UserSummary` class on the `QueryResult`.

#### UserDetail

In addition to the values described above, users will contain additional data which is categorized in two ways: [_claims_](https://github.com/thinktecture/Thinktecture.IdentityManager/wiki/Claims) and [_properties_](https://github.com/thinktecture/Thinktecture.IdentityManager/wiki/Properties).

When getting a user via `GetUserAsync`, the user's detailed information is returned as the `UserDetail` class, which contains these _claims_ and _properties_.
