## Getting Started

We are glad that you would like to learn RepoDb. In this page, you will learn the following.

- Installation of *RepoDb* in your solution.
- Understanding the *Primary*, *Identity* and *Map* attributes.
- Making a *CRUD* calls.
- The *Async* methods.
- Calling an operation via *TableName*.

## Before we begin

In this tutorial, the programming language we will be using is C# and the database provider we will be using is SQL Server. Please have at least Visual Studio 2017 and SQL Server 2016 installed in your machine.

### Creating a sample database table

```
CREATE TABLE [dbo].[Customer]
(
	[Id] BIGINT IDENTITY(1,1) 
	, [Name] NVARCHAR(128) NOT NULL
	, [Address] NVARCHAR(MAX)
	, [DateInsertedUtc] DATETIME2(5)
	, [ModifiedBy] NVARCHAR(64)
	, CONSTRAINT [PK_Customer] PRIMARY KEY CLUSTERED ([Id] ASC )
)
ON [PRIMARY];
```

The SQL script above creates a table named `[Customer]` under the schema of `[dbo]`. The field `[Id]` is being set as the **primary** field and is also an **identity**.

### Creating a C# Class

- Create SQL Table
- Create a Class Object