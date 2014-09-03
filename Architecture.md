### Architecture

The functionality of IdentityManager is provided via both a RESTful API as well as a browser-based user interface.

IdentityManager defines an extensible interface to abstract the identity management system being used. Currently, MembershipReboot and ASP.NET Identity v2 are the supported identity management systems, but other identity management systems are possible (such as ASP.NET Membership, Active Directory or LDAP). This interface uses a metadata driven approach to drive the API and user interface.

IdentityManager is designed as OWIN middleware and can be run in any OWIN host. The security model can be configured to only allow users running on the same machine or can be configured to trust an OpenID Connect identity provider to authenticate users.