### Users

#### UserSummary

A user in IdentityManager is assumed to have a unique identifier (known as the _subject_), optionally a _username_ (the value used to authenticate), and optionally a display name (known simply as _name_). All of these data types are determined by the identity management library, but are modeled as `string` in IdentityManager for flexibility.

When displaying the list of users these values are returned as the `UserSummary` class on the `QueryResult` from the the `QueryUsersAsync` API on the identity manager service.

#### UserDetail

In addition to the values described above, users will contain additional data which is categorized in two ways: [_claims_](https://github.com/thinktecture/Thinktecture.IdentityManager/wiki/Claims) and [_properties_](https://github.com/thinktecture/Thinktecture.IdentityManager/wiki/Properties).

When getting a user via `GetUserAsync`, the user's detailed information is returned as the `UserDetail` class, which contains these [_claims_] and [_properties_].
