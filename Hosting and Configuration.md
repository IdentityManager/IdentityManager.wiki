### Hosting

IdentityManager is hosted as Katana middleware. It can be configured with the `UseIdentityManager` extension method and accepts an `IdentityManagerConfiguration` configuration object.

### Configuration

`IdentityManagerConfiguration` provides properties for configuring IdentityManager. This includes:

* `IdentityManagerFactory` : Provides the factory function which is invoked per-HTTP request to create an instance of the `IIdentityManagerService`. The `IIdentityManagerService` is the main service to abstract the identity management store being used.

* `SecurityMode` : Enum to indicate the security mode of IdentityManager. Choices are `LocalMachine` where only requests running from `localhost` are allowed, or `OAuth2` where authentication is obtained from an OAuth2 authorization server 

* `OAuth2Configuration` : Contains the information to establish trust to an OAuth2 authorization server. This is only needed when the `SecurityMode` is `OAuth2`.

* `AdminRoleName` : Role name that the user must be in to grant access to IdentityManager. The role must be present in the OAuth2 access token.

* `DisableUserInterface` : Flag to disable the HTML user interface part of IdentityManager. This would be set if only the RESTful API is intended to be used.