# RepoDb

RepoDb is an ORM that bridge the gaps between micro-ORMs and macro-ORMs. It helps the developer to simplify the switch-over of when to use the “basic” and “advance” operations during the development.

Basically, all [operations](https://github.com/mikependon/RepoDb#operations) were implemented as an extended methods of the *IDbConnection* object. As long as the database connection is open, the developers can do all the activities towards the database.

For full library documentation, please click [here](https://repodb.readthedocs.io/en/latest/).

## How is it differed from Micro-ORM and Macro-ORM?

*RepoDb* library is differed from the other *micro-ORMs* and *macro-ORMs* in many ways.

<details>
<summary><b>What makes it different?</b></summary>

- **Usabilities and Benefits**

	- The installation is easy and fast! It can then be used right-away.
	- The layer like *DbContext* is eliminated, those make the developers *speed-up* the usability.
	- The calls to *Fluent* and *Raw-SQL* method is just a *dot* away.
	- The implementation of *Repository* becoming more *simpler* by leveraging the built-in repositories.
	- The support to dynamics is rich; can work *without* the models.
	- The processes to handle the *large datasets* is very-simple with *Batch* and *Bulk* operations.
	- The *round-trips* to the database is being minimized with *2nd-Layer cache*.
	- The *transmission* of the data from *different* RDBMS DB Providers only take few lines of codes.
	- The column *transformation* control can be customized with *Property Handlers*.

- **Features and Capabilities**

	- The *2nd-layer cache* has been introduced; can be customized.
	- The *tracing* has been introduced; can be customized.
	- The support to *dynamics* is rich.
	- The *batch-operations* were introduced; being executed through *packed-statements* and is *ACID*.
	- The *bulk-operations* were introduced and is leveraging the ADO.NET implementations.
	- The usage of *expression* is present in most operations.
	- The *statement builder* can be customized. The developers can override the default implementation.
	- The *repositories* were introduced; can be leveraged for actual implementation.
	- The *hints* were introduced to optimize the help query analyzers.
	- The *asynchronous* operations are present in all operations.
	- The equivalent *table-based* operations are present for most operations.

</details>

## Scenarios and Use Cases

Below are the important scenarios and use cases RepoDb is addressing.

<details>
<summary><b>We usually used a micro-ORM</b></summary>

- **To have more control on the low-level implementations.**

	The drawback to this is that, we usually write more codes just to implement a simple lower-level data access layers. Sometimes, it is cluttered across the solutions. RepoDb solves this through organized built-in repositories.

- **If the performance is a big factor.**
	
	The drawback to this is that, we are always required to write raw-SQLs. RepoDb solves this by having a *very-fast* and *efficient* fluent methods.

	RepoDb is the fastest ORM in the market (for both *fluents* and *raw-SQL* operations). It also provides what are the capabilities of micro-ORM.

</details>

<details>
<summary><b>We usually used a macro-ORM</b></summary>

- **If the feature is a big factor.**
	
	The drawbacks are:
	- It is difficult to setup in the beginning.
	- It is slow in performance.
	- It is inefficient in memory management.
	- It is is usually generate un-optimized SQLs.

	RepoDb has certain operations from the macro-ORMs, enough for the developers do do what they usually do with macro-ORMs (ie: *Fluent Calls*, *Batch Operations* and *Type-Field Mappings*). The performance and efficiency to these operations are identical to micro-ORMs.

	It can be used right-away after the installation.

	In addition, some special features were introduced (ie: *StatementBuilder*, *Bulk Operations*, *Trace*, *2nd-Layer Cache*) which are very useful in micro-development.

- **If we do not want to write more SQLs.**

	The drawback to this is that, fluent calls could not do all the scenarios the raw-SQLs can do. With this, the developer is force to do a raw-SQL execution. However, most Macro-ORMs are designed to process deep object-graphs and they are not optimize in lightweight operations.

	RepoDb provides a much more optimal raw-SQL operations. It is designed to extract a raw data from the database in a very efficient and fast manner.

</details>

## Naming

RepoDb stands as *Repository* + *Database*. The author has founded this name as the *initial* intention of the library is to address the common problems in the repository layer when using a micro-ORM.

**It was founded March 2018!**

The naming was challenged, it seems to be on the layer of No-SQL databases (ie: *MongoDB*, *RavenDB*, *LiteDB*, *CosmosDB*, *InfluxDB* and *MariaDB*), but, for us (or me as an author), it is really a cool name!

We have choosen *RepoDb* over:
- *Kwery* - a colloquial name of query.
- *Xedni* - an opposite direction of index.
- *GuavaORM* - it is just a cool name.
- *Apollo* - my favorite mythical GOD in Yu-gi-oh (Wing Dragon of Apollo).

## Learnings

- [Getting started](https://github.com/mikependon/RepoDb/wiki/Getting-Started)
- [Implementing a Repository](https://github.com/mikependon/RepoDb/wiki/Implementing-a-Repository)
- [Working with Transactions](https://github.com/mikependon/RepoDb/wiki/Working-with-Transactions)
- [Expression Trees](https://github.com/mikependon/RepoDb/wiki/Expression-Trees)
- [Customizing a Cache](https://github.com/mikependon/RepoDb/wiki/Customizing-a-Cache)
- [Implementing a Trace](https://github.com/mikependon/RepoDb/wiki/Implementing-a-Trace)
- [Creating a Property Handler](https://github.com/mikependon/RepoDb/wiki/Creating-a-Property-Handler)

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
	- [RepoDb.SqlServer](https://github.com/mikependon/RepoDb/tree/master/RepoDb.SqlServer)
	- [RepoDb.SqLite](https://github.com/mikependon/RepoDb/tree/master/RepoDb.SqLite)
	- [RepoDb.MySql](https://github.com/mikependon/RepoDb/tree/master/RepoDb.MySql)
	- [RepoDb.PostgreSql](https://github.com/mikependon/RepoDb/tree/master/RepoDb.PostgreSql)

- [Documentation](https://repodb.readthedocs.io/en/latest/) - mostly API usage from *ReadTheDocs*.

- [Nuget Package](https://www.nuget.org/packages/RepoDb) - the links towards the packages.

	- [RepoDb](https://www.nuget.org/packages/RepoDb)
	- [RepoDb.SqlServer](https://www.nuget.org/packages/RepoDb.SqlServer)
	- [RepoDb.SqLite](https://www.nuget.org/packages/RepoDb.SqLite)
	- [RepoDb.MySql](https://www.nuget.org/packages/RepoDb.MySql)
	- [RepoDb.PostgreSql](https://www.nuget.org/packages/RepoDb.PostgreSql)

## Frequently Asked Questions

- How is it differed from Dapper?

	Please visit our [RepoDb vs Dapper](https://github.com/mikependon/RepoDb/blob/master/RepoDb.Docs/RepoDb%20vs%20Dapper.md) page for further details.

- Will you support IQueryable?

	*Maybe!* All operations are implemented as an extended methods of *IDbConnection* object and has not considered the *IQueryable* at the beginning. We find it not practical to support this as of the moment. But, probably we will support this in the years ahead.

- Will you support Join Operations?

	*Yes!* We will support this. This is coming soon. Stay tuned!

- Which databases are/will you fully-supporting?

	We will be fully-supporting the *SqlServer*, *SqLite*, *MySql* and *PostgreSql* databases. We are still in a discussion whether to support the other RDBMS data providers.

- How do we generate the models?

	*RepoDb* does not support models generation. You as a developer would create your own models. However, we are happy if anyone from the community could do this for us and make it as a *standard* tool models generator for *RepoDb*. Please do not hesitate to contact [us](https://repodb.readthedocs.io/en/latest/pages/contact.html) if you are interested.

