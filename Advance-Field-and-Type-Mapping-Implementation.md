## Introduction

In this page, you will learn the following.

- [Field-Level Mapping](https://github.com/mikependon/RepoDb/wiki/Advance-Field-and-Type-Mapping-Implementation#field-level-mapping)
- [High-Level Mapping](https://github.com/mikependon/RepoDb/wiki/Advance-Field-and-Type-Mapping-Implementation#high-level-mapping)
- [Enumeration Mapping](https://github.com/mikependon/RepoDb/wiki/Advance-Field-and-Type-Mapping-Implementation#high-level-mapping)
- [Conversion Type](https://github.com/mikependon/RepoDb/wiki/Advance-Field-and-Type-Mapping-Implementation#conversion-type-auto-mapping)

## Before we begin

The programming language we will be using is *C#* and the database provider we will be using is *SQL Server*.

We also would like you visits the Microsoft [documentation](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/sql-server-data-type-mappings) with regards to *C#* and *SQL Server* type mappings.

**Note**: This feature is not limited to *SQL Server* RDBMS Data Provider.

## Field-Level Mapping

A *field-level* mapping is the process of forcing *Specific Class Property* of the class to be mapped to a *Specific Database Type*. The mapping can be done through *TypeMap* attribute.

Let us say you want to force map the *OrderDateUtc* column of *Order* class to *DbType.DateTime2* database type. This can be done through the code snippets below.

```csharp
public class Order
{
	public long Id { get; set; }
	public long ProductId { get; set; }
	public long CustomerId { get; set; }
	[TypeMap(DbType.DateTime2)]
	public DateTime OrderDateUtc { get; set; }
	public int Quantity { get; set; }
	public DateTime DateInsertedUtc { get; set; }
	public DateTime DateModifiedUtc { get; set; }
	public string ModifiedBy { get; set; }
}
```

By default, all *System.DateTime* type is mapped to *DbType.DateTime* database type by ADO.Net. The codes above address the field-specific mapping issues.

This scenario is very useful specially if you are working with *byte* (*blobs* or *spatials*) data types.

#### What happened behind the scene of field-level mapping?

Before the library executes the actual SQL Statements, it sets the *DbCommand.DbType* property of the *@OrderDateUtc* parameter to *DbType.DateTime2*.

Please see the pseudo code below.

```csharp
var parameter = command.CreateParameter();
parameter.Name = "@OrderDateUtc";
parameter.DbType = DbType.DateTime2;
command.Parameters.Add(parameter);
var result = command.ExecuteScalar();
```

## High-Level Mapping

A *high-level* mapping is the process of forcing *Specific .NET CLR Type* of the class to be mapped to a *Specific Database Type*. The mapping can be done through *TypeMapper* class.

Let us say you want to force map all the *System.DateTime* CLR Types to *DbType.DateTime2* database type. This can be done through the code snippets below.

```csharp
TypeMapper.Map(typeof(DateTime), DbType.DateTime2);
```

You can read more about this on our [documentation](https://repodb.readthedocs.io/en/latest/pages/typemapping.html).

#### What happened behind the scene of high-level mapping?

Before the library executes the actual SQL Statements, it sets the *DbCommand.DbType* property of the all date parameters to *DbType.DateTime2*.

Please see the pseudo code below.

```csharp
foreach (var property in properties)
{
	if (property.PropertyType == typeof(DateTime))
	{
		var parameter = command.CreateParameter();
		parameter.Name = $"@{property.Name}";
		parameter.DbType = DbType.DateTime2;
		command.Parameters.Add(parameter);
	}
}
var result = command.ExecuteScalar();
```

## Enumeration Mapping

## Conversion Type (Auto Mapping)

---------

**Voila! You have completed this tutorial!**
