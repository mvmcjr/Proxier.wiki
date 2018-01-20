## `AssemblyExtensions`

Assembly extensions
```csharp
public static class Proxier.Extensions.AssemblyExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<Type>` | GetLoadableTypes(this `Assembly` assembly) | Get all loadable types | 


## `FluentExtensions`

Fluent mapper extensions
```csharp
public static class Proxier.Extensions.FluentExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `FluentResult` | AddClassAttribute(this `FluentResult` fluentResult, `Expression`1[]` attributes) | Adds a class attribute. | 
| `FluentResult` | AddOrMerge(this `FluentResult` result) | Adds or merge to the global type overrides. | 
| `FluentResult` | AddProperty(this `T` item, `String` name, `Type` propType) |  | 
| `FluentResult` | AddPropertyAttribute(this `FluentResult` fluentResult, `Expression`1[]` attributes) | Adds a property attribute. | 
| `FluentResult` | AddPropertyAttribute(this `T` item, `PropertyInfo` propertyInfo, `Expression`1[]` attributes) | Adds a property attribute. | 


## `FluentResult`

Represents a result from Fluent extensions
```csharp
public class Proxier.Extensions.FluentResult

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `AttributeMapper` | AttributeMapper | Gets the attribute mapper. | 
| `Object` | Object | Gets the object. | 
| `PropertyInfo` | PropertyInfo | Gets the property information. | 
| `Boolean` | SaveAsGlobal | Gets a value indicating whether [save as global]. | 


## `MapperExtensions`

Mapper extensions
```csharp
public static class Proxier.Extensions.MapperExtensions

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DynamicNamespace | The proxier dynamic assembly name | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Type` | AddParameterlessConstructor(this `Type` type) | Adds a parameterless constructor. | 
| `Object` | CopyTo(this `Object` baseClassInstance, `Object` target) | Copies object to another object using reflection. | 
| `Object` | CopyTo(this `Object` baseClassInstance, `Type` targetType) | Copies object to another object using reflection. | 
| `PropertyBuilder` | CreateProperty(this `String` name, `TypeBuilder` typeBuilder, `Type` propertyType) | Create a property on a typeBuilder | 
| `IEnumerable<Type>` | GetAllBaseTypes(this `Type` type) | Gets all base types. | 
| `T` | GetInjectedObject(this `T` obj) |  | 
| `Type` | GetInjectedType(this `Type` type, `AttributeMapper` amapper = null, `Boolean` ignoreCache = False) | Gets the injected version of a type | 
| `T` | GetMapper(this `Type` type) | Finds a parent mapper from a type. | 
| `AttributeMapper` | GetMapper(this `Type` type) | Finds a parent mapper from a type. | 
| `ILookup<String, Object>` | GetPropertiesValue(this `Object` obj) | Gets all the properties values, the key being its name. | 
| `PropertyInfo` | GetPropertyInfo(this `TSource` source, `Expression<Func<TSource, TProperty>>` propertyLambda) |  | 
| `Boolean` | HasParameterlessContructor(this `Type` type) | Gets if type has a parameterless constructor | 
| `T` | HasTypeOverride(this `T` item) |  | 
| `Type` | InjectClassAttributes(this `Type` type, `Expression`1[]` expressions) | Injects attributes to a class. | 
| `Type` | InjectProperty(this `Type` type, `String` name, `Type` propertyType) | Inject a new property into a type | 
| `Type` | InjectPropertyAttributes(this `Type` type, `PropertyInfo` propInfo, `Expression`1[]` expressions) | Injects the property attributes. | 


## `PropertyInfoExtensions`

Property info extensions
```csharp
public static class Proxier.Extensions.PropertyInfoExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<PropertyWrapper>` | GetHighestProperties(this `Type` type) | Get all properties, keeping the token position. | 
| `PropertyInfo` | GetHighestProperty(this `Type` type, `String` name) | Get the last property from a type based on a name. | 
| `Object` | GetHighestPropertyValue(this `Object` obj, `String` property) | Gets the highest property value. | 


