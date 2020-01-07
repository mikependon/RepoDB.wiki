This page is still in-progress.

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

## Creating a folder structure

Within the solution, the structure of the folders must be organized based on the number of separable classes (class type based).

Please see below the list of the desired folders.

- **RepoDb.SqLite**

This top level folder of the actual source codes. 

- **RepoDb.SqLite.UnitTests**

	This top level folder of the actual *UnitTests* source codes.

- **RepoDb.SqLite.IntegrationTests**

	This top level folder of the actual *UnitTests* source codes.

> The mentioned folders above must be at the level where the *README* and *SLN* file is residing.

### Inside RepoDb.SqLite Folder

The folders must be targeted by class types.

- **DbHelpers**

	This will contain all the *IDbHelper* derived classes.

- **DbSettings**

	This will contain all the *IDbSetting* derived classes.

- **Resolvers**

	This will contain all the *IResolve<T1, ..., T7>* derived classes.

- **StatementBuilders**

	This will contain all the *IStatementBuilder* derived classes.

### Inside the RepoDb.SqLite.sln

The folder *RepoDb.SqLite.UnitTests* and *RepoDb.SqLite.IntegrationTests* must be manually created. All the *SLN* files and the contents related to the target tests must be placed into these folders.

> Please see the actual implementation of the [*SqLite*](https://github.com/mikependon/RepoDb/tree/master/RepoDb.SqLite) extension as reference implementation.

## Namespaces

The namespaces of the classes must be the following.

- All class that resides inside *DbHelpers* must be *RepoDb.DbHelpers*.
- All class that resides inside *DbSettings* must be *RepoDb.DbSettings*.
- All class that resides inside *Resolvers* must be *RepoDb.Resolvers*.
- All class that resides inside *StatementBuilders* must be *RepoDb.StatementBuilders*.

> They should not be prefixed with *RepoDb.SqLite.FolderName*.

## Creating a database setting

- Why we need a database setting?
- Explain the IDbSetting.
- Explain atleast one property.
- Make a SqLiteDbSetting class.
- Make a mapping.

## Creating a database helper

- Why we need a database helper?
- Explain the IDbHelper.
- Explain atleast one method.
- Make a SqLiteDbHelper class.
- Make a mapping.

## Creating the needed resolvers

- Where are we using the resolvers in the core implementation?
- Explain atleast one converter.
- Make a SqLiteTypeConverter class.
- Make a sample injection code.

## Creating a statement builder

- Why we need a statement builder?
- Explain the IStatementBuilder.
- Make a SqLiteStatementBuilder class.
- Make a mapping.

## Creating a library bootstrapper

- Why we need a bootstrapper?
- Make a SqLiteStatementBuilder class.
- Make a sample calls.

--------

**Voila! You have completed this tutorial.**