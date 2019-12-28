## Introduction

In this page, you will learn on how to work with *Enumerations* when using the *RepoDb* library.

## Before we begin

The programming language we will be using is *C#* and the database provider we will be using is *SQL Server*. Please have at least *Visual Studio 2017* and *SQL Server 2016* installed in your machine.

Please follow the steps below before proceeding to the next sections.

### Create a Database

```
- Open the Microsoft SQL Server Management Studio.
- Click `File` > `Connect Object Explorer...` menu.
- Enter the following values:
  - Server name = `.` 
  - Authentication = `Windows Authentication`
- Click the `Connect` button.
- In the `Object Explorer`, expand the top node entry.
- Right-click in the `Databases` and click the `New Database...` context-menu.
- Enter the following values:
  - Database name = `EnumDB`.
  - Owner = `<default>`
- Click the `OK` button.
```

### Create a table

- In the `Object Explorer`, under `Databases` section, right-click the `Inventory` database and click the `New Query` context-menu.
- In the query window, copy the script below.
```
CREATE TABLE [dbo].[EnumTable]
(
	[Id] INT IDENTITY(1,1) 
	, [StringDirection] NVARCHAR(128) NOT NULL
	, [IntDirection] INT NOT NULL
	, CONSTRAINT [PK_TestTable] PRIMARY KEY CLUSTERED ([Id] ASC )
)
ON [PRIMARY];
```
- Press the `F5` key.
- In the `Object Explorer`, the table named *EnumTable* is now available under `Databases` > `EnumDB` > `Tables`.

### Create a C# Project

- Open the Microsoft Visual Studio.
- Click `File` > `New` > `Project...`.
- Enter the following values:
  - Project = `Console App (.NET Core)`
  - Name = `EnumProject`
  - Location = `<Do not change the default>`
  - Create directory for solution = `checked`
- Click the `OK` button.

### Create an Enumeration

- In the `Solution Explorer`, right-click the `EnumProject` and click the `Add` > `New Folder` and name it to `Enumerations`.
- Right-click the `Enumerations` folder and click the `Add` > `New Item...` context-menu.
- Enter the following values:
  - Type = `Enum`
  - Name = `Direction`
- Click the `Add` button.
- The new file named `Direction.cs` will be created. Replace the class implementation with the script below.
```csharp
public enum Direction
{
	East = 1,
	North = 2,
	South = 3,
	West = 4
}
```
- Press `Ctrl+S` keys to save the changes.

### Create a Class

A database-level repository is a *Repository* that can be used for a database specific purposes.

- In the `Solution Explorer`, right-click the `EnumProject` and click the `Add` > `New Folder` and name it to `Models`.
- Right-click the `Models` folder and click the `Add` > `New Item...` context-menu.
- Enter the following values:
  - Type = `Class`
  - Name = `EnumClass`
- Click the `Add` button.
- The new file named `EnumClass.cs` will be created. Replace the class implementation with the script below.
```csharp
[Map("EnumTable")]
public class EnumClass
{
	public int Id { get; set; }
	public Direction StringDirection { get; set; }
	public Direction IntDirection { get; set; }
}
```
- Press `Ctrl+S` keys to save the changes.

### Insert with Enumeration

To insert a new record in the database, use the [Insert](https://repodb.readthedocs.io/en/latest/pages/connection.html#insert) operation.

Please see the sample code snippets below.

```csharp
using (var connection = new SqlConnection(ConnectionString))
{
	var model = new EnumClass
	{
		StringDirection = Direction.East,
		IntDirection = Direction.East
	};
	connection.Insert<EnumClass>(model);
}
```

Now, go to your SQL Server Management Studio and query all the *EnumTable* rows. Please execute the script below in the new Query Window.

```
SELECT * FROM [dbo].[EnumTable];
```

You will see that the content of the row is the following.

- Id = *1*
- StringDirection = *East*
- IntDirection = *4*

### Query with Enumeration

To query a record from the database, use the [Query](https://repodb.readthedocs.io/en/latest/pages/connection.html#query) operation.

Please see the sample codes below.

```csharp
using (var connection = new SqlConnection(ConnectionString))
{
	var model = connection.QueryAll<EnumClass>().First();
	Console.WriteLine($"StringDirection: {model.StringDirection}, IntDirection: {mode.IntDirection}");
}
```

The library will automatically map the *Enumeration* value based on the actual values from the database. It knows whether the type of the properties (or the fields) is on type *String* or *Int* (or convertible to each other).

**Note**: To give you more insights, the library is using the *Enum.Parse()* method to parse the propery *Enumeration* value.

## Query Expression

The type of *Enumeration* can be used to be a part of the *Query Expressions*. Either ways (ie: *Dynamics*, *Linq Expressions* or *QueryObjects*) can support it.

Please see sample codes below.

For *Linq Expression*:

```csharp
using (var connection = new SqlConnection(ConnectionString))
{
	var result = connection.Query<EnumClass>(e => e.StringDirection == Direction.East);
}
```

For *Dynamic*:

```csharp
using (var connection = new SqlConnection(ConnectionString))
{
	var result = connection.Query<EnumClass>(new { StringDirection = Direction.East });
}
```

For *QueryObject*:

```csharp
using (var connection = new SqlConnection(ConnectionString))
{
	var result = connection.Query<EnumClass>(new QueryField("StringDirection", Direction.East));
}
```

## Enumeration Mappings

We recommend that you visit our [Enumeration Mapping](https://github.com/mikependon/RepoDb/wiki/Advance-Field-and-Type-Mapping-Implementation#enumeration-mapping) section.

## Mapping Behaviors

As explained in the previous sections, the mapping of the *Enumeration* varies on the *type* of both *Class Property* or *Table Field*. Though you can override it through *Field* or *Type* mapping.

However, what will happen if the value from the database is not mappable to any of the value of the *Enumeration*?

Given with the *Direction* enumeration. The values are *East = 1*, *North = 2*, *South = 2* and *West = 4*.

**Below are the possible unmapped scenarios.**
- The column is of type (NVARCHAR) and the literal value in the database is not *East*, *North*, *South* or *West*.
- The column is of type (INT) and the value in the database is not *1*, *2*, *3* or *4*.

**Below are the implications.**
- During the *Query* operation, the operation will not find the desired record from the database.
- During the *Query* operation, an exception will be thrown if there are rows returned from the database; the value is not convertible.
- During the *Query* operation and if the type is *Int*, the operation will be succeeded. However, the value of the Class Property is not intact to the *Direction* enumeration.
- During the *Insert*, *Merge* and *Update* operations, the operation will be succeeded and will pass the *Enumeration* value from the *Client*. The database records are not uniform.

--------

**Voila! You have completed this tutorial.**
