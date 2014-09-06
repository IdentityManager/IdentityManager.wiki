### Users

A user in IdentityManager is assumed to have a unique identifier (known as the _subject_), optionally a _username_ (the value used to authenticate), and optionally a display name (known simply as _name_). All of these data types are determined by the identity management library, but are modeled as `string` in IdentityManager for flexibility. These values are used when displaying the list of users.

In addition to the values described above, users will contain additional data which is categorized in two ways: _claims_ and _properties_.

#### Claims

_Claims_ are simply key/value pairs that represent the data associated with the user. Claims allow for any key/value pair and any number of claims are allowed. This allows the manipulation of arbitrary data on the user and this data can then be used by an application, assuming the correct claim types and values are used. From the user interface and RESTful API, claims can only be added or removed.

In an `IIdentityManagerService` implementation, the IdentityManager claims are typically mapped to the traditional `Claim` concept and class in .NET. This means that they are typically stored as key/value pairs in the underlying database, but could technically be stored in any way desired.

#### Properties

_Properties_ are similar to claims in that they are a key/value pair and model data associated with the user. The main difference, though, is that properties have metadata (with the `PropertyMetadata` class). The metadata defines a fixed set of properties that is associated with a user. This metadata also contains the data type of the property as well as a flag indicating if it is required. From the user interface and RESTful API, properties can only be set.

Properties are an abstraction and can be stored in any way desired in the actual identity management system. A property could be stored as a claim or as a .NET property of an entity class (and thus a column in a database table), or in any other way desired. 

IdentityManager properties are intended to either model .NET properties of entity classes used by the underlying identity management system, or to draw special attention (or even require) a certain type of claim that is expected on a user. In short, a property is simply a way to display a value when editing a user that has special importance, or requirements. The concept of property in IdentityManager allows control in how the value is presented and manipulated in the user interface.