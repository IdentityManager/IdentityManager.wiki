### PropertyMetadata

The `PropertyMetadata` class models the metadata for a property in IdentityManager. It contains:

* `Type` : A unique identifier for the property.
* `Name` : Display name for the property.
* `DataType` : Type of property. Supported types are: 
   * `String`
   * `Password`
   * `Email`
   * `Url`
   * `Number`
   * `Boolean`
* `Name` : Display name for the property.

An instance of `PropertyMetadata` can be created to model a property and when a value is being set from IdentityManager the type and value will be passed into the `SetUserPropertyAsync` or `SetRolePropertyAsync`  (depending upon the context) on the `IIdentityManagerService`. The implementation would then perform the necessary steps to set this value in the underlying identity management system.

#### ReflectedPropertyMetadata

If the `PropertyMetadata` is modeling a property on a class, then a reflection based implementation can be used instead via `PropertyMetadata.FromProperty` or `PropertyMetadata.FromPropertyName`. Then instead of the `IIdentityManagerService` implementation manually checking the property type, it can use the `PropertyMetadata.TrySet` extension method.

#### ExecutablePropertyMetadata

If the `IIdentityManagerService` implementation needs more customization over the set or get operation for a property, the `PropertyMetadata.FromFunctions` API can be used to obtain a `PropertyMetadata` that maps to a pair of delegates. 
