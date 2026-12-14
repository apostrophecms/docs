---
extends: '@apostrophecms/module'
---

# `@apostrophecms/cache`

**Alias:** `apos.cache`

<AposRefExtends :module="$frontmatter.extends" />

The `@apostrophecms/cache` module is a general-purpose cache implementation for improved performance in all areas where results can be retained and reused temporarily. Any number of namespaces can be used to separately maintain data. It is powered by a MongoDB collection.

## Methods

### `async set(namespace, key, value, lifetime)`
The `set()` method is asynchronous and should be called with an await to insure that any data is cached prior to trying to retrieve it. The method takes four parameters. The first, `namespace`, takes a string and is used to prevent collisions between keys when caching unrelated data. The `key` parameter takes a string and is the identifier that can be used to retrieve the item to be stored. The `value` parameter takes any JSON-friendly value and does not need to be stringified. The optional `lifetime` parameter takes the number of seconds for the value to exist as an integer. If set to zero or unspecified then there won't be an expiration time. However, the cache should not be used for primary storage as it could be cleared at any time, partially cleared to free space, et cetera.

#### Example

```javascript
…
const url = `http://api.weatherapi.com/v1/forecast.json?q=${zipCode}`;
// Check the cache for the data we want
let weatherData = await self.apos.cache.get('weatherApi', zipCode);
if (!weatherData) {
  // The data wasn't cached, so let's get it the hard way
  const response = await fetch(url, {options});
  weatherData = await response.json();
  // let's cache for an hour = 60 seconds * 60 minutes = 3600
  await self.apos.cache.set('weatherApi', zipCode, weatherData, 3600);
}
// Now we can use the data
…
```

### `async get(namespace, key)`
The `get()` method is asynchronous and should be called with await. It allows you to retrieve a value that was previously added to the database by the `set()` method. The retrieved value is specified by the same `namespace` string and `key` string used in the `set()` method. This method returns the cached value or `undefined` if the specified key does not exist in the specified namespace.

#### Example

```javascript
…
// Check the cache for the data we want
const url = `http://api.weatherapi.com/v1/forecast.json?q=${zipCode}`;
// Check the cache for the data we want
let weatherData = await self.apos.cache.get('weatherApi', zipCode);
if (!weatherData) {
  // The data wasn't cached, so let's get it the hard way
  const response = await fetch(url, {options});
  weatherData = await response.json();
  // let's cache for an hour = 60 seconds * 60 minutes = 3600
  await self.apos.cache.set('weatherApi', zipCode, weatherData, 3600);
}
// Now we can use the data
…
```

### `async clear(namespace)`
The `clear()` method is an asynchronous method and should be called with await. The method clears all keys that were set with the same `namespace` argument.

::: info
This method clears an entire namespace. To overwrite a single key's value, just call the `set()` method again.
:::

### `async delete(namespace, key)`
The `delete()` method is asynchronous and should be called with await. The method allows the removal of a single `key` from the specified `namespace`.

### `async incr(namespace, key, lifetime)`
The `incr()` method is asynchronous and should be called with await. It atomically adds 1 to the number cached under `key` in `namespace` and returns the result. If there is no such number, or it has expired, the count starts over at 1 and expires after the optional `lifetime`, in seconds. Incrementing an existing number does not change when it expires. Simultaneous calls are each counted, so this method is suitable for counting attempts against a limit, as the [login throttle](/reference/modules/login.md#throttle) does.

#### Example

```javascript
…
// Allow 10 requests per minute per IP address
const count = await self.apos.cache.incr('myRateLimit', req.ip, 60);
if (count > 10) {
  throw self.apos.error('forbidden');
}
…
```

::: info
Alternative cache implementations, such as [`@apostrophecms/cache-redis`](https://github.com/apostrophecms/apostrophe/tree/main/packages/cache-redis), should implement `incr()` as well. For one that does not, Apostrophe falls back to its `get()` and `set()` methods under a lock, which is slower and starts the lifetime over with each increment.
:::

## Module tasks

### `clear-cache <namespace(s)>`
This CLI task will clear all of the values in the supplied namespace(s).

Full command: `node app @apostrophecms/cache:clear-cache namespace1 namespace2`
