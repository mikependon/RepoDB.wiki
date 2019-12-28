## Introduction

In this page, we will explain to you why it is important to use the *ConnectionPersistency* when working with *Repository*.

## What is Connection Persistency?

Practically, it refers to the persistency of the database connection that has already been opened and used. It enable the developers to reuse the existing opened connection object until the *Close* (or the *Dispose*) method has been manually called.

**Note**: You can reopen the connection object even it has been closed.

We usually dispose the connection object right after we used it.

Please See sample code below.

```csharp
using (var connection = new SqlConnection(ConnectionString))
{
	var customers = connection.QueryAll<Customer>();
}
```

**Note**: By using the `using` keyword, the connection object is automatically disposed right after the execution.

In some cases, we tend not to dispose the connection object as we would like to use it for further calls. Mostly, by doing this, our intention is to maximize the performance. But *behind-the-scene*, we are also helping the engine managing the database *connection pool*.

In short, we declare the connection object to be accessible anywhere in the application.

```csharp
private static SqlConnection ActiveConnection = new SqlConnection(ConnectionString))
```

And reusing it on any database related activity. Like for *Insert* operation.

```csharp
var customers = ActiveConnection.QueryAll<Customer>();
```

Or *Delete* operation.

```csharp
var deletedRows = ActiveConnection.Delete<Customer>(11911);
```

And any other calls.

The best way to do this inside *RepoDb* library is to persist everything in a *Singleton Repository* object. You will learn more in the next sections.

## Repository Connection Persistency

In *RepoDb*, the *ConnectionPersistency* is provided in order for the developer to enable the re-usability of the connection object within the *Repository* object.

**Below are the values:**
- *PerCall* - a new connection is being created on every call of the repository operation.
- *Instance* - a single connection is being used until the lifetime of the repository.

By default, the *PerCall* value is used.

### Setting the ConnectionPersistency

To set the connection persistency, simply pass the value in the constructor of the *Repository*.

For *DbRepository*.

```csharp
public class InventoryRepository : DbRepository<SqlConnection>
{
	public InventoryRepository(string connectionString)
		: base(connectionString, ConnectionPersistency.Instance)
	{ }
}
```

For *BaseRepository*.

```csharp
public class CustomerRepository : BaseRepository<Customer, SqlConnection>
{
	public CustomerRepository(string connectionString)
		: base(connectionString, ConnectionPersistency.Instance)
	{ }
}
```

By doing this, all calls to the operations of the mentioned *Repositories* will use a single connection (with the same instance).

**Note**: There is a method named *CreateConnection* that will allow the developer to create a new connection object. If the *ConnectionPersistency* has been set the *Instance*, then the same instance of connection object will be returned. Unless, the *force* argument will bet set to *True*.

## Why Singleton Repository

To ensure that you are using single connection object all through the lifetime of the *Repository*, make sure to set the instance of that *Repository* to *Singleton*.

For .NET Core service registration, you can do it like below.

```csharp
services.AddSingleton<CustomerRepository, ICustomerRepository>();
```

For manual management, we prefer you customize your own *DbFactory* to handle it.

Please see sample code snippets below.

```csharp
public static class DbFactory
{
	public static object m_syncObject = new object();
	public static CustomerRepository m_customeRepository;
	
	public static CustomerRepository CustomerRepository
	{
		get { return GetCustomerRepository(); }
	}
	
	private static void GetCustomerRepository()
	{
		if (m_customeRepository == null)
		{
			lock(m_syncObject)
			{
				m_customeRepository = new CustomerRepository(ConnectionString);
			}
		}
		return m_customeRepository;
	}
}
```

And use it like below.

```csharp
var repository = DbFactory.CustomerRepository;
var customer = new Customer
{
	Name = "John Doe",
	Address = "New York"
};
repository.Insert<Customer>(customer);
```

--------

**Voila! You have completed this tutorial!**