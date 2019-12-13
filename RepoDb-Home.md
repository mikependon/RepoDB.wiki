## What is RepoDb

RepoDb is a hybrid-ORM library for .NET. It provide certain features of both micro-ORMs and macro-ORMs. It helps the developer to simplify the “switchover” of when to use the “basic” and “advance” operations during the development.

### Differentiation Diagram

Below is the high-level diagram that shows how RepoDb differs from micro-ORMs and macro-ORMs.

TODO: Create a diagram and show it here.

### What is special with RepoDb

RepoDb has its own compiler and helper cache-objects that helps itself to become more performant and efficient. Through its own compiler, RepoDb is able to transform the actual raw data into a C# class object (vice versa) in a very fast manner. Through its helper cache-objects, RepoDb is able to reuse all "already-executed" and "already-extracted" contexts and objects that helps itself manage the consumption of the computer memory.