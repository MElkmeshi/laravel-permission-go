---
title: Cache
weight: 5
---

The PHP package caches permission definitions and loaded model relations. The Go package reads current database grants on each check, so no permission cache reset is needed after changing roles or permissions.

If your application caches authorization results, it is responsible for invalidating them. Include the user, guard and team in the cache key.

## Sharing tables with a PHP application

A PHP application using spatie/laravel-permission on the same tables caches all permissions with their roles under `spatie.permission.cache` for 24 hours by default. When the Go application changes roles, permissions or assignments, that copy goes stale. `ForgetCachedPermissions` runs a function after every such change commits, at the points where PHP calls `forgetCachedPermissions`.

`ForgetPHPCache` forgets `PHPCacheKey` in the default cache store. It reaches the PHP cache when both applications use the same store and `CACHE_PREFIX`, such as the `database` store on the shared database:

```go
permission.New(permission.ForgetCachedPermissions(permission.ForgetPHPCache))
```

When the stores differ, for example a Redis cache whose PHP key carries the Redis connection prefix, pass a function that deletes PHP's actual key.

Creating or deleting a role or permission outside a transaction returns any cache error after the write succeeds. Assignment methods always use transactions. For transactional writes, Laravel reports callback failures as `*db.AfterCommitError` and the transaction returns `nil`, because the change is already durable. Rolled-back changes do not invalidate the cache.
