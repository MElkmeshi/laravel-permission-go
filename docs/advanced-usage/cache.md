---
title: Cache
weight: 5
---

The PHP package caches permission definitions and loaded model relations. The Go package reads current database grants on each check, so no permission cache reset is needed after changing roles or permissions.

If your application caches authorization results, it is responsible for invalidating them. Include the user, guard and team in the cache key.
