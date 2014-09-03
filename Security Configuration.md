### Security Configuration

IdentityManager has two security modes: _LocalMachine_ and _OAuth2_.

#### LocalMachine

_LocalMachine_ only allows users that are accessing IdentityManager from the same machine (_localhost_). This is for the scenario where a developer or administrator does not need or want remote access to IdentityManager. Another use case is for when the identity database is empty and need to be initialized with the initial users (which might be the initial administrator accounts).

#### OAuth2

_OAuth2_ is designed to allow users to login to IdentityManager from an OAuth2 authorization server. 