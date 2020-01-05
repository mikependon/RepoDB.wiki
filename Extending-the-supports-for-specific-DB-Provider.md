This page is still in-progress.

## Introduction

In this page, we will show you on how to extend *RepoDb* to support specific RDBMS DB Provider.

We will cover the following activities.

- [Creating a database setting](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-a-database-setting)
- [Creating a database helper](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-a-database-helper)
- [Creating the needed resolvers](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-the-needed-resolvers)
- [Creating a statement builder](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-a-statement-builder)
- [Creating a library bootstrapper](https://github.com/mikependon/RepoDb/wiki/Extending-the-supports-for-specific-DB-Provider#creating-a-library-bootstrapper)

## Before we begin

The programming language we will be using is *C#* and the database would be *SqLite*.

> We will aim to create a *SqLite* extended library. As of writing this, the official *SqLite* library is now available for [download](https://www.nuget.org/packages/RepoDb.SqLite/).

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