## Introduction

We are glad that you would like to learn RepoDb. In this page, you will learn the following.

- Installation of *RepoDb* in your solution.
- Understanding the *Primary*, *Identity* and *Map* attributes.
- Making a *CRUD* calls.
- The *Async* methods.
- Calling an operation via *TableName*.

## Before we begin

In this tutorial, the programming language we will be using is C# and the database provider we will be using is SQL Server. Please have at least Visual Studio 2017 and SQL Server 2016 installed in your machine.

Please follow the steps below before proceeding to the next section.

#### Pre-requisites

- You have a SQL Server database created already.
- You have a C# Solution created already.

#### Creating a sample database table

```
CREATE TABLE [dbo].[Customer]
(
	[Id] BIGINT IDENTITY(1,1) 
	, [Name] NVARCHAR(128) NOT NULL
	, [Address] NVARCHAR(MAX)
	, [DateInsertedUtc] DATETIME2(5) NOT NULL
	, [ModifiedBy] NVARCHAR(64) NOT NULL
	, CONSTRAINT [PK_Customer] PRIMARY KEY CLUSTERED ([Id] ASC )
)
ON [PRIMARY];
```

The SQL script above creates a table named `[Customer]` under the schema of `[dbo]`. The field `[Id]` is being set as the **primary** field and is also an **identity**.

#### Creating a corresponding C# class object

```
public class Customer
{
	public long Id { get; set; }
	public string Name { get; set; }
	public string Address { get; set; }
	public DateTime DateInsertedUtc { get; set; }
	public string ModifiedBy { get; set; }
}
```

## Installation

To install RepoDb, write the script below in the `Package Manager Console` and press the `Enter` key.

```
Install-Package RepoDb
```

The installation will only take few seconds to complete.