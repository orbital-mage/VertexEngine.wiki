# Caches

## Definition
<small>Namespace: [VertexEngine.Common.Resources](Resources)</small>

Provides an XML file cache for serializing and deserializing engine data such as compiled shader metadata.

`public static class Caches`

## Properties
|   |   |
| - | - |
| [ProjectName](Caches#projectname) | Gets or sets the project name used as the cache directory name. Set automatically from [[GameWindow]] title on load. |
| [CachePath](Caches#cachepath) | Gets the full path to the cache directory. |

## Methods
|   |   |
| - | - |
| [TryReadStructFromCache&lt;T&gt;(string key, out T value)](Caches#tryreadstructfromcachetstring-key-out-t-value) | Attempts to read a struct from the cache. |
| [TryReadClassFromCache&lt;T&gt;(string key, out T? value)](Caches#tryreadclassfromcachetstring-key-out-t-value) | Attempts to read a class from the cache. |
| [Exists(string key)](Caches#existsstring-key) | Returns whether a cache entry exists. |
| [WriteToCache&lt;T&gt;(string key, T value)](Caches#writetocachetstring-key-t-value) | Writes a value to the cache. |
| [ReadFromCache&lt;T&gt;(string key)](Caches#readfromcachetstring-key) | Reads a value from the cache. |

The cache directory defaults to `%AppData%/VertexEngine/{ProjectName}/Cache`.
