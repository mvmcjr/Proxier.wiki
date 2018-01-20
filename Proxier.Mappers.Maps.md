## `AttributeMap`

The mapper class
```csharp
public class Proxier.Mappers.Maps.AttributeMap
    : IPropertyMap

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Expression`1[]` | Attributes | This mapper attribute expression | 
| `AttributeMapper` | Parent | Gets or sets the parent. | 
| `PropertyInfo` | PropertyInfo | This mapper property info | 


## `PropertyMap`

Describes a property mappings
```csharp
public class Proxier.Mappers.Maps.PropertyMap
    : IPropertyMap

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Expression`1[]` | Attributes | This mapper attribute expression | 
| `String` | Name | Property name | 
| `AttributeMapper` | Parent | The parent mapper | 
| `Type` | PropertyType | The property type | 


## `ProxierMapper`

Proxier manager
```csharp
public static class Proxier.Mappers.Maps.ProxierMapper

```

Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Dictionary<Type, AttributeMapper>` | TypesOverrides | Global mapping overrides | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | InitializeMapperClasses(`IKernel` kernel = null) | Initializes the mapper classes (AttributeMapper). | 
| `void` | InitializeMapperClasses(`IKernel` kernel = null) | Initializes the mapper classes (AttributeMapper). | 


