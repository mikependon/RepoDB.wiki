## Introduction

In this page, you will learn the following.

- [Creating a custom cache object](https://github.com/mikependon/RepoDb/wiki/Customizing-a-Cache#Creating-a-custom-cache-object)
- [Implementing the cache operations](https://github.com/mikependon/RepoDb/wiki/Customizing-a-Cache#Implementing-the-cache-operations)
- [Injecting a custom cache in the Repository](https://github.com/mikependon/RepoDb/wiki/Customizing-a-Cache#Injecting-a-custom-cache-in-the-Repository)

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
		Extension = "repodbcache";
		Location = $"{Environment.GetFolderPath(Environment.SpecialFolder.UserProfile)}\\LocalCache\\"
	}

	public string Extension { get; }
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

### Method Definitions

- Add - adds a cache item value.
- Clear - clears the collection of the cache.
- Contains - checks whether the key is present in the collection.
- Get - gets an object from the cache collection.
- Remove - removes the item from the cache collection.

## Implementing the cache operations

As mentioned in the previous section definitions, each method defined must be implemented.

#### Pre-requisites

The following library and namespaces must be used.
- [System.IO](https://www.nuget.org/packages/System.IO/)
- [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/)

This method must be implemented as a helper-method. Please copy the code snippets below and paste it just after the *Location* property.

```
private string GetFileName(stirng key)
{
	return $"{Location}\\{key}.{Extension}";
}
```

### Add Method Implementation

In this method, the object must be serialized as a *JSON* object and must be saved as the content of the file. See the implementation below.

```csharp
public void Add(string key,
	object value,
	int expiration = Constant.DefaultCacheItemExpirationInMinutes,
	bool throwException = true)
{
	var item = new CacheItem
	(
		key,
		value,
		expiration
	);
	Add(item, throwException);
}

public void Add(CacheItem item,
	bool throwException = true)
{
	var filename = GetFileName(item.Key);
	if (File.Exists(filename))
	{
		if (throwException)
		{
			throw new IOException($"The '{filename}' has already exists.");
		}
		return;
	}
	var content = JsonConvert.SerializeObject(item);
	File.WriteAllText(filename, content);
}
```

### Clear Method Implementation

In this method, we will clear all the files in the cache location. See the implementation below.

```csharp
public void Clear()
{
	var files = Directory.GetFiles(Location);
	foreach (var file in files)
	{
		File.Delete(file);
	}
}
```

### Contains Method Implementation

In this method, we will return *True* if the *Key* has exists as file. See the implementation below.

```csharp
public bool Contains(string key)
{
	var filename = GetFileName(item.Key);
	return File.Exists(filename);
}
```

### Get Method Implementation

In this method, we will return the actual *CacheItem* object as a deserialized object from the file. See the implementation below.

```csharp
public CacheItem Get(string key,
	bool throwException = true)
{
	var filename = GetFileName(item.Key);
	if (!File.Exists(filename))
	{
		if (throwException)
		{
			throw new IOException($"The '{filename}' has already exists.");
		}
		return null;
	}
	var content = File.ReadAllText(filename);
	var item = JsonConvert.DeserializeObject<CacheItem>(content);
	return item;
}
```

### GetMethod Implementation

In this method, we will delete the actual file if present by *Key*. See the implementation below.

```csharp
public void Remove(string key,
	bool throwException = true)
{
	var filename = GetFileName(item.Key);
	if (!File.Exists(filename))
	{
		if (throwException)
		{
			throw new IOException($"The '{filename}' has already exists.");
		}
		return null;
	}
	File.Delete(filename);
}
```

At to this point, the class *FileCache* is now in shape to be used as a *Cache* object.

## Injecting a custom cache in the Repository

--------

**Voila! You have completed this tutorial.**

