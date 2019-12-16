## Introduction

We will introduce you on how to work with *Transactions* in *RepoDb*. As *RepoDb* is just an extension of *ADO.NET*, then all *Transaction* based operation is very relative to *ADO.NET*.

In this page you will learn the following:

- [Wrapping the DbConnection object into Transaction](https://github.com/mikependon/RepoDb/wiki/Working-with-Transactions#Wrapping-the-DbConnection-object-into-Transaction).
- [Using the Transaction object in the Repository](https://github.com/mikependon/RepoDb/wiki/Working-with-Transactions#Using-the-Transaction-object-in-the-Repository).

In this tutorial, the programming language we will be using is C# and the database provider we will be using is SQL Server. Please have at least Visual Studio 2017 and SQL Server 2016 installed in your machine.

## What is Database Transaction

A *database transaction* is a *Unit of Work* that is being executed within RDBMS indepedently for manipulating the data (ie: *Insert*, *Delete* or *Update*). The transaction is [*ACID*](https://en.wikipedia.org/wiki/ACID) on its on way (*Atomic*, *Consistent*, *Isolated* and *Durable*)

The transaction is being started by initiating the *BEGIN TRANSACTION* command (ie: in *SQL Server*, could be different in other) signalling the database engine that the current context must be executed within the transaction. After this, any kind of operation and calculation can be done; each action is logged automatically within the database management system.

Any failure in the operation or calculation could lead to an invalid data, and therefore the state must be rolled-back. If this happens while within the transaction, you have an opportunity to *Rollback* all activities you have executed within the transaction by calling the *ROLLBACK* command.

If all activities has been completed without any error, then the *COMMIT* command must be called to *Fully-Commit* the activity within the database management system.

## Before we begin

Let us create the *Database*, *Table*, *C# Project* and the *Models* we will gonna use on this tutorial.

### Create a database

- Open the Microsoft SQL Server Management Studio.
- Click `File` > `Connect Object Explorer...` menu.
- Enter the following values:
  - Server name = `.` 
  - Authentication = `Windows Authentication`
- Click the `Connect` button.
- In the `Object Explorer`, expand the top node entry.
- Right-click in the `Databases` and click the `New Database...` context-menu.
- Enter the following values:
  - Database name = `Inventory`.
  - Owner = `<default>`
- Click the `OK` button.

### Create a table

- In the `Object Explorer`, under `Databases` section, right-click the `Inventory` database and click the `New Query` context-menu.
- In the query window, copy the script below.
```
CREATE TABLE [dbo].[Order]
(
	[Id] BIGINT IDENTITY(1,1) 
	, [Name] NVARCHAR(128) NOT NULL
	, [Address] NVARCHAR(MAX)
	, [DateInsertedUtc] DATETIME2(5) NOT NULL
	, [DateModifiedUtc] DATETIME2(5) NOT NULL
	, [ModifiedBy] NVARCHAR(64) NOT NULL
	, CONSTRAINT [PK_Customer] PRIMARY KEY CLUSTERED ([Id] ASC )
)
ON [PRIMARY];
```
**Note**: The SQL script above creates a table named `[Customer]` under the schema of `[dbo]`. The field `[Id]` is being set as the **primary** field and is also an **identity**.
- Press the `F5` key.
- In the `Object Explorer`, the table named `Customer` is now available under `Databases` > `Inventory` > `Tables`.

### Create a C# Project

- Open the Microsoft Visual Studio.
- Click `File` > `New` > `Project...`.
- Enter the following values:
  - Project = `Console App (.NET Core)`
  - Name = `InventoryTransactionProject`
  - Location = `<Do not change the default>`
  - Create directory for solution = `checked`
- Click the `OK` button.

### Create a C# class object

- In the `Solution Explorer`, right-click the project `InventoryProject` and click the `Add` > `New Item...` context-menu.
- Enter the following values:
  - Type = `Class`
  - Name = `Customer`
- Click the `Add` button.
- The new file named `Customer.cs` will be created. Replace the class implementation with the script below.
```
public class Customer
{
	public long Id { get; set; }
	public string Name { get; set; }
	public string Address { get; set; }
	public DateTime DateInsertedUtc { get; set; }
	public DateTime DateModifiedUtc { get; set; }
	public string ModifiedBy { get; set; }
}
```
- Press `Ctrl+S` keys to save the changes.

## Wrapping the DbConnection object into Transaction

To begin with, you have to initiate the *DbConnection* object and simply call the `BeginTransaction()` method.

```
using (var connection = new SqlConnection("Server=.;Database=Inventory;Integrated Security=SSPI").EnsureOpen())
{
	var transaction = connection.BeginTransaction();
}
```

The script above returns an instance of *DbTransaction* object.

To *rollback*, simply call the `Rollback()` method of the *DbTransaction* object. See the code snippets below.

```
transaction.Rollback();
```

To *commit*, simply call the `Commit()` method of the *DbTransaction* object. See the code snippets below.

```
transaction.Commit();
```

To ensure that the activity is being rolled-back properly, we suggest that you **always** wrap any transactional activities within the *try-catch* block. See the codes below.

```
using (var connection = new SqlConnection("Server=.;Database=Inventory;Integrated Security=SSPI").EnsureOpen())
{
	using (var transaction = connection.BeginTransaction())
	{
		try
		{
			...
			transaction.Commit();
		}
		catch
		{
			transaction.Rollback();
		}
	}
}
```

**Note**: By using the *using* keyword without calling the `Rollback()` method would automatically *Rollback* all activities within the scope.

#### Testing the Transaction via Rollback

In your C# Project, double click the *Program.cs* file. Copy the code snippets below and place it just right after the `Main()` method.

```
public static void DoTransaction()
{
	using (var connection = new SqlConnection("Server=.;Database=Inventory;Integrated Security=SSPI").EnsureOpen())
	{
		using (var transaction = connection.BeginTransaction())
		{
			var customer = new
			{
				Name = "John Doe",
				Address = "New York",
				DateInsertedUtc = DateTime.UtcNow,
				DateModifiedUtc = DateTime.UtcNow,
				ModifiedBy = "ClientApplication"
			};
			connection.Insert<Customer>(customer);
			Console.WriteLine("A record has been inserted via Transaction.");
		}
	}
}
```

Replace the implementation of your `Main()` method with the codes provided below.

```
public static void Main(string[] args)
{
	DoTransaction();
	Console.ReadLine();
}
```

Build the solution by pressing the `Alt + R + B` and then press `F5` to run.

A message `A record has been inserted via Transaction.` is shown in the `Console`.

Now, let us check the database.

In your Microsoft SQL Server Management Studio, write the script below in the query window and press the `F5` key.

```
SELECT * FROM [dbo].[Customer];
```

You will notice that there is *NO* records returned from the query. This is because we have not really committed the *Transaction* object in our *C# Project*.

If you are working with multiple relationships (ie: *Order*, *OrderDetail* with *Products*), all activities will also be rolled-back automatically.

#### Committing the Transaction

Now, let us go back to your *C# Code* and add the `transaction.Commit()` calls just before the `Console.WriteLine()`. Simply replace the implementation of `DoTransaction()` method with the one below.

```
using (var transaction = connection.BeginTransaction())
{
	var customer = new
	{
		Name = "John Doe",
		Address = "New York",
		DateInsertedUtc = DateTime.UtcNow,
		DateModifiedUtc = DateTime.UtcNow,
		ModifiedBy = "ClientApplication"
	};
	connection.Insert<Customer>(customer);
	transaction.Commit();
	Console.WriteLine("A record has been inserted via Transaction.");
}
```

Build the solution by pressing the `Alt + R + B` and then press `F5` to run.

A message `A record has been inserted via Transaction.` is shown in the `Console`. This indicates that the record has been saved to the database.

Again, let us check the database.

In your Microsoft SQL Server Management Studio, write the script below in the query window and press the `F5` key.

```
SELECT * FROM [dbo].[Customer];
```

You will see that a single `Customer` record has been inserted.
