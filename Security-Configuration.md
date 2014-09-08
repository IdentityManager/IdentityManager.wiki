### Security Configuration

IdentityManager has two security modes: _LocalMachine_ and _OAuth2_.

#### LocalMachine

_LocalMachine_ only allows users that are accessing IdentityManager from the same machine (_localhost_). This is for the scenario where a developer or administrator does not need or want remote access to IdentityManager. Another use case is for when the identity database is empty and need to be initialized with the initial users (such as the initial administrator account).

#### OAuth2

_OAuth2_ is designed to allow users to login to IdentityManager from an OAuth2 authorization server. This allows an approach for proper authentication and authorization to IdentityManager. 

The OAuth2 implicit flow is used to obtain an access token from the client side JavaScript. The access token is then used to access the API of IdentityManager.

To use the _OAuth2_ mode, it is necessary to configure the `OAuth2Configuration` and optionally the `AdminRoleName` configuration properties. 

The `OAuth2Configuration` contains:
* `AuthorizationUrl` : The URL of the OAuth2 authorization server's authorization endpoint.
* `Scope` : The Scope to be requested that grants permission to use IdentityManager.
* `ClientId` : The identifier for the IdentityManager user interface as the client application requesting access.
* `Audience` : The audience to validate in the access token.
* `Issuer` : The identifier of OAuth2 authorization server to trust.
* `SigningKey` : The symmetric signing key used to sign the token. 
* `SigningCert` : The asymmetric signing key used to sign the token. 
* `PersistToken` : Flag to indicate if the access token should be stored in local storage in the browser.
* `AutomaticallyRenewToken` : Flag to indicate if the access token should be automatically renewed as the expiration approaches. This is performed with an `<iframe>` in the browser to contact the authorization server.

All properties are required, except only one of `SigningKey` or `SigningCert` is needed.

`AdminRoleName` is the role name that the user must be in to use IdentityManger. This role must be in the access token. The default value is `IdentityManagerAdministrator`.