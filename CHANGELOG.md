# Changelog

## Unreleased

- woodpecker: `woodpecker_extra_environment`, a mapping of extra variables for the
  server's `WOODPECKER_ENVIRONMENT`, which every pipeline sees. Its entries are appended
  after the Flux webhook pair as `,NAME:value`; names and values must contain neither
  `,` nor `:`. It defaults to `{}`, which renders the variable as before.
- woodpecker: the play waits for the new server revision before it starts the agent.
  When the HelmChart manifest changes, it waits for the helm controller to replace the
  previous run's Helm install job, by its UID, before waiting for the job to complete,
  and then for `woodpecker-server` to have every replica ready on its update revision.
  Before, the wait passed on the previous run's completed job and the old, still-ready
  pod while the new server was still migrating. The readiness wait is now
  `woodpecker_server_ready_timeout` (default 600 s, was a fixed 120 s), and the wait for
  the new job `woodpecker_helm_job_start_timeout` (default 300 s). Check mode skips the
  waits.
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
