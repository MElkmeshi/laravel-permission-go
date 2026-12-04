---
title: Upgrading
weight: 6
---

## Upgrading to v0.1.3

This version requires Laravel Go v0.2.0 or newer. Remove the context argument when creating `registrar.Ability`. Pass the current context to `auth.AuthorizeFor(ctx, user, ability)` or invoke the ability as `ability(ctx, user)`. Permission checks now use the invocation context rather than capturing one when the ability is created.

## From PHP

This is an independent Go module. Do not point it at existing PHP tables without reviewing and migrating their schema. Team IDs use the empty string for global scope instead of SQL `NULL`. Assignment tables store string model IDs and an explicit guard namespace. Default grant primary keys remain auto-incrementing integers.

Names use `permission.Name("42")`. Primary keys use `permission.ID(42)`. `FromModel` retains the expected model kind and guard and reloads the record, so stale or wrong-kind model values cannot silently grant access.

Use the following Go APIs in place of PHP's runtime features:

- `WithModels` supplies actual custom ORM types, factories and queries instead of configured class names or Eloquent inheritance.
- `WithTeam` and `Config.TeamResolver` replace process-global team state.
- `Can`, `Config.Before` and typed `Ability` policies replace automatic global Gate registration.
- Middleware accepts an authenticated subject resolver instead of looking up a named session guard itself. Passport clients need an application-provided token resolver.
- Views receive authorization results or policy functions, not Blade directives. No authorization UI is included.
- Every check reads current database state. PHP cache stores, cache reset commands, Octane listeners and model relation cache invalidation do not apply.
- Built-in commands create permissions, create roles with permissions and show role grants. Assignment commands belong in the application, where the actual user model can be loaded and validated. There is no `setup-teams` generator because team columns already exist.
- Use `AssignRole`, `HasRole`, `HasPermissionTo`, `CheckPermissionTo` and `Can` with your saved user model. Use `For` for an explicit guard or reusable grants.
- Query scopes inspect stored grants. They do not expand wildcard patterns or authorization hooks.

## Module versions

The first release is `v0.1.0`. Later releases advance only the patch number, including breaking changes. Read the changelog before updating. The documentation alias `v1` is not a Go module major version.
