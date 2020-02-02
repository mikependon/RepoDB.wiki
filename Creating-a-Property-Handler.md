## Introduction

In this page, you will learn the following.

- [Implementing a customized PropertyHandler](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler#implementing-a-customized-propertyhandler)
- [Handling a JSON to Class transformation](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler#handling-a-json-to-class-transformation)
- [Handling all DateTime properties Kind](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler#handling-all-datetime-properties-kind)
- [Type-Level Property Handler](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler#type-level-property-handler)
- [Target Use-Cases and Scenarios](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler#target-use-cases-and-scenarios)

## Before we begin

The programming language we will be using is *C#* and the database provider we will be using is *SQL Server*. Please have at least *Visual Studio 2017* and *SQL Server 2016* installed in your machine.

Please follow the steps at [Creating an Inventory Database and Project](https://github.com/mikependon/RepoDb/wiki/Creating-an-Inventory-Database-and-Project) before proceeding to the next sections.

Otherwise, please ignore this step if you already have done it through [Getting Started](https://github.com/mikependon/RepoDb/wiki/Getting-Started) page.

## What is PropertyHandler?

A property handler is an object that resides in between the layer of your class model property and data-access objects (ie: *DbDataReader*). It enables the developers to customized the transformation of the property values or/and the values being inserted back to the database.

In this class, the method of the property *Getter* and *Setter* is provided so the developers can customized the transformation on their own way. The library will then used the returned value to set the actual property value or the database column value.

## Implementing a customized PropertyHandler

To implement a property handler, an interface *IPropertyHandler* must be implemented.

See the sample code snippets below.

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

Another example is to handle the transformation of type *int* and *string*.

See the sample codes below.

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

```csharp

```

