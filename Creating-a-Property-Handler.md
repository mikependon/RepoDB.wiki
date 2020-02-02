## Introduction

In this page, you will learn the following.

- [Implementing a customized PropertyHandler](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler#implementing-a-customized-propertyhandler)
- [Handling a JSON to Class transformation](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler#handling-a-json-to-class-transformation)
- [Type-Level Property Handler](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler#type-level-property-handler)
- [Handling all DateTime properties Kind transformation](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler#handling-all-datetime-properties-kind-transformation)
- [Target Use-Cases and Scenarios](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler#target-use-cases-and-scenarios)

## Before we begin

The programming language we will be using is *C#* and the database provider we will be using is *SQL Server*. Please have at least *Visual Studio 2017* and *SQL Server 2016* installed in your machine.

Please follow the steps at [Creating an Inventory Database and Project](https://github.com/mikependon/RepoDb/wiki/Creating-an-Inventory-Database-and-Project) before proceeding to the next sections.

Otherwise, please ignore this step if you already have done it through [Getting Started](https://github.com/mikependon/RepoDb/wiki/Getting-Started) page.

## What is PropertyHandler?

A property handler is an object that resides in between the layer of your class model property and data-access objects (ie: *DbDataReader*, *DbCommand* and *DbParameter*). It enables the developers to customized the transformation of the property values or/and the values being inserted back to the database.

In this class, the method of the property *Getter* and *Setter* is provided so the developers can customized the transformation on their own way. The library will then used the returned value to set the actual property value or the database column value.

## Implementing a customized PropertyHandler

To implement a property handler, an interface *IPropertyHandler* must be implemented.

See the sample code snippets below that handles the transformation of type *string* and a *Class* object.

```csharp
private class PropertyToClassHandler : IPropertyHandler<string, TargetModel>
{
	public TargetModel Get(string input)
	{
		return JsonConvert.Deserialize<TargetModel>(input);
	}

	public string Set(TargetModel input)
	{
		return JsonConvert.Serialize(input);
	}
}
```

Another example is to handle the transformation of type *int* and *string*. See the sample codes below.

```csharp
public class IntToStringTypeHandler : IPropertyHandler<int?, string>
{
	public string Get(int? input)
	{
		return Convert.ToString(input);
	}

	public int? Set(string input)
	{
		return Convert.ToInt32(input);
	}
}
```

## Handling a JSON to Class transformation

In this section, we will guide you on how to implement a property handler that handles the transformation of *JSON* string into an actual *.NET CLR Type*.

Let us target the column *Address* of the *Customer* entity.

Let us say, everytime we *Insert*, *Update* or *Merge* a *Customer* data into the database, we will save the following format in the *Address* column.

```csharp
{
	HouseNo: "HouseNo",
	Street: "Street",
	ZipCode: "ZipCode",
	County: "County",
	State: "State",
	Country: "Country"
}
```

### Create an Address class

See the codes below for the *Address* class.

```csharp
public class Address
{
	public int HouseNo { get; set; }
	public string Street { get; set; }
	public int ZipCode { get; set; }
	public string County { get; set; }
	public string State { get; set; }
	public string Country { get; set; }
}
```

### Implement a custom CustomerAddressHandler

See the codes below as a handler for the *Customer* entity *Address* column transformation. The interface named *IPropertyHandler* is implemented with generic types of *String* and *Address*.

- *String* - this is the type of the database column (refers to source type).
- *Address* - this is the type of the class property (refers to target type).

```csharp
private class CustomerAddressHandler : IPropertyHandler<string, Address>
{
	public Address Get(string input)
	{
		return JsonConvert.Deserialize<Address>(input);
	}

	public string Set(Address input)
	{
		return JsonConvert.Serialize(input);
	}
}
```

The codes above convert the *JSON* string into an *Address* class when reading a data from the database. On the other hand, it converts the *Address* class into a *JSON* string when saving a data into the database.

> The *JsonConvert* class can be found at [*Newtonsoft.Json*](https://www.nuget.org/packages/Newtonsoft.Json/) library.

### Decorate the PropertyHandler Attribute

In the *Customer* class, add the *PropertyHandler* attribute by passing the type of the *CustomerAddressHandler* class into the *Address* property.

```csharp
public class Customer
{
	public long Id { get; set; }
	public string Name { get; set; }
	[PropertyHandler(typeof(CustomerAddressHandler))]
	public string Address { get; set; }
	public DateTime DateInsertedUtc { get; set; }
	public DateTime DateModifiedUtc { get; set; }
	public string ModifiedBy { get; set; }
}
```

By this time, any calls to the *Query*, *Insert*, *Update* and *Merge* operations for *Customer* entity will execute the *Get* and *Set* methods of the *CustomerAddressHandler* class.

## Type-Level Property Handler

The type-level property handler is a feature that allows you to handle all the transformation of the specific type into something.

Let us say, you would like to always convert the retrieved *DateTime* object *Kind* property into *Utc*. Or, you would like to append a literal string *years old* in the *Age* column.

A class named *PropertyTypeHandlerMapper* is used to map a specific handler for any .NET CLR Type.

See sample codes below on how to map a property handler into a specific type.

```csharp
PropertyTypeHandlerMapper.Add(typeof(DateTime), new DateTimeKindToUtcPropertyHandler());
```

## Handling all DateTime properties Kind transformation

In this section, we will guide you on how to implement a property handler that handles the transformation of *DateTime* object *Kind* property into *Utc*.

### Implement a custom DateTimeToUtcKindHandler

See the codes below for the reference implementation.

```csharp
public class DateTimeToUtcKindHandler : IPropertyHandler<DateTime, DateTime>
{
	public DateTime Get(DateTime input)
	{
		return DateTime.SpecifyKind(input, DateTimeKind.Utc);
	}

	public DateTime Set(DateTime input)
	{
		return DateTime.SpecifyKind(input, DateTimeKind.Unspecified);
	}
}
```

The codes above will convert the *DateTime* object *Kind* property value to *Unspecified* when saving the data into the database. On the other hand, it converts *Kind* property value to *Utc* when reading the data from the database.

A class named *PropertyTypeHandlerMapper* is used to map a specific handler for any .NET CLR Type.

### Register the mapping for DateTime Type and DateTimeKindToUtcPropertyHandler

See sample codes below on how to map the *DateTime* property into *DateTimeKindToUtcPropertyHandler* class property handler.

```csharp
PropertyTypeHandlerMapper.Add(typeof(DateTime), new DateTimeKindToUtcPropertyHandler());
```

Once everything is implemented, any calls to the *Query*, *Insert*, *Update* and *Merge* operations for *any* entity that has an equivalent *.NET CLR DateTime Type* convertible column from the database will execute the *Get* and *Set* methods of the *DateTimeToUtcKindHandler* class.

> The type that is defined in the mapper is equivalent to the column in the database that is convertible to that .NET CLR Type.

## Target Use-Cases and Scenarios

Here some of the actual use-cases and scenarios that you can implement on-top of the mentioned 2 use-cases above.

- Overriding the monetary columns conversion into a specific .NET type.
- Querying a child records of the parent rows.
- Updating a record as a reaction to the transformation.
- Can be used as trigger.
- Manually override the default handler for the `Enumerations`.
- and many more...

> In reality, the scenario that this feature can covered is unlimited when it comes to any property transformation.

--------

**Voila! You have completed this tutorial.**
