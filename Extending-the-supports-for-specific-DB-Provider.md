## Introduction

In this page, we will show you on how to extend *RepoDb* to support specific RDBMS DB Provider.

We will cover the following activities.

- [Creating a folder structures](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-a-folder-structures)
- [Namespaces](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#namespaces)
- [Creating a database setting](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-a-database-setting)
- [Creating a database helper](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-a-database-helper)
- [Creating the needed resolvers](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-the-needed-resolvers)
- [Creating a statement builder](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-a-statement-builder)
- [Creating a library bootstrapper](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-a-library-bootstrapper)

## Before we begin

The programming language we will be using is *C#* and the database would be *SqLite*.

> We will aim to create a *SqLite* extended library. As of writing this, the official *SqLite* library is now available for [download](https://www.nuget.org/packages/RepoDb.SqLite/).

**This is the most advance and complex topic in RepoDb.**

We suggest that you call the author for any help when you have difficulties implementing your own support to a specific DB provider.

## Creating a folder structure

Within the solution, the structure of the folders must be organized based on the number of separable classes (class type based).

Please see below the list of the desired folders.

- RepoDb.SqLite

	This is the top level folder of the actual source codes. 

- RepoDb.SqLite.UnitTests

	This is the top level folder of the actual *UnitTests* source codes.

- RepoDb.SqLite.IntegrationTests

	This is the top level folder of the actual *UnitTests* source codes.

> The mentioned folders above must be at the level where the *README* and *SLN* file is residing.

### Inside RepoDb.SqLite Folder

The folders must be targeted by class types.

- DbHelpers

	This will contain all the *IDbHelper* derived classes.

- DbSettings

	This will contain all the *IDbSetting* derived classes.

- Resolvers

	This will contain all the *IResolve<T1, ..., T7>* derived classes.

- StatementBuilders

	This will contain all the *IStatementBuilder* derived classes.

### Inside the RepoDb.SqLite.sln

The folder *RepoDb.SqLite.UnitTests* and *RepoDb.SqLite.IntegrationTests* must be manually created. All the *SLN* files and the contents related to the target tests must be placed into these folders.

> Please see the actual implementation of the [*SqLite*](https://github.com/mikependon/RepoDb/tree/master/RepoDb.SqLite) extension as reference implementation.

## Namespaces

The namespaces of the classes must be the following.

- All classes that is residing inside the *DbHelpers* folder must have a namespace of *RepoDb.DbHelpers*.
- All classes that is residing inside the *DbSettings* folder must have a namespace of *RepoDb.DbSettings*.
- All classes that is residing inside the *Resolvers* folder must have a namespace of *RepoDb.Resolvers*.
- All classes that is residing inside the *StatementBuilders* folder must have a namespace of *RepoDb.StatementBuilders*.

> They should not be prefixed with *RepoDb.SqLite.FolderName*.

## Creating a database setting

A *database setting* is an object that defines the specific setting we used for the target data provider. In this tutorial, all settings we need for *SqLite* must be set on this object.

### Database setting pre-requisites

- The naming must be *DbProvider* + *DbSetting* (ie: *SqLiteDbSetting*).
- The implementation must be *internal*.
- The class must be residing inside the *DbSettings* folder.

### IDbSetting

This is the interface that is being used to mark a class to become a database setting object.

After implementing this interface, various properties values must be set.

```csharp
/// <summary>
/// Gets the character (or string) used for closing quote.
/// </summary>
public string ClosingQuote { get; } = "]";

/// <summary>
/// Gets the default schema of the database.
/// </summary>
public string DefaultSchema { get; } = null;

/// <summary>
/// Gets the character (or string) used for opening quote.
/// </summary>
public string OpeningQuote { get; } = "[";

/// <summary>
/// Gets the character (or string) used for the database command parameter quoting.
/// </summary>
public string ParameterPrefix { get; } = "@";

/// <summary>
/// Gets the character (or string) used for separating the schema.
/// </summary>
public string SchemaSeparator { get; } = ".";
```

### BaseDbSetting

This is the base class that is being used to inherit in order to create a customized database setting object.

> It is highly recommended to inherit this class over implementing the *IDbSetting* interface.

Below is the sample code snippets for implementing a customized database setting object.

```csharp
public sealed class SqLiteDbSetting : BaseDbSetting
{
	public SqLiteDbSetting()
		: base()
	{
		AreTableHintsSupported = false;
		AverageableType = typeof(double);
		ClosingQuote = "]";
		DefaultSchema = null;
		IsDirectionSupported = false;
		IsExecuteReaderDisposable = true;
		IsMultiStatementExecutable = true;
		IsPreparable = true;
		IsUseUpsert = false;
		OpeningQuote = "[";
		ParameterPrefix = "@";
		SchemaSeparator = ".";
	}
}
```

You can see the actual settings implementation [here](https://github.com/mikependon/RepoDb/blob/master/RepoDb.SqLite/RepoDb.SqLite/DbSettings/SqLiteDbSetting.cs).

## Creating a database helper

A *database helper* is a class that is used by the *core* library for the following scenarios.

- Extracting the table definitions to cache locally via *DbFieldCache* object.
- Retrieving the scoped identity during `Upsert()` operation.

### Database helper pre-requisites

- The naming must be *DbProvider* + *DbHelper* (ie: *SqLiteDbHelper*).
- The implementation must be *internal*.
- The class must be residing inside the *DbHelpers* folder.

### IDbHelper

This is the interface that is used to mark a class to become a database helper object.

After implementing this interface, the following methods must be implemented.

### GetFields

```csharp
/// <summary>
/// Gets the list of <see cref="DbField"/> of the table.
/// </summary>
/// <param name="connection">The instance of the connection object.</param>
/// <param name="tableName">The name of the target table.</param>
/// <param name="transaction">The transaction object that is currently in used.</param>
/// <returns>A list of <see cref="DbField"/> of the target table.</returns>
IEnumerable<DbField> GetFields(IDbConnection connection,
	string tableName,
	IDbTransaction transaction = null);

/// <summary>
/// Gets the list of <see cref="DbField"/> of the table in an asychronous way.
/// </summary>
/// <param name="connection">The instance of the connection object.</param>
/// <param name="tableName">The name of the target table.</param>
/// <param name="transaction">The transaction object that is currently in used.</param>
/// <returns>A list of <see cref="DbField"/> of the target table.</returns>
Task<IEnumerable<DbField>> GetFieldsAsync(IDbConnection connection,
	string tableName,
	IDbTransaction transaction = null);
```

### GetScopedIdentity

```csharp
/// <summary>
/// Gets the newly generated identity from the database.
/// </summary>
/// <param name="connection">The instance of the connection object.</param>
/// <param name="transaction">The transaction object that is currently in used.</param>
/// <returns>The newly generated identity from the database.</returns>
object GetScopeIdentity(IDbConnection connection,
	IDbTransaction transaction = null);

/// <summary>
/// Gets the newly generated identity from the database in an asychronous way.
/// </summary>
/// <param name="connection">The instance of the connection object.</param>
/// <param name="transaction">The transaction object that is currently in used.</param>
/// <returns>The newly generated identity from the database.</returns>
Task<object> GetScopeIdentityAsync(IDbConnection connection,
	IDbTransaction transaction = null);
```

Please visit this [link](https://github.com/mikependon/RepoDb/blob/master/RepoDb.SqLite/RepoDb.SqLite/DbHelpers/SqLiteDbHelper.cs) to see the actual implementation.

## Creating the needed resolvers

The resolvers are the classes that are being used to resolve certains conversion needed when composing a SQL statements.

### Resolvers pre-requisites

- The naming to these objects must be *Action* + *Resolver*. Let us say, the purpose is to convert the type DB type name to .NET CLR type, then the candidate name would be *DbTypeNameToClientTypeResolver*.
- The classes must be residing inside the *Resolvers* folder.

### Resolver implementation

Let us say, we need to make a conversion on a column [Id] to become a type of [INT].

- In *SqlServer*, we do it like this *COVERT(INT, [Id])*.
- In *SqLite*, we should do it like this *CAST([Id] AS INT)*.

See sample code snippets below.

```csharp
public string Resolve(Field field,
	IDbSetting dbSetting)
{
	if (field != null && field.Type != null)
	{
		var dbType = DbTypeResolver.Resolve(field.Type);
		if (dbType != null)
		{
			var dbTypeName = StringNameResolver.Resolve(dbType.Value).ToUpper().AsQuoted(dbSetting);
			return string.Concat("CAST(", field.Name.AsQuoted(true, true, dbSetting), " AS ", dbTypeName, ")");
		}
	}
	return field?.Name?.AsQuoted(true, true, dbSetting);
}
```

The code snippets can be found [here](https://github.com/mikependon/RepoDb/blob/master/RepoDb.SqLite/RepoDb.SqLite/DbHelpers/SqLiteDbHelper.cs).

In some cases, we also use this resolver to resolve certain *.NET CLR Types* into its equivalent *Database Type Name*.
- C# Type (*System.Int32*) = Database Type (*INT*)
- C# Type (*System.DateTime*) = Database Type (*DATETIME2(7)*)

It is usually used to inject in the *StatementBuilders*. See sample code below.

Let us say you have this constructor of the *StatementBuilder*.

```csharp
public BaseStatementBuilder(IDbSetting dbSetting,
	IResolver<Field, IDbSetting, string> convertFieldResolver = null,
	IResolver<Type, Type> averageableClientTypeResolver = null)
{
	ConvertFieldResolver = convertFieldResolver;
	AverageableClientTypeResolver = averageableClientTypeResolver;
	DbSetting = dbSetting;
}
```

And the way we pass our own customized *IResolver<T1, ..., T7>* must be like below.

```csharp
internal sealed class SqLiteStatementBuilder : BaseStatementBuilder
{
	/// <summary>
	/// Creates a new instance of <see cref="SqLiteStatementBuilder"/> object.
	/// </summary>
	public SqLiteStatementBuilder()
		: base(DbSettingMapper.Get(typeof(SQLiteConnection)),
			  new SqLiteConvertFieldResolver(),
			  new ClientTypeToAverageableClientTypeResolver())
	{ }
}
```

## Creating a statement builder

A *statement builder* is the object that is being used by the core library to generate the SQL statements for all operations.

To be more practical, when you call the `QueryAll<Customer>()` operation, a SQL statement below is being constructed via statement builder and is being executed by the engine against the database.

```
SELECT [Id], [Name], [Address] FROM [Customer];
```

### Statement builder pre-requisites

- The naming to this object must be *DbProvider* + *StatementBuiler* (ie: *SqLiteStatementBuiler*).
- The implementation must be internal.
- The class must be residing inside the *StatementBuilders* folder.

### IStatementBuilder

This is the interface that is used to implement to mark the class to become a statement builder.

After implementing this, various methods methods must be implemented.

> We recommend that you inherit the *BaseStatementBuilder* class when you are implementing your own customized statement builder.

### BaseStatementBuilder

This is the base class of all statement builder objects. We recommend that you inherit this class when implementing your own customized statement builder

With this class, some methods of the *IStatementBuilder* interface has already been implemented. Once you have inherited this class, you also inherit such implementations.

### Abstract Methods

All methods of the *BaseStatementBuider* class were implemented as *virtuals*, except for the following.

- *CreateBatchQuery* - a method that generates a SQL statement for *BatchQuery* operation.
- *CreateMerge* - a method that generates a SQL statement for *Merge* operation.
- *CreateMergeAll* - a method that generates a SQL statement for *MergeAll* operation.

**Why?**

- *BatchQuery* - each RDBMS data provider has a different syntax for *paging/batching*.
- *Merging* - not all RDBMS data providers are supporting the *MERGE* statement in the database.

### Creating a statement builder class

To create a statement builder class, simply inherits the *BaseStatementBuilder* class.

See sample code snippets below.

```csharp
internal sealed class SqLiteStatementBuilder : BaseStatementBuilder
{
	/// <summary>
	/// Creates a new instance of <see cref="SqLiteStatementBuilder"/> object.
	/// </summary>
	public SqLiteStatementBuilder()
		: base(DbSettingMapper.Get(typeof(SQLiteConnection)),
			  new SqLiteConvertFieldResolver(),
			  new ClientTypeToAverageableClientTypeResolver())
	{ }
}
```

You have to call the *base()* method on the constructor by passing the following arguments.
- *Database Setting* - the actual database settings to be used.
- *Field Convert Resolver* - a resolver that is being used by the library as an equivalent calls to *CONVERT* keyword. Please see =the actual implementation [here](https://github.com/mikependon/RepoDb/blob/master/RepoDb.SqLite/RepoDb.SqLite/Resolvers/SqLiteConvertFieldResolver.cs).
- *Average Type Resolver* - a resolver that is being used to define which type of .NET CLR type the library is going to used when calling the *Average* operation. Please see the actual implementation [here](https://github.com/mikependon/RepoDb/blob/master/RepoDb.Core/RepoDb/Resolvers/ClientTypeToAverageableClientTypeResolver.cs).

### Overriding a virtual method

If you wish to override the virtual methods provided by the *BaseStatementBuilder*, you have to implement it on your customized statement builder object.

Below is a code that overrides the default implementation of *CreateTruncate()* operation.

```csharp
/// <summary>
/// Creates a SQL Statement for truncate operation.
/// </summary>
/// <param name="queryBuilder">The query builder to be used.</param>
/// <param name="tableName">The name of the target table.</param>
/// <returns>A sql statement for truncate operation.</returns>
public override string CreateTruncate(QueryBuilder queryBuilder,
	string tableName)
{
	// Ensure with guards
	GuardTableName(tableName);

	// Initialize the builder
	var builder = queryBuilder ?? new QueryBuilder();

	// Build the query
	builder.Clear()
		.Clear()
		.Delete()
		.From()
		.TableNameFrom(tableName, DbSetting)
		.End()
		.WriteText("VACUUM")
		.End();

	// Return the query
	return builder.GetString();
}
```

Please notice on the above code snippets, a method *GuardTableName()* has been introduced to guard the argument *tableName* first. It throws an exception if the value of the *tableName* argument is empty or null.

In addition, we have added a *WriteText("VACUUM")* at the end of the SQL statement composition to command to the *SQLite* DB engine to clean all the deleted records.

> The way we do truncate in *SQLite* is to always call the *VACUUM* keyword just right after the *DELETE* keyword. Please refer to this [article](https://www.tutorialspoint.com/sqlite/sqlite_truncate_table.htm) for more information.

You can do the same overriding implementation on the other virtual methods.

## Creating a library bootstrapper

A bootstrapper is static class object that is being used to initialize all the activities needed in order for the extended library to work.

### What bootstrapper is doing?

- Registration of the database setting.
- Registration of the database helper.
- Registration of the statement builder.

### Bootstrapper pre-requisites

- The naming must be *DbProvider* + *Bootstrap* (ie: *SqLiteBoostrap*).
- The class must be implemented with *public static* access modifiers.
- The class must be residing just under the *solution* level.

### Implementation of a boostrapper

Below is the sample code that implements the bootstrapper class.

```csharp
public static class SqLiteBootstrap
{
	/// <summary>
	/// Gets the value indicating whether the initialization is completed.
	/// </summary>
	public static bool Initialized { get; private set; }

	/// <summary>
	/// Initializes all necessary settings for SqLite.
	/// </summary>
	public static void Initialize()
	{
		// Skip if already initialized
		if (Initialized == true)
		{
			return;
		}

		// Map the DbSetting
		DbSettingMapper.Add(typeof(SQLiteConnection), new SqLiteDbSetting(), true);

		// Map the DbHelper
		DbHelperMapper.Add(typeof(SQLiteConnection), new SqLiteDbHelper(), true);

		// Map the Statement Builder
		StatementBuilderMapper.Add(typeof(SQLiteConnection), new SqLiteStatementBuilder(), true);

		// Set the flag
		Initialized = true;
	}
}
```

Basically, it is only registering necessary components in order for the library to work.

Please visit this [page](https://github.com/mikependon/RepoDb/blob/master/RepoDb.SqLite/RepoDb.SqLite/SqLiteBootstrap.cs) for the actual implementation.

> This class must be called only once by the library consumers.

--------

**Voila! You have completed this tutorial.**