---
title: Views and authorization
weight: 7
---

Laravel Go does not use Blade directives. Pass an authorization result to your view or use a typed Laravel policy with its built-in template `can` function.

```go
func canEdit(ctx context.Context, user *User) (bool, error) {
	return permission.Can(ctx, user, permission.Name("edit articles"))
}
```

Use that boolean in the template or Inertia props. Hiding a button is not authorization. The endpoint must independently check the permission. Role-only presentation checks can use `HasRole`, but prefer permissions for actions.
