## Trivia
* When to call the `QueryGroup.Reset()`, `QueryField.Reset()` and `IEnumerable<QueryField>.ResetAll()` methods?
* Why always call the `ActionResultExtractor.Extract()` when calling all the `DbRepository` and `BaseRepository` asynchronous methods?
* Why is `CountAsync` returns `Task<object>` instead of `Task<long>`?
* Why avoid the `TypeMapper.ConversionType = ConversionType.Automatic` if necessary?
