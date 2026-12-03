---
title: Introduction
weight: 1
---

This package allows you to manage user permissions and roles in a database.

Think of a `Permission` as a specific ability your app checks for, such as `edit articles`. Think of a `Role` as a named group of permissions that can be assigned to users or other models.

Once installed, bind permissions to your saved user model. This function assigns an existing role:

```go
func assignWriter(ctx context.Context, user *User) error {
    return permission.AssignRole(ctx, user, permission.Name("writer"))
}
```

Import `context` and `github.com/spatie/laravel-permission-go`. `User` is your application's model type. See [basic usage](basic-usage/basic-usage.md) to create roles and give them permissions.

Every guard has its own set of permissions and roles. Read about [multiple guards](basic-usage/multiple-guards.md).

Use `permission.Can(ctx, user, permission.Name("edit articles"))` or a typed Laravel policy to authorize a request. `HasRole`, `HasPermissionTo` and `CheckPermissionTo` also take a saved model directly. Use `HasPermissionTo` to inspect stored grants without a super-admin override. Keep `For` for explicit guards, reusable grants and custom registrars. Start with [installation](installation-laravel.md) and [basic usage](basic-usage/basic-usage.md).
