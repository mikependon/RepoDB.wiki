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
  - Type = `Class`
  - Name = `EnumClass`
- Click the `Add` button.
- The new file named `EnumClass.cs` will be created. Replace the class implementation with the script below.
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

To implement a common *Repository*, please follow the steps below.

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

To insert a new record in the database, use the [Insert](https://repodb.readthedocs.io/en/latest/pages/connection.html#insert) operation. See sample code snippets below.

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

You will see that the content of the row is following.

- StringDirection = *East*
- IntDirection = 4

### Query with Enumeration

```csharp
using (var connection = new SqlConnection(ConnectionString))
{
	var model = connection.QueryAll<EnumClass>().First();
	Console.WriteLine($"StringDirection: {model.StringDirection}, IntDirection: {mode.IntDirection}");
}
```

## Query Expression

## Enumeration Mappings

We recommend that you visit our [Enumeration Mapping](https://github.com/mikependon/RepoDb/wiki/Advance-Field-and-Type-Mapping-Implementation#enumeration-mapping) section.
