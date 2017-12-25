## `AttributeMapper`

Mapper abstraction
```csharp
public class Proxier.Mappers.AttributeMapper

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | AutoHide | Automatically hides elements that are not defined already. | 
| `Type` | BaseType | Gets the base type. | 
| `IKernel` | Kernel | Gets or sets the kernel. | 
| `List<Mapper>` | Mappings | Gets the mappings. | 
| `AttributeMapper` | Parent | Gets or sets the parent. | 
| `Type` | Type | Gets or sets the injected type. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnKernelLoaded() | Called when [kernel loaded]. | 
| `Object` | Spawn() |  | 
| `Object` | TransfomSpawn(`Object` createInstance) | Transfoms the spawn method. | 


## `AttributeMapper<TSource>`

Mapper abstractions
```csharp
public class Proxier.Mappers.AttributeMapper<TSource>
    : AttributeMapper

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddClassAttribute(`Expression`1[]` expression) | Add an attribute to a class. | 
| `void` | AddProperty(`String` prop, `Type` type) | Adds a mapper by name. | 
| `void` | AddPropertyAttribute(`String` prop, `Expression`1[]` expression) | Adds a mapper by name. | 
| `void` | AddPropertyAttribute(`Expression<Func<TSource, TProperty>>` propertyLambda, `Expression`1[]` expression) | Adds a mapper by name. | 


## `Mapper`

The mapper class
```csharp
public class Proxier.Mappers.Mapper

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Expression`1[]` | Expression | This mapper attribute expression | 
| `AttributeMapper` | Parent | Gets or sets the parent. | 
| `PropertyInfo` | PropertyInfo | This mapper property info | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Dictionary<Type, AttributeMapper>` | TypesOverrides | Global mapping overrides | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | InitializeMapperClasses(`IKernel` kernel = null) | Initializes the mapper classes (AttributeMapper). | 
| `void` | InitializeMapperClasses(`IKernel` kernel = null) | Initializes the mapper classes (AttributeMapper). | 


## `MapperExtensions`

Mapper extensions
```csharp
public static class Proxier.Mappers.MapperExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Type` | AddParameterlessConstructor(this `Type` type) | Adds a parameterless constructor. | 
| `Object` | CopyTo(this `Object` baseClassInstance, `Object` target) | Copies object to another object using reflection. | 
| `PropertyBuilder` | CreateProperty(this `String` name, `TypeBuilder` typeBuilder, `Type` propertyType) | Create a property on a typeBuilder | 
| `T` | FindOverridableType(this `Type` type) | Finds a parent mapper from a type. | 
| `AttributeMapper` | FindOverridableType(this `Type` type) | Finds a parent mapper from a type. | 
| `IEnumerable<Type>` | GetAllBaseTypes(this `Type` type) | Gets all base types. | 
| `T` | GetInjectedObject(this `T` obj) |  | 
| `Type` | GetInjectedType(this `Type` type) | Gets the injected version of a type | 
| `PropertyInfo` | GetPropertyInfo(this `TSource` source, `Expression<Func<TSource, TProperty>>` propertyLambda) |  | 
| `Boolean` | HasParameterlessContructor(this `Type` type) | Gets if type has a parameterless constructor | 
| `Type` | InjectClassAttributes(this `Type` type, `Expression`1[]` expressions) | Injects attributes to a class. | 
| `Type` | InjectProperty(this `Type` type, `String` name, `Type` propertyType) | Inject a new property into a type | 
| `Type` | InjectPropertyAttributes(this `Type` type, `PropertyInfo` propInfo, `Expression`1[]` expressions) | Injects the property attributes. | 


## `PropertyInfoExtensions`

Property info extensions
```csharp
public static class Proxier.Mappers.PropertyInfoExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<PropertyWrapper>` | GetHighestProperties(this `Type` type) | Get all properties, keeping the token position. | 
| `PropertyInfo` | GetHighestProperty(this `Type` type, `String` name) | Get the last property from a type based on a name. | 
| `Object` | GetHighestPropertyValue(this `Object` obj, `String` property) | Gets the highest property value. | 


## `PropertyWrapper`

PropertyInfo wrapper maintaining the token.
```csharp
public class Proxier.Mappers.PropertyWrapper

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `PropertyInfo` | PropertyInfo | The propertyInfo. | 
| `Int32` | Token | The original token. | 


