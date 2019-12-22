## Introduction

In this page, you will learn the following.

- [Creating a custom cache object]()
- [Understanding the cache operations]()
- [Injecting a custom cache in the Repository]()

## Before we begin

The programming language we will be using is *C#*. Please have at least *Visual Studio 2017* installed in your machine.

This topic is a bit advance, so we expect that you have already experienced using the *RepoDb* library.

We also expect that you already have created your own *Project/Solution* for this tutorial.

## What is Cache?

In general terms, a *Cache* is a component that stores an object (or its states) that is accessible for future used. The object that is being stored can be a result of *computational*, *operational*, *inputs/outputs* or *analytical* operations and calculations.

Usually, it is implemented as a *2nd-layer* data storage to provide fast accessibility to the requestor of the data. It is by design to prevent frequent access to the underlying data-store, thus helps provide maximum performance to the software.

In *RepoDb*, by default, the *Cache* is implemented as a storage in computer memory. By nature, it is simply a *dictionary* object that holds the *Key* that represents as the pointer to the actual *Data* in the cache storage. It is persisting the data in the cache storage for *180 minutes*. But, the user can manually set the time of the persistency.

## Creating a custom cache object

To create a custom *Cache* object, you must inherit from the interface *ICache*. This interface is the contract within the library to mark your class to become a *Cache* object.

After implementing the *ICache* interface, then you have to do the necessary method implementations for your to be able to manipulate your own caches.

Let say our target is to create a *FileCache*. In the regards, below are mostly the requirements:

- Filename - the key of the cache.
- Extension - the type of cache.
- Content - the actual object value saved as serialized file.
- Attributes - the creation or the expiration date.

For the actual implementation, you can follow the steps below.

### Create a FileCache class

- Add a new class in your *Project/Solution*.
- Implement the class as follows.
```csharp
public class FileCache : ICache
{
	public FileCache()
	{
		Location = $"{Environment.GetFolderPath(Environment.SpecialFolder.UserProfile)}\\LocalCache\\"
	}

	public string Location { get; }
}
```
- Then, implement the *ICache* methods below.
```csharp
void Add(string key,
	object value,
	int expiration = Constant.DefaultCacheItemExpirationInMinutes,
	bool throwException = true);

void Add(CacheItem item,
	bool throwException = true);

void Clear();

bool Contains(string key);

CacheItem Get(string key,
	bool throwException = true);

void Remove(string key,
	bool throwException = true);
```

**Definitions**:

- Add - adds a cache item value.
- Clear - clears the collection of the cache.
- Contains - checks whether the key is present in the collection.
- Get - gets an object from the cache collection.
- Remove - removes the item from the cache collection.

###

--------

**Voila! You have completed this tutorial.**

