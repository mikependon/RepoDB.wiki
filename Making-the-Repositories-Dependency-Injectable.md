## Pre-requisites

Before you proceed with this tutorial we suggest that you first visit our [Implementing a Repository](https://github.com/mikependon/RepoDb/wiki/Implementing-a-Repository) page if you have not read it yet.

## Introduction

In this page, you will learn the following.

- [Implement a Repository with its own Interface Definition]()
- [Injecting a Repository in .NET Core REST API Project]().
- [Calling the Repository operations from the Controller]().

## Before we begin

In this tutorial, the programming language we will be using is C# and the database provider we will be using is SQL Server. Please have at least Visual Studio 2017 and SQL Server 2016 installed in your machine.

Also, we will only targetting creating a simple *.NET Core REST API* and have the *Repository* object get injected and being called at the *Controllers*.

Please follow the steps below before proceeding to the next section.

### Setup the database and table

- Create a database by following the [create a table](https://github.com/mikependon/RepoDb/wiki/Getting-Started#create-a-database) section of [Getting Started](https://github.com/mikependon/RepoDb/wiki/Getting-Started) page.
- Create a table by following the [create a table](https://github.com/mikependon/RepoDb/wiki/Getting-Started#create-a-table) section of [Getting Started](https://github.com/mikependon/RepoDb/wiki/Getting-Started) page.

### Create a C# .NET Core REST API Project

- Open the Microsoft Visual Studio.
- Click `File` > `New` > `Project...`.
- Enter the following values:
  - Project = `ASP.NET Core Web Application`
  - Name = `InventoryAPI`
  - Location = `<Do not change the default>`
  - Create directory for solution = `checked`
- Click the `OK` button.
- In the next page, select the following:
  - Type = `API`
  - Enable Docker Support = `unchecked`
  - Configure for HTTPS = `checked`
  - Authentication = `No Authentication`
- Click the `OK` button.
  
### Create a Model Class

- In the `Solution Explorer`, right-click the project `InventoryAPI` and click the `Add` > `New Solution Folder` and name it to `Models`.
- Right-click the `Models` folder and click the `Add` > `New Item...` context-menu.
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

### Create a Repository Class

- In the `Solution Explorer`, right-click the project `InventoryAPI` and click the `Add` > `New Solution Folder` and name it to `Repositories`.
- Right-click the `Repositories` folder and click the `Add` > `New Item...` context-menu.
- Enter the following values:
  - Type = `Class`
  - Name = `CustomerRepository`
- Click the `Add` button.
- The new file named `CustomerRepository.cs` will be created. Replace the class implementation with the script below.
```
public class CustomerRepository : BaseRepository<Customer, SqlConnection>
{
	public CustomerRepository()
		: base("Server=.;Database=Inventory;Integrated Security=SSPI")
	{ }
}
```
- Press `Ctrl+S` keys to save the changes.

### Create a Repository Interface

- In the `Solution Explorer`, right-click the project `InventoryAPI` and click the `Add` > `New Solution Folder` and name it to `Interfaces`.
- Right-click the `Interfaces` folder and click the `Add` > `New Item...` context-menu.
- Enter the following values:
  - Type = `Interface`
  - Name = `ICustomerRepository`
- Click the `Add` button.
- The new file named `ICustomerRepository.cs` will be created. Replace the interface implementation with the script below.
```
public interface ICustomerRepository
{
	long Add(Customer customer);
	Customer Get(long id);
	int Modify(Customer customer);
	int Remove(long id);
}
```
- Press `Ctrl+S` keys to save the changes.

## Implement a Repository with its own Interface Definition

## Injecting a Repository in .NET Core REST API Project

## Calling the Repository operations from the Controller
