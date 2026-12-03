---
title: Direct permissions
weight: 3
---

Permissions can be assigned directly to a user. We recommend assigning permissions through roles where possible.

```go
func grantEditing(ctx context.Context, user *User) error {
    grants, err := permission.For(ctx, user)
    if err != nil {
        return err
    }
    return grants.GivePermissionTo(ctx, permission.Name("edit articles"))
}
```

Import `context` and `github.com/spatie/laravel-permission-go`. `User` is your saved application model. Use `grants.RevokePermissionTo(ctx, permission.Name("edit articles"))` to revoke a direct grant, or `grants.SyncPermissions(ctx, permission.Name("read articles"))` to replace direct grants. Return each operation's error to the caller.

`HasDirectPermission` inspects direct assignment only. `HasPermissionTo` includes permissions inherited through roles. Removing a direct permission does not remove the same permission inherited from a role.

`HasAnyPermission` and `HasAllPermissions` check combined grants and deny unknown permissions. `HasPermissionTo` returns `ErrNotFound` for an unknown exact permission, while `CheckPermissionTo` turns only that error into a denial. Database and cancellation errors always propagate.
