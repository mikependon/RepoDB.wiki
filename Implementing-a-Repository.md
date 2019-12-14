## Pre-requisites

Before you proceed with this tutorial we suggest that you first visit our [Getting Started](https://github.com/mikependon/RepoDb/wiki/Getting-Started) page if you have not read it yet.

## Introduction

In this page, you will learn the following.

- [Creating a database-level Repository](https://github.com/mikependon/RepoDb/wiki/Implementing-a-Repository#creating-a-database-level-repository).
- [Implementation with DbRepository](https://github.com/mikependon/RepoDb/wiki/Implementing-a-Repository#implementation-with-dbrepository).
- [Implementation with BaseRepository](https://github.com/mikependon/RepoDb/wiki/Implementing-a-Repository#implementation-with-baserepository).

In this tutorial, the programming language we will be using is C# and the database provider we will be using is SQL Server. Please have at least Visual Studio 2017 and SQL Server 2016 installed in your machine.

**Note**: The *database*, *table*, *project* and *model* we will be using is the same as what we have created at the [Getting Started](https://github.com/mikependon/RepoDb/wiki/Getting-Started) page. 

## What is Repository?

*Repository* is a software design pattern and practice in which it is being implemented as an additional layer between your application and your database. Through repository, you are managing how the data is being manipulated from/to the database.

In this class, we usually add the basic database operations/methods like *Insert*, *Delete* and *Update*. In some cases, we also place the advance and reporting operations/methods like *GetTotalOrdersByMonth* or *RecalculateCustomerOrdersByDateRange* here.

Then, the codes in your application is using the *Repository* object instead of directly accessing the database. Those allow the developers to follow the correct *chain-of calls* and *reusability* when it comes to data-accessibility.

## Creating a database-level Repository

A database-level repository is a *Repository* that can be used for a database specific purposes. The operations on this repository can be mostly common operations that is usable for the target database.

To implement a common *Repository*, please follow the steps below.

- In the `Solution Explorer`, right-click the `Solution` and click the `Add` > `New Solution Folder` and name it to `Repositories`.
- Right-click the `Repositories` folder and click the `Add` > `New Item...` context-menu.
- Enter the following values:
  - Type = `Class`
  - Name = `InventoryRepository`
- Click the `Add` button.
- The new file named `InventoryRepository.cs` will be created. Replace the class implementation with the script below.

```
public class InventoryRepository
{
	public InventoryRepository()
	{
		ConnectionString = "Server=.;Database=Inventory;Integrated Security=SSPI";
	}

	public string ConnectionString { get; }
}
```
- Press `Ctrl+S` keys to save the changes.

In this *Repository*, every implemented operation is using a new instance of *DbConnection* object.

### Adding a CRUD operation

Let us add the basic *CRUD* operations on our repository. Let us start by adding the *Insert* method.

Inside the *InventoryRepository* class, add the code snippets below just below the *ConnectionString* property.

```
public long Add(Customer customer)
{
	using (var connection = new SqlConnection(ConnectionString).EnsureOpen())
	{
		return connection.Insert<Customer, long>(customer);
	}
}
```

Then, add the following code snippets below to support the *Query* operation.

```
public Customer Get(long customerId)
{
	using (var connection = new SqlConnection(ConnectionString).EnsureOpen())
	{
		return connection.Query<Customer>(customerId).FirstOrDefault();
	}
}
```

And then, add the following code snippets below for *Update* operation.

```
public int Update(Customer customer)
{
	using (var connection = new SqlConnection(ConnectionString).EnsureOpen())
	{
		customer.DateModifiedUtc = DateTime.UtcNow;
		return connection.Update<Customer>(customer);
	}
}
```

Finally, add the following code snippets below to support the *Delete* operation.

```
public int Remove(long customerId)
{
	using (var connection = new SqlConnection(ConnectionString).EnsureOpen())
	{
		return connection.Delete<Customer>(customerId);
	}
}
```

By this time, our *InventoryRepository* is now having the basic *CRUD* operations which could allow the callers to do the basic operations for the *Customer* entity.

### Refactoring the Program.cs

In your *Program.cs* file, there were methods that is already implemented during the [Getting Started](https://github.com/mikependon/RepoDb/wiki/Getting-Started) tutorial.

These methods were the following:
- [DoInsert](https://github.com/mikependon/RepoDb/wiki/Getting-Started#inserting-a-record)
- [DoQuery](https://github.com/mikependon/RepoDb/wiki/Getting-Started#querying-a-record)
- [DoUpdate](https://github.com/mikependon/RepoDb/wiki/Getting-Started#updating-a-record)
- [DoDelete](https://github.com/mikependon/RepoDb/wiki/Getting-Started#deleting-a-record)

We will refactor these methods to use our newly created *InventoryRepository* class.

But before doing that, let us implement a variable that will hold an instance of *InventoryRepository* class inside the *Program.cs* file. Please copy the code snippet below and paste it in your *Program.cs* file just right after the class declaration.

```
private static readonly InventoryRepository inventoryRepository = new InventoryRepository();
```

For the *DoInsert* method, replace the implementation with the code snippets below.

```
public void DoInsert()
{
	var customer = new Customer
	{
		Name = "John Doe",
		Address = "New York",
		DateInsertedUtc = DateTime.UtcNow,
		DateModifiedUtc = DateTime.UtcNow,
		ModifiedBy = "Me"
	};
	inventoryRepository.Add(customer);
	Console.WriteLine("A customer record has been inserted.");
}
```

For the *DoQuery* method, replace the implementation with the code snippets below.

```
public void DoQuery()
{
	var customer = inventoryRepository.Get<Customer>(1);
	Console.WriteLine($"{customer.Name} ({customer.Address})");
}
```

For the *DoUpdate* method, replace the implementation with the code snippets below.

```
public void DoUpdate()
{
	var customer = inventoryRepository.Get<Customer>(1);
	customer.Name = "James Doe";
	customer.DateModifiedUtc = DateTime.UtcNow;
	inventoryRepository.Update(customer);
	Console.WriteLine("A customer record has been updated.");
}
```

And for the *DoDelete* method, replace the implementation with the code snippets below.

```
public void DoUpdate()
{
	inventoryRepository.Remove(1);
	Console.WriteLine("A customer record has been deleted.");
}
```

**Note**: I put the value *1* as corresponds to the value of the *[Id]* column of the *Customer* entity from the database. You can change this based on your database identity locally.

We are almost settled on reusing our *InventoryRepository* class within our *Program.cs* file. To test the functionalities, please copy the code snippets below and replace the *Main()* method of your *Program.cs* file.

```
public static void Main(string[] args)
{
	DoInsert();
	DoQuery();
	DoUpdate();
	DoDelete();
	Console.ReadLine();
}
```

Press the `F5` key to stat the project.

**Note**: We suggest that you put the breakpoint at the *Main()* method and do press `F11` key on every step so you would see the actual code execution.

You will see that the following messages appeared at the *Console*.

- A customer record has been inserted.
- John Doe (New York)
- A customer record has been updated.
- A customer record has been deleted.

This signifies that all operations were succeeded.

## Implementation with DbRepository

## Implementation with BaseRepository

-------

**Voila! You have completed this tutorial.**

You can now proceed in [Making the Repositories Dependency-Injectable](https://github.com/mikependon/RepoDb/wiki/making-the-repositories-dependeny-injectable) tutorial.