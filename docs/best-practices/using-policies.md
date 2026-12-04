---
title: Using policies
weight: 2
---

Policies combine permissions with record ownership and business rules. A permission to edit articles need not mean permission to edit every other tenant's article.

`registrar.Ability(subjectOfUser, permission.Name("edit articles"))` returns a typed `auth.Ability[User]`. The subject callback maps the authenticated model to its morph alias, persisted key and guard. Call `auth.Authorize(r, ability)` in a request or `auth.AuthorizeFor(ctx, user, ability)` for an explicit user. The invocation context supplies the current team and authorization hooks.

Compose that ability with ownership, team membership and record state checks in ordinary Go functions. `User.Can` includes `Config.Before` overrides. `HasPermissionTo` inspects actual grants and deliberately bypasses those overrides. Choose the one matching the policy's purpose.
