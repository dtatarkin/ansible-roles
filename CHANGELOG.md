# Changelog

## Unreleased

- cnpg: optional per-user `in_roles` in `cnpg_users`, empty by default, rendered as the
  managed role's `inRoles`. The operator then revokes any membership of the role that
  the list does not name. A user without it renders as before.

## 1.0.0

- Initial release
