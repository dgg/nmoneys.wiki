# Third Party Serialization

Serialization for third party libraries (those not included in the .NET framework) is supported via separate NuGet packages (one per library) that provide the source code needed to customize the serialization process.

> NOTE: the process and artifacts needed is different for each library. A different section will be provided for each library.

## Json.NET

![NMoneys JsonNET Nuget](img/NMoneys_JsonNET_Nuget.png)

[![NuGet version](https://badge.fury.io/nu/nmoneys.serialization.json_net.svg)](https://www.nuget.org/packages/nmoneys.serialization.json_net)

Once the package is installed, there are available three custom converters

  * `CanonicalMoneyConverter`
  * `DefaultMoneyConverter`
  * `NumericalMoneyConverter`

Each converter can be configured as per _Json.NET_ configuration instructions:

  * pass the converter as an optional parameter to either`.SerializeObject()`or `.DeserializeObject()` static methods of `JsonConvert`
  * Use the [.Converters](http://james.newtonking.com/json/help/index.html?topic=html/P_Newtonsoft_Json_JsonSerializerSettings_Converters.htm) collection of a `JsonSerializerSettings` instance that will be passed to any of the aforementioned methods

If _Json-NET_ is used by a framework/library, refer to that library documentation on how to customize serialization/deserialization. Or you can drop a line in the discussion group in case someone can give a hand.

### CanonicalMoneyConverter

This converter processes the same input/output as the built-in JSON serialization of the library when using the built-in `DataContractJsonSerializer`: an _Amount_ numeric property and a _Currency_ object with a three-letter code (by default) _IsoCode_ property.

Property casing must be configured outside this converter, for example, using a different implementation of `DefaultContractResolver`.

``` json
{"Amount" : 123.4, "Currency" : {"IsoCode" : "XXX"}}
```

### DefaultMoneyConverter

This converter produces a standard representation of a monetary quantity: an _Amount_ numeric property and a _Currency_ code that can be serialized either as a string (the default or providing `CurrencyStyle.Alphabetic` to the converter constructor) or as a number (providing `CurrencyStyle.Numeric` to the converter constructor).

Property casing must be configured outside this converter, for example, using a different implementation of `DefaultContractResolver`.

``` json
{"Amount" : 123.4, "Currency" : "XXX"}
{"amount" : 123.4, "currency" : 999}
```

### CurrencyLessMoneyConverter

This converter is a deserializer designed to provide some limited support to legacy integration processes in which a numeric property is included, but no currency is specified in the input, but a default currency (`XXX` by default) can be provided at the time of instantiating the converter.

## ServiceStack

![NMoneys ServiceStack Nuget](img/NMoneys_ServiceStack_Nuget.png)

[![NuGet version](https://badge.fury.io/nu/nmoneys.serialization.service_stack.svg)](https://www.nuget.org/packages/nmoneys.serialization.service_stack)

_ServiceStack_ follows a completely different configuration model than _Json.NET_. In order to customize how a type needs to be serialized/deserialized a pair of functions is provided to the configurator, via `JsConfig<Money>.RawSerializationFx` and `JsConfig<Money>.RawDeserializationFx`.

The functions that can be provided are the ones defined in the static `.Serialize()` and `.Deserialize()` methods in the following classes:

  * `CanonicalMoneySerializer`
  * `DefaultMoneySerializer`
  * `CurrencyLessMoneySerializer`

### CanonicalMoneySerializer
Provides functions to serialize and deserialize the same input/output as the built-in JSON serialization of the library when using the built-in `DataContractJsonSerializer`: an _Amount_ numeric property and a _Currency_ object with a three-letter code (by default) _IsoCode_ property.

Property casing must be configured outside this serializer using, for instance, `JsConfig.EmitCamelCaseNames`.

``` json
{"Amount" : 123.4, "Currency" : {"IsoCode" : "XXX"}}
```

### DefaultMoneySerializer

Provides functions to serialize and deserialize the same input/output as a standard serializer would do with a monetary quantity: an _Amount_ numeric property and an alphabetical _Currency_ code.

The currency code can be processed either as a three-letter code (using `DefaultMoneySerializer` methods) or as a numeric code (using `DefaultMoneySerializer.Numeric` methods).

Property casing must be configured outside this serializer using, for instance, `JsConfig.EmitCamelCaseNames`.

``` json
{"Amount" : 123.4, "Currency" : "XXX"}
{"amount" : 123.4, "currency" : 999}
```

### CurrencyLessMoneySerializer

Defines a function designed to provide some limited support to legacy integration processes in which a numeric property is included, but no currency is specified in the input, but a default currency (`XXX`) can be used.

Due to the functional style of configuration, no other default currency can be specified. But source code is easy enough to modify.

## RavenDB

![NMoneys RavenDB Nuget](img/NMoneys_RavenDB_Nuget.png)

[![NuGet version](https://badge.fury.io/nu/nmoneys.serialization.raven_db.svg)](https://www.nuget.org/packages/nmoneys.serialization.raven_db)

_RavenDB_ uses its own "internalized" version of _Json.NET_ under its own namespace. The very same converters (`CanonicalMoneyConverter`, `DefaultMoneyConverter` and `NumericalMoneyConverter`) are included in the package and their usage is exactly the same.

The only difference occurs when configuring the converters, as serialization happens not by invoking a method on `JsonConvert`. In order to use any of the provided converters, they can be added to the `.Converters` collection from the `JsonSerializer` instance configurable via the `docStoreInstance.Conventions.CustomizeJsonSerializer` delegate. For instance:

``` csharp
var store = new DocumentStore() { /* initialize the store */ };
store.Conventions.CustomizeJsonSerializer = serializer => serializer.Converters.Add(new DefaultMoneyConverter());
```

## MongoDB

![NMoneys MongoDB Nuget](img/NMoneys_MongoDB_Nuget.png)

[![NuGet version](https://badge.fury.io/nu/nmoneys.serialization.mongo_db.svg)](https://www.nuget.org/packages/nmoneys.serialization.mongo_db)

Once the package is installed, there are available two custom serializers:

  * `CanonicalMoneySerializer`
  * `DefaultMoneySerializer`

In order to use a custom serializer, the serialization components of _MongoDB_ need to be configured as per _MongoDB_ configuration instructions:

  * [Specifying the Serializer](http://mongodb.github.io/mongo-csharp-driver/2.4/reference/bson/serialization/) using initialization code.

Default BSON serialization chooses to represent decimals as strings, instead of numbers.
In order to maintain homogeneity with other platforms, a numeric representation has been chosen for amounts.
If that choice causes errors due to the lack of accuracy of double, feel free to change the code of the serializers or let us know so that we can program hooks to control such representation.
  
### CanonicalMoneySerializer

This serializer processes the same input/output as the built-in JSON serialization of the library when using the built-in `DataContractJsonSerializer`: an _Amount_ numeric property and a _Currency_ object with a three-letter code (by default) _IsoCode_ property.

> The _Amount_ property is stored using the _decimal_ [BSON Type](http://mongodb.github.io/mongo-csharp-driver/2.4/reference/bson/serialization/) as per the recommendation in the "[Model monetary data](https://docs.mongodb.com/v3.4/tutorial/model-monetary-data/)" pattern.

Property casing must be configured outside this serializer, for example, using a convention such as `CamelCaseElementNameConvention`.

The currency code enumeration is always represented as a string, regardless of the configured representation of other enumerations (the default being numeric).

``` json
{"Amount" : NumberDecimal("123.4"), "Currency" : {"IsoCode" : "XXX"}}
{"amount" : NumberDecimal("123.4"), "currency" : {"isoCode" : "XXX"}}
```

### DefaultMoneySerializer

This serializer produces a standard representation of a monetary quantity: an _Amount_ numeric property and a _Currency_ code that can be serialized either as a number (the default) or as a string (using, for example, representation of `BsonType.String` for `EnumRepresentationConvention`).

> The _Amount_ property is stored using the _decimal_ [BSON Type](http://mongodb.github.io/mongo-csharp-driver/2.4/reference/bson/serialization/) as per the recommendation in the "[Model monetary data](https://docs.mongodb.com/v3.4/tutorial/model-monetary-data/)" pattern.

Property casing must be configured outside this serializer, for example, using a convention such as `CamelCaseElementNameConvention`.

``` json
{"Amount" : NumberDecimal("123.4"), "Currency" : "XXX"}
{"amount" : NumberDecimal("123.4"), "currency" : 999}
```

## MongoDB (legacy)

![NMoneys MongoDB (legacy) Nuget](img/NMoneys_MongoDBLegacy_Nuget.png)

[![NuGet version](https://badge.fury.io/nu/nmoneys.serialization.mongo_db.mongocsharpdriver.svg)](https://www.nuget.org/packages/nmoneys.serialization.mongo_db.mongocsharpdriver)

Once the package is installed, there are available two custom serializers:

  * `CanonicalMoneySerializer`
  * `DefaultMoneySerializer`

In order to use a custom serializer, the serialization components of _MongoDB_ need to be configured as per _MongoDB_ configuration instructions:

  * [Specifying the Serializer](http://mongodb.github.io/mongo-csharp-driver/1.11/serialization/#specifying-the-serializer) using initialization code.

Default BSON serialization chooses to represent decimals as strings, instead of numbers.
In order to maintain homogeneity with other platforms, a numeric representation has been chosen for amounts.
If that choice causes errors due to the lack of accuracy of double, feel free to change the code of the serializers or let us know so that we can program hooks to control such representation.
  
### CanonicalMoneySerializer

This serializer processes the same input/output as the built-in JSON serialization of the library when using the built-in `DataContractJsonSerializer`: an _Amount_ numeric property and a _Currency_ object with a three-letter code (by default) _IsoCode_ property.

> The _Amount_ property is stored using the _double_ BSON Type, making it susceptible to loose data due to lack of precision. For representation purposes that would be ok, but if any arithmetic needs to be done, I would strongly recommend upgrading to a newer version of MongoDB that supports decimal arithmetic.

Property casing must be configured outside this serializer, for example, using a convention such as `CamelCaseElementNameConvention`.

The currency code enumeration is always represented as a string, regardless of the configured representation of other enumerations (the default being numeric).

``` json
{"Amount" : 123.4, "Currency" : {"IsoCode" : "XXX"}}
{"amount" : 123.4, "currency" : {"isoCode" : "XXX"}}
```

### DefaultMoneySerializer

This serializer produces a standard representation of a monetary quantity: an _Amount_ numeric property and a _Currency_ code that can be serialized either as a number (the default) or as a string (using, for example, representation of `BsonType.String` for `EnumRepresentationConvention`).

> The _Amount_ property is stored using the _double_ BSON Type, making it susceptible to loose data due to lack of precision. For representation purposes that would be ok, but if any arithmetic needs to be done, I would strongly recommend upgrading to a newer version of MongoDB that supports decimal arithmetic.

Property casing must be configured outside this serializer, for example, using a convention such as `CamelCaseElementNameConvention`.

``` json
{"Amount" : 123.4, "Currency" : "XXX"}
{"amount" : 123.4, "currency" : 999}
```

## Entity Framework
![NMoneys Entity Framework Nuget](img/NMoneys_EntityFramework_Nuget.png)

[![NuGet version](https://badge.fury.io/nu/nmoneys.serialization.entity_framework.svg)](https://www.nuget.org/packages/nmoneys.serialization.entity_framework)

Although not strictly true, one can consider persistence using _Entity Framework_ a sort of serialization.
Once the package has been installed, entities that contain monetary quantities can use the type `MonetaryQuantity` for those properties storing moneys.

Once entities are sorted out, the method `.Configure()` from `MonetaryQuantityCanonicalConfigurator` (or the `.ConfigureMonetaryQuantity()` extension method) can be used to configure the complex type and its canonical storage.

By default, currencies are stored as three-characters-long fixed length strings and amounts stored as the usual _numeric(19, 4)_. If such canonical storage needs to be modified, the source code of the class can be easily changed.