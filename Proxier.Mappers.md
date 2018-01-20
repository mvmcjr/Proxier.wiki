## `AttributeMapper`

Mapper abstraction
```csharp
public class Proxier.Mappers.AttributeMapper

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<AttributeMap>` | AttributeMappings | Gets the mappings. | 
| `Type` | BaseType | Gets the base type. | 
| `List<PropertyMap>` | CustomProperties | Represents custom properties | 
| `IKernel` | Kernel | Gets or sets the kernel. | 
| `AttributeMapper` | Parent | Gets or sets the parent. | 
| `Type` | Type | Gets or sets the injected type. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddClassAttribute(`Expression`1[]` expression) | Add an attribute to a class. | 
| `void` | AddProperty(`String` prop, `Type` type) | Adds a mapper by name. | 
| `void` | AddPropertyAttribute(`String` prop, `Expression`1[]` expression) | Adds a mapper by name. | 
| `void` | Merge(`AttributeMapper` toMerge) | Merges the specified attribute mapper to this one. | 
| `void` | OnKernelLoaded() | Called when [kernel loaded]. | 
| `Object` | Spawn() |  | 
| `Object` | TransfomSpawn(`Object` createInstance) | Transforms the spawn method. | 


## `AttributeMapper<TSource>`

Mapper abstractions
```csharp
public class Proxier.Mappers.AttributeMapper<TSource>
    : AttributeMapper

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddPropertyAttribute(`Expression<Func<TSource, TProperty>>` propertyLambda, `Expression`1[]` expression) |  | 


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


