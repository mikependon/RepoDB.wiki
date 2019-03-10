## List of Features
* AsyncOperations
* Caching
* ExpressionTrees
* FieldMapping
* InlineHints
* MultiQuery
* StatementBuilding
* Tracing
* Transaction
* TypeMapping

## Trivia

Below are some of the trivia about `RepoDb`. Consider this as a note when using the library.

### When to call the `QueryGroup.Reset()`, `QueryField.Reset()` and `IEnumerable<QueryField>.ResetAll()` methods?

### Why always call the `ActionResultExtractor.Extract()` when calling all the `DbRepository` and `BaseRepository` asynchronous methods?

### Why is `CountAsync` returns `Task<object>` instead of `Task<long>`?

### Why avoid the `TypeMapper.ConversionType = ConversionType.Automatic` if necessary?

### Why RepoDb knows the field-definitions of your class (in SQL Server)?