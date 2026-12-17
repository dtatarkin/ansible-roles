# Changelog

## Unreleased

- flux: the age identity for Flux's decryption Secret is found the way sops finds it:
  the inline `SOPS_AGE_KEY`, then `flux_sops_age_key_file` (now defaulting to
  `SOPS_AGE_KEY_FILE` when set), then the new `flux_sops_age_key_cmd` (default
  `SOPS_AGE_KEY_CMD`), so a controller that keeps no key file on disk can deploy Flux.
  A controller with none of them fails naming all three instead of on a missing file.
- cnpg: optional per-user `in_roles` in `cnpg_users`, empty by default, rendered as the
  managed role's `inRoles`. The operator then revokes any membership of the role that
  the list does not name. A user without it renders as before.

## 1.0.0

- Initial release
