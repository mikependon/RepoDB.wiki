# RepoDb

***RepoDb*** is a *hybrid-ORM* library for .NET. It provides certain features of both micro-ORMs and macro-ORMs. It helps the developer to simplify the “switchover” of when to use the “basic” and “advance” operations during the development.

All [*operations*](https://github.com/mikependon/RepoDb#operations) were implemented as an extended methods of the *IDbConnection* object. Once you hold the opened-state of your database connection object, you can then do all the activities you would like to do with your database through those extended methods.

For full library documentation, please click [here](https://repodb.readthedocs.io/en/latest/).

## How is it differed from Micro-ORM and Macro-ORM?

*RepoDb* library is differed from the other *micro-ORMs* and *macro-ORMs* in many ways.

Below are some of the high-level differences.

### Usabilities and Benefits

- *Easy* installation, only takes few seconds.
- No controlled layer like *DbContext*, those make the developers *speed-up the usage* right after the installation.
- Calls to *Query* and *ExecuteQuery* method is just a *dot-notation* away. *This refers to how easy it is to switch from basic and advance operations.*
- Repository implementation becomes more *simpler* by leveraging the built-in repositories.
- Can work *without* the models; everything can be *dynamics*.
- Ease of pain when working with *large* data sets.
- *Transmission* of the data between the different RDBMS DB Providers will only take few lines of codes.

### Features and Capabilities

- The *second-layer cache* has been introduced; can be customized.
- The *tracing* has been introduced; can be customized.
- The support to *dynamics* is rich.
- The *batch-operations* were introduced; being executed through *packed-statements* and is *ACID*.
- The *bulk-operations* were embedded by reusing the existing ADO.NET implementation.
- The usage of *expression* is present in most operations.
- The *statement builder* can be customized, developers can create its own and override the default implementation.
- The *repositories* were introduced; can be leveraged for actual implementation.
- The *hints* were introduced for fetched-operations.
- The *asynchronous* operations are present in all operations.
- The equivalent *table-based* operations are present for most operations.

## Learnings

- [Getting started](https://github.com/mikependon/RepoDb/wiki/Getting-Started)
- [Implementing a Repository](https://github.com/mikependon/RepoDb/wiki/Implementing-a-Repository)
- [Working with Transactions](https://github.com/mikependon/RepoDb/wiki/Working-with-Transactions)
- [Expression Trees](https://github.com/mikependon/RepoDb/wiki/Expression-Trees)
- [Customizing a Cache](https://github.com/mikependon/RepoDb/wiki/Customizing-a-Cache)
- [Implementing a Trace](https://github.com/mikependon/RepoDb/wiki/Implementing-a-Trace)

## Practical Topics

- [Making the Repositories Dependency-Injectable](https://github.com/mikependon/RepoDb/wiki/Making-the-Repositories-Dependency-Injectable)
- [Extending the supports for specific DB Provider](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider)
- [Bulk-Operations vs Batch-Operations](https://github.com/mikependon/RepoDb/wiki/Batch-Operations-vs-Bulk-Operations)
- [Multiple Resultsets via QueryMultiple and ExecuteQueryMultiple](https://github.com/mikependon/RepoDb/wiki/Multiple-Resultsets-via-QueryMultiple-and-ExecuteQueryMultiple)
- [Advance Field and Type Mapping Implementations](https://github.com/mikependon/RepoDb/wiki/Advance-Field-and-Type-Mapping-Implementation)
- [The importance of Connection Persistency](https://github.com/mikependon/RepoDb/wiki/The-importance-of-Connection-Persistency)
- [Working with Enumerations](https://github.com/mikependon/RepoDb/wiki/Working-with-Enumerations)

## Links and Resources

- [GitHub Repository](https://github.com/mikependon/RepoDb) - the links towards the GitHub pages.

	- [RepoDb](https://github.com/mikependon/RepoDb/tree/master/RepoDb) - stopped!
	- [RepoDb.Core](https://github.com/mikependon/RepoDb/tree/master/RepoDb.Core)
	- [RepoDb.SqLite](https://github.com/mikependon/RepoDb/tree/master/RepoDb.SqLite)
	- [RepoDb.MySql](https://github.com/mikependon/RepoDb/tree/master/RepoDb.MySql)
	- [RepoDb.PostgreSql](https://github.com/mikependon/RepoDb/tree/master/RepoDb.PostgreSql)

- [Documentation](https://repodb.readthedocs.io/en/latest/) - mostly API usage from *ReadTheDocs*.

- [Nuget Package](https://www.nuget.org/packages/RepoDb) - the links towards the packages.

	- [RepoDb](https://www.nuget.org/packages/RepoDb)
	- [RepoDb.SqLite](https://www.nuget.org/packages/RepoDb.SqLite)
	- [RepoDb.MySql](https://www.nuget.org/packages/RepoDb.MySql)
	- [RepoDb.PostgreSql](https://www.nuget.org/packages/RepoDb.PostgreSql)

## Frequently Asked Questions

#### How is it differed from Dapper?

> Please visit our [RepoDb vs Dapper](https://github.com/mikependon/RepoDb/blob/master/RepoDb.Docs/RepoDb%20vs%20Dapper.md) page for further details.

#### Will you support IQueryable?

> *Maybe!* All operations are implemented as an extended methods of *IDbConnection* object and has not considered the *IQueryable* at the beginning. Introducing the support to *IQueryable* would require a *massive* amount of *Architectural* revisits and more *Unit Tests* and *Integration Tests* to write. We find it not practical to support this as of the moment. But, probably we will support this in the years ahead. The support to this could be a completely separate extension library. Stay tuned!

#### Will you support Join Operations?

> *Yes!* We will support this. Currently *(as of December 2019)*, the author is now starting gathering some inputs from the direct users and opening a poll survey from the communities through [this](https://github.com/mikependon/RepoDb/issues/355). We ask you to provide yours until this survey ends (for the next few months).

#### Which databases are/will you fully-supporting?

> We will be fully-supporting the *SqlServer*, *SqLite*, *MySql* and *PostgreSql* databases. We are still in a discussion whether to support the other RDBMS data providers.

#### How do we generate the models?

> *RepoDb* does not support models generation. You as a developer would create your own models. However, we are happy if anyone from the community could do this for us and make it as a *standard* tool models generator for *RepoDb*. Please do not hesitate to contact [us](https://repodb.readthedocs.io/en/latest/pages/contact.html) if you are interested.
