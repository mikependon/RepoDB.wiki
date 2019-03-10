## List of Features (Units)
* Asynchronous Operations
* Caching
* Connection Persistency
* Expression Trees
* Field Mapping
* Inline Hints
* Multi-Resultset Query
* Operations (native ORM)
* Statement Building
* Tracing
* Transaction
* Type Mapping

## Trivia Question

Below are some of the trivia question about `RepoDb`. Consider this as a note when using the library.

#### When to call the `QueryGroup.Reset()`, `QueryField.Reset()` and `IEnumerable<QueryField>.ResetAll()` methods?

#### Why return `ActionResultExtractor<T>` when calling `Async` methods of `DbRepository` and `BaseRepository`?

#### Why always call the `ActionResultExtractor.Extract()`?

#### Why is `CountAsync` returns `Task<object>` instead of `Task<long>`?

#### Why avoid the `TypeMapper.ConversionType` = `ConversionType.Automatic` if necessary?

#### Why `RepoDb` knows the field-definitions of your class (in SQL Server)?

#### Why did the support to `Dynamic` object Expression-Trees has been stopped?

#### Why did the support to `Ignore` attribute and `Command` enumeration has been stopped?

#### Why are there no joins operation in `DbConnection`, `DbRepository` and `BaseRepository`?

#### The `BulkInsert` operation is DB-coupled, what is the future strategy?

#### Where is the `Recursive-Query` feature now?