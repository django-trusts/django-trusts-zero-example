# Migration record (django-trusts-example)

This record covers **example application** API and method behavior changes
while modernizing the demo for django-trusts `1.0.0.dev0`
(`5bd2a585d3806571f95bebf89c2852cac3649d25`).

**The django-trusts library API and method signatures are unchanged.** There
is no companion core PR and no update to django-trusts `migrates.md`.
Authorization decisions still go through `TrustModelBackend` / Trusts tables.

## No change to these Trusts call sites

- `User.has_perm` / `User.has_perms` via `trusts.backends.TrustModelBackend`
- `trusts.decorators.permission_required`, `P`, `K`
- `Trust.objects.get_or_create_settlor_default`, `get_root`, `filter_by_content`,
  `filter_by_user_perm`
- `Content` subclassing, `Meta.roles`, `create_trust_root`,
  `update_roles_permissions`
- `TrustUserPermission` and `Trust.groups` as the grant store

## Changes (example only)

### 1. `readable_projects` / `editable_projects` deny inactive users

| | |
| --- | --- |
| Previous | Helpers skipped anonymous users only. An inactive user with trustee or group rows still appeared in the list QuerySet while `User.has_perm` returned `False`. |
| New | `projects.query.projects_with_perm` returns `Project.objects.none()` when the principal is missing, anonymous, unauthenticated, or `is_active` is false. |
| Replacement | Same function names. Callers do not change. |
| Affected | `project_list` (`can_edit_ids` and the page QuerySet). Tests that compare list membership to `has_perm`. |
| Authorization | List and direct-object deny now agree for inactive users. Superuser short-circuit on `has_perm` is unchanged Django behavior and is not treated as Trusts validation. |

Migration-bot checklist:

- [ ] Find `readable_projects` / `editable_projects` / `projects_with_perm` uses.
- [ ] Do not add a Python `has_perm` loop to “fix” inactive users; keep the empty QuerySet.
- [ ] Re-run list-vs-direct agreement tests with an inactive seeded user.

### 2. Project create is atomic and slug collisions are resolved

| | |
| --- | --- |
| Previous | `project_create` saved a `Trust`, then a `Project` with `slugify(title)`. Duplicate or normalizing titles raised `IntegrityError` (HTTP 500) and left an orphan trust. |
| New | `projects.create.create_owned_project` allocates a free slug (`title-2`, …), then creates trust + project + owner `TrustUserPermission` rows in `transaction.atomic`. Empty slugs (`slugify(title) == ""`) are rejected on `ProjectForm.clean_title`. Residual `IntegrityError` becomes a form error and rolls back. |
| Replacement | Views call `create_owned_project` instead of inline `Trust.save` / `Project.save` / `grant_user`. |
| Affected | `project_create`, any script that copied the old create sequence. Trust titles stay `project:{slug}` (fits `Trust.title` max_length=40). |
| Authorization | Owner still receives `read_project` and `change_project` trustee rows. Failed creates grant nothing. |

Migration-bot checklist:

- [ ] Replace ad-hoc trust-then-project saves with `create_owned_project` (or equivalent atomic block).
- [ ] Stop assuming `slugify(title)` is unique.
- [ ] Verify a colliding POST does not increase `Trust` count without a `Project`.

### 3. `public-readers` is a system-maintained audience

| | |
| --- | --- |
| Previous | Seed enrolled only the four demo users. `create_user` after seed had no group row, so public projects were invisible. A later `post_save` hook enrolled new users, but ModelForm / admin `save_m2m()` runs after `post_save` and a `groups=[]` (or groups widget that omits the group) cleared the membership. |
| New | Every `auth.User` is kept in `public-readers` (which holds `read_project`). Enrollment: `post_save` on create; `m2m_changed` on `User.groups.through` after `post_remove` / `post_clear` (both directions); `UserAdmin.save_related`; `sync_public_readers()` at seed / backfill. The admin groups picker hides `public-readers`. Permission to see a public project is still `has_perm('projects.read_project', obj)` via that group attached to the project's trust. |
| Replacement | Do not test public read by checking a hard-coded demo-user list. Do not drop `public-readers` in application code expecting it to stay gone. |
| Affected | `seed_demo`, user create/edit forms, Django admin user and group M2M, `readable_projects` JOIN on `trust__groups`. |
| Authorization | Public visibility remains a Trusts group grant, not a Python predicate. Users created or edited without selecting the group still receive it. Removing a user from `public-readers` is restored. `seed_demo` is not required to repair routine user create/edit. |

Migration-bot checklist:

- [ ] Confirm `projects.signals` is imported from `ProjectsConfig.ready`.
- [ ] Confirm custom `UserAdmin` is registered (default `UserAdmin` unregistered).
- [ ] Create a user with `modelform_factory(..., fields=('username','groups'))` and `groups=[]`; assert `has_perm` on a public project.
- [ ] Repeat as a subsequent edit of that user with `groups=[]`.
- [ ] Create/edit via `UserAdmin.save_related` without selecting `public-readers`.
- [ ] Do not add an in-Python public-read bypass to list or detail views.

### 4. `CSRF_TRUSTED_ORIGINS` is env-only (no private hostname default)

| | |
| --- | --- |
| Previous | `example/settings.py` defaulted `CSRF_TRUSTED_ORIGINS` to a private Dokku hostname when the env var was unset. HTTPS login and other unsafe POSTs on that host worked without operator config. |
| New | Parse `CSRF_TRUSTED_ORIGINS` from the environment when set; otherwise `[]`. Private hostnames are not a source default. |
| Replacement | Set the env var on each HTTPS deploy (`dokku config:set your-app CSRF_TRUSTED_ORIGINS=https://your-app.example.com`). Local HTTP `runserver` needs no origin list. |
| Affected | `example/settings.py`; Dokku/HTTPS deploys; Django login and other unsafe-method POSTs. |
| Authorization | Unchanged. Trusts `has_perm` / backends are not involved. This is CSRF origin checking only. |

Existing HTTPS deployments that relied on the old default must set `CSRF_TRUSTED_ORIGINS` to their public origin **before** deploying this revision. Do **not** put private hostnames in source defaults.

Migration-bot checklist:

- [ ] Confirm `example/settings.py` has no hard-coded CSRF hostname default.
- [ ] Set and verify `CSRF_TRUSTED_ORIGINS` via `dokku config` (or equivalent) **before** deploying this revision.
- [ ] After deploy, confirm an HTTPS login POST succeeds.
- [ ] Do not put private hostnames in source defaults.

## Migration-bot summary

- [ ] Keep `AUTHENTICATION_BACKENDS` as `trusts.backends.TrustModelBackend`.
- [ ] Apply the four example checklists above.
- [ ] Set and verify `CSRF_TRUSTED_ORIGINS` via `dokku config` (or equivalent) before deploying this revision; then confirm an HTTPS login POST succeeds. Do not put private hostnames in source defaults.
- [ ] `python manage.py test projects`
- [ ] `python manage.py migrate --noinput && python manage.py seed_demo`
- [ ] Do not edit django-trusts `migrates.md` for these example-only changes.

# Per-Trust group rights in project settings (issue #5)

This record covers the example app after django-trusts **#23 / PR #24**
(`b5d5ae18e1fbe4901d0350a82a2aab1dcac92a20`). Core `migrates.md` on that
revision is the library contract. This file records **example** old/new
behavior only.

Authorization still goes through `TrustModelBackend` / Trusts tables. Group
access is now the fail-closed intersection:

```
effective = member ∧ TrustGroup(trust, group) ∧ local TrustGroup.permissions
            ∧ global Group.permissions (roles are ceiling only)
```

## Pin

| | |
| --- | --- |
| Previous | `django-trusts` at `5bd2a585d3806571f95bebf89c2852cac3649d25` (post-#19). |
| New | `django-trusts` at `b5d5ae18e1fbe4901d0350a82a2aab1dcac92a20` (PR #24 merge on master). |
| Replacement | Same git URL, new SHA in `requirements.txt` / `pyproject.toml`. |
| Affected | `migrate` applies `trusts.0002_trustgroup`. Existing `Trust.groups` rows become `TrustGroup` associations with **empty** local grants. |
| Authorization | Association without local tuples grants nothing until `seed_demo` (or an operator) writes `TrustGroupPermission` rows. Do **not** run `grandfather_trust_group_permissions` unless you deliberately want former implicit group access. |

## Changes (example)

### 5. List filter uses core `permitted()` (TrustGroup intersection)

| | |
| --- | --- |
| Previous | `projects.query.projects_with_perm` JOINed `trust__groups__permissions` and `trust__groups__roles__permissions`. That treated the global ceiling (and role) as a Trust grant. |
| New | `Project.objects.permitted(codename, user)` via `trusts.query.trust_grant_q`. Group-derived rows require the local/global intersection on the same TrustGroup. Inactive/anonymous still yield an empty QuerySet. Pagination still wraps that QuerySet. |
| Replacement | Same helper names: `readable_projects` / `editable_projects`. |
| Affected | Project list, `can_edit_ids`, MySQL smoke titles. |
| Authorization | List membership and `has_perm` / direct 403 agree on the supported relational paths, including fail-closed partial group setup. |

Migration-bot checklist:

- [ ] Do not restore a Python `has_perm` loop or a JOIN that omits `TrustGroup.permissions`.
- [ ] Paginate `readable_projects(user)`, never `Project.objects.all()`.
- [ ] Re-run list-vs-direct tests after the Trusts pin bump.

### 6. Public visibility associates **and** enables local read

| | |
| --- | --- |
| Previous | `set_public` called `trust.groups.add(public-readers)`. With implicit group grants that was enough. |
| New | `trust.grant_group_permission(public-readers, read_project)` (associates + local read). Detach still `groups.remove`. `Group.permissions` on public-readers remains the global ceiling (`read_project` only). |
| Replacement | Same `set_public` / visibility form. Help text states association alone does not grant access. `is_public()` is the effective intersection (association + local read + ceiling), not association-only. |
| Affected | Public Changelog seed, visibility POST, users created after seed. |
| Authorization | A public-readers association with an empty local set grants nothing **and** `is_public()` is false (the page shows private, not public + “grants nothing”). Seed and the visibility form always write the local read tuple when making public. |

Migration-bot checklist:

- [ ] After migrate, confirm public projects have a `TrustGroupPermission` for `read_project`.
- [ ] Do not treat `trust.groups.add(public-readers)` as a grant.
- [ ] Do not treat association-only as `is_public()` / a public badge.

### 7. Project settings distinguish association, local rights, and ceiling

| | |
| --- | --- |
| Previous | No team UI. Organization access was `Trust.groups.add(acme-staff)` plus the `reader` role (implicit grant). |
| New | Settings show (1) associated teams, (2) local TrustGroup checkboxes limited to grantable permissions **inside the group's global ceiling**, (3) the ceiling (and contributing roles) as read-only. Copy states that local rights belong to **this project's Trust** and apply to every project on it. Associate POSTs `associate_group_with_trust` with no permissions. Local POSTs `set_trust_group_permissions`. Unknown / cross-project IDs and permissions outside the ceiling raise `AuthorizationDenied` and **do not mutate**. Public-readers stays on the visibility form. |
| Replacement | New routes: `project-associate-team`, `project-disassociate-team`, `project-team-permissions`. |
| Affected | Project detail template; change-gated POSTs. Read-only users see the table and get 403 on mutate URLs. |
| Authorization | Partial setup (associated, no local rights) displays “grants nothing” and `has_perm` is false. Removing a ceiling permission revokes it on every Trust that still has a local tuple, even if it remains selected locally. Removing a local permission affects that **Trust** (every project using it), not other Trusts. |

Migration-bot checklist:

- [ ] Gate team POSTs on `projects.change_project` (decorator **and** the authorization helpers).
- [ ] Catch `AuthorizationDenied`; do not write TrustGroup rows after a rejected submit.
- [ ] Only render ceiling-subset checkboxes; still reject extra submitted codes/PKs server-side.
- [ ] Do not call `refuse_group_permission_write` / write `Group.permissions` from project forms.

### 8. Seed: explicit local grants; same team, different projects

| | |
| --- | --- |
| Previous | `acme-staff` + `reader` role on `org:acme`. Carol read Acme Handbook implicitly. Four Alice-owned demo projects. |
| New | `acme-staff` uses the **editor** role as the global ceiling (read + change). Acme Handbook and **Acme Appendix** share `org:acme` with local **read** only (Trust-scoped). New **Acme Playbook** (own Trust) gets local **read and change**. `seed_demo` writes those `TrustGroupPermission` rows; it does not run `grandfather_trust_group_permissions`. |
| Replacement | Same command: `python manage.py seed_demo`. Idempotent. |
| Affected | Carol's list (Appendix + Handbook + Playbook + public Changelog). Alice's list includes Appendix and Playbook. README demo table. |
| Authorization | Existing seeded users keep their intended access after the pin bump **because seed writes local tuples**. A migrate without re-seed would leave public-readers / acme-staff associated and grant nothing. Local rights on `org:acme` apply to Handbook and Appendix together. |

Migration-bot checklist:

- [ ] `migrate` then `seed_demo` (not grandfather) for this demo.
- [ ] Confirm carol: `change` on Playbook, `read` only on Handbook **and** Appendix (shared Trust).
- [ ] Confirm dave still reads Public Changelog and not private notes.

## Deployment / migration checklist (example)

Do **not** Dokku-deploy this revision until the example PR is reviewed.

- [ ] Install Trusts at `b5d5ae18e1fbe4901d0350a82a2aab1dcac92a20`.
- [ ] `python manage.py migrate --noinput` (applies `trusts.0002_trustgroup`).
- [ ] Expect existing group associations to grant **nothing** until local tuples exist.
- [ ] Do **not** run `grandfather_trust_group_permissions` for this demo.
- [ ] `python manage.py seed_demo` so public-readers and acme-staff get explicit local grants.
- [ ] `python manage.py test projects`
- [ ] Keep `AUTHENTICATION_BACKENDS` as `trusts.backends.TrustModelBackend`.
- [ ] Set `CSRF_TRUSTED_ORIGINS` on HTTPS deploys (unchanged; still no private hostname defaults).
- [ ] When an operator later deploys: migrate, seed once if the database is new; on an already-seeded Dokku app, re-run `seed_demo` so local TrustGroup rows exist (the command is idempotent). Do not put `seed_demo` on every release.

# Pin django-trusts through #28 Expr + #29 system checks

This record covers the example app after django-trusts **#28 / PR #28**
(queryable V1 `Expr` conditions) and **#29 / PR #30** (Django system
checks). The pin is master HEAD
`8916a760fbe849170e88e3969723b317d0360cd1`. Core `migrates.md` on that
revision is the library contract. This file records **example** old/new
behavior only.

Authorization still goes through `TrustModelBackend` / Trusts tables.
Group access remains the fail-closed TrustGroup intersection from #23.
No new Trusts schema migration is required beyond `trusts.0002_trustgroup`
(already applied on the previous pin).

## Pin

| | |
| --- | --- |
| Previous | `django-trusts` at `b5d5ae18e1fbe4901d0350a82a2aab1dcac92a20` (PR #24 merge; TrustGroup only). |
| New | `django-trusts` at `8916a760fbe849170e88e3969723b317d0360cd1` (PR #30 merge on master: #29 system checks, includes #28 `Expr` registration). |
| Replacement | Same git URL, new SHA in `requirements.txt` / `pyproject.toml`. |
| Affected | `manage.py check` now reports `trusts.E001` (invalid `Expr`) and `trusts.E002` (callable conditions unless the legacy flag is on). Trust `:own` is an `Expr` (`u == o.settlor`), not a lambda. |
| Authorization | Unchanged for this demo. Project list / visibility / teams stay trustee and TrustGroup rows. The example does not register a Project condition and does not set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS`. |

## Changes (example)

### 9. No Project condition registration; do not enable the callable escape hatch

| | |
| --- | --- |
| Previous | Trust `:own` was documented as a Python lambda. The example never registered a Project condition. Public read was (and is) a group grant. |
| New | Trust `:own` is a queryable `Expr` in core. Project still has no `permission_conditions`. Settings do **not** set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS` (default False). CI runs `python manage.py check` and fails on `trusts.E001` / `trusts.E002`. |
| Replacement | If a future Project condition is V1-shaped, register `u, p, o = condition_refs()` plus an `Expr` via `Meta.permission_conditions` or `Content.register_permission_condition`. Do not keep a lambda and flip the escape hatch. |
| Affected | Docs, CI `check` step, pin comments. Seed, TrustGroup UI, and list SQL are unchanged. |
| Authorization | Same grants as the TrustGroup pin. Callable leftover registrations would fail closed (`trusts.E002`) rather than run. |

Migration-bot checklist:

- [ ] Confirm `requirements.txt` / `pyproject.toml` pin the SHA, not `master`.
- [ ] Confirm `example/settings.py` does not set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS`.
- [ ] Confirm `Project` has no callable `permission_conditions`.
- [ ] `python manage.py check` with no `SILENCED_SYSTEM_CHECKS` for `trusts.E001` / `trusts.E002`.
- [ ] `python manage.py test projects`
- [ ] Re-run `seed_demo` only if the database is new or TrustGroup local rows are missing.

## Deployment / migration checklist (example)

Do **not** Dokku-deploy this revision until the example PR is reviewed.
After merge, a redeploy can follow (no new Trusts schema).

- [ ] Install Trusts at `8916a760fbe849170e88e3969723b317d0360cd1`.
- [ ] `python manage.py check` (must be clean of `trusts.E001` / `trusts.E002`).
- [ ] `python manage.py migrate --noinput` (no new Trusts migration expected).
- [ ] `python manage.py seed_demo` only if the database is new or local TrustGroup rows are missing.
- [ ] `python manage.py test projects`
- [ ] Keep `AUTHENTICATION_BACKENDS` as `trusts.backends.TrustModelBackend`.
- [ ] Do not set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS` for this demo.
- [ ] Set `CSRF_TRUSTED_ORIGINS` on HTTPS deploys (unchanged; still no private hostname defaults).

# Move Alice/Bob onto django-trusts-zero (issue #10)

This record covers the example app after the core/Zero split.
Authorization data and seeded identities stay the same. Public imports
and writer conveniences change. Core stays schema-neutral.

## Pin

| | |
| --- | --- |
| Previous | `django-trusts` at `8916a760fbe849170e88e3969723b317d0360cd1` (pre-split monolithic app). |
| New | `django-trusts-zero` at `809d7c1c7dcc145d5b6ee7124e0419fdeb6b8034` (PR #20 merge) depending on `django-trusts` at `7aedf92720fbfe5db838754f15b24706ac8f512f` (PR #121 merge, `1.0.0.dev3`). |
| Replacement | Both git URLs + SHAs in `requirements.txt` / `pyproject.toml`. Do not pin `8916a76`. Unpinned `django-trusts` resolves to PyPI 0.10.x. |
| Affected | `INSTALLED_APPS`, `AUTHENTICATION_BACKENDS`, concrete imports, trustee/group writes, `projects` migration bases, CI install step. |
| Authorization | Unchanged seeded allow/deny. Object checks, filtered listings, and filter-before-pagination stay on the same tables. |

## Changes (example)

### 10. Settings and imports are Zero-owned

| | |
| --- | --- |
| Previous | `INSTALLED_APPS = ['trusts', …]`. `AUTHENTICATION_BACKENDS = ['trusts.backends.TrustModelBackend']`. Models and authorization helpers imported from `trusts.models` / `trusts.authorization`. |
| New | `INSTALLED_APPS` lists `trusts.zero.apps.ZeroConfig` only (no bare `'trusts'`). Backend is `trusts.zero.backends.TrustModelBackend`. Concrete imports are `trusts.zero.models`, `trusts.zero.authorization`, `trusts.zero.policy`. View guards stay on core `trusts.decorators`. `ProjectsConfig.ready()` calls `register_zero_content` for `Project` (Zero registers Trust-as-content only). |
| Replacement | Same settings names; new paths. `projects/migrations/0001_initial.py` bases on `trusts.zero.models.ReadonlyFieldsMixin`. Loader keys stay `trusts.0001_initial` / `trusts.0002_trustgroup`. |
| Affected | `example/settings.py`, every `from trusts.models` / `from trusts.authorization` call site, CI. |
| Authorization | Same `has_perm` / `permitted` decisions once Project is registered. Missing `register_zero_content` would fail closed (empty lists / deny). |

Migration-bot checklist:

- [ ] Confirm `INSTALLED_APPS` has `trusts.zero.apps.ZeroConfig` and not `'trusts'`.
- [ ] Confirm `AUTHENTICATION_BACKENDS` has `trusts.zero.backends.TrustModelBackend` and not `trusts.backends.TrustModelBackend`.
- [ ] Confirm `Project` subclasses `trusts.zero.models.Content`.
- [ ] Confirm `ProjectsConfig.ready()` donates Project via `register_zero_content`.
- [ ] Confirm team POSTs still import `AuthorizationDenied` / associate / set / disassociate from `trusts.zero.authorization`.

### 11. Convenience writers are explicit ORM rows

| | |
| --- | --- |
| Previous | `Content.grant` / `revoke`, `Trust.grant_group_permission`. |
| New | `TrustUserPermission.objects.get_or_create` / `.filter(…).delete()`. Public and local team rights use `TrustGroup.objects.get_or_create` plus `TrustGroupPermission.objects.get_or_create`. Detach still `trust.groups.remove`. Do not restore the convenience methods on core or Zero. |
| Replacement | Same helper names in `projects.grants`: `grant_user`, `revoke_user`, `set_public`, `grant_local_group_permission`. |
| Affected | Seed, create-owned-project, visibility POST, trustee grant/revoke. |
| Authorization | Same trustee and TrustGroup intersection. `TrustGroupPermission.clean` still rejects local grants outside the ceiling. |

Migration-bot checklist:

- [ ] Search for `.grant(`, `.revoke(`, `grant_group_permission`. Replace with the ORM writes above.
- [ ] Do not add convenience writers back onto `Content` / `Trust`.
- [ ] Keep `set_trust_group_permissions` / `associate_group_with_trust` for actor-gated team UI (those helpers already write ORM rows).

### 12. Condition lookup uses the Zero handle registry

| | |
| --- | --- |
| Previous | `Content.get_permission_condition_record` / `get_permission_condition_func`. |
| New | `zero_config().configured_backend(CANONICAL_BACKEND_PATH).registry.get_permission_condition_record`. Trust `:own` remains a donated `Expr`. Project still has no condition. |
| Replacement | Tests only. Seed / views do not register a Project condition. |
| Affected | Expr / check tests. |
| Authorization | Unchanged. Callable leftover registrations still fail closed (`trusts.E002`). |

## Deployment / migration checklist (example)

Deploy this revision from the repository's `dev` branch after review; keep `master` on the preserved pre-Zero baseline. The redeploy adds no new Trusts schema.

- [ ] Install Zero at `809d7c1c7dcc145d5b6ee7124e0419fdeb6b8034` and core at `7aedf92720fbfe5db838754f15b24706ac8f512f`.
- [ ] Deploy with `git push dokku dev:master`; do not advance the repository's preserved `master` branch.
- [ ] `python manage.py check` (must be clean of `trusts.E001` / `trusts.E002`).
- [ ] `python manage.py migrate --noinput` (no new Trusts migration expected; loader keys unchanged).
- [ ] `python manage.py seed_demo` only if the database is new or local TrustGroup rows are missing.
- [ ] `python manage.py test projects`
- [ ] Keep `AUTHENTICATION_BACKENDS` as `trusts.zero.backends.TrustModelBackend`.
- [ ] Do not set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS` for this demo.
- [ ] Set `CSRF_TRUSTED_ORIGINS` on HTTPS deploys (unchanged; still no private hostname defaults).
- [ ] Do not add Windows ACL proof code or a schema-neutral core example in this issue.

# Adopt registration-time builders (issue #14 / core #142 E-convert)

This record covers the example after Core **#142 Stage A / PR #144**
(`710b3ea26778ff069d1f5329adc9f2f481a1ea92`) and Zero **Z-convert /
PR #26** (`bceb0241b482fdc4f31dd72c7600c52eeb4e6cff`). Core and Zero
`migrates.md` on those revisions are the library contract. This file
records **example** old/new behavior only.

Authorization data and seeded Alice/Bob/Carol/Dave identities stay the
same. Named-condition construction and proof do not. Repository
`master` and tag `dev_split_core_attempt_1` stay on the pre-Zero
baseline; this issue does not rewrite or fast-forward either.

## Pin

| | |
| --- | --- |
| Previous | `django-trusts-zero` at `809d7c1c7dcc145d5b6ee7124e0419fdeb6b8034` (PR #20) depending on `django-trusts` at `7aedf92720fbfe5db838754f15b24706ac8f512f` (PR #121). |
| New | `django-trusts-zero` at `bceb0241b482fdc4f31dd72c7600c52eeb4e6cff` (PR #26 Z-convert) depending on `django-trusts` at `710b3ea26778ff069d1f5329adc9f2f481a1ea92` (PR #144 Core Stage A). |
| Replacement | Same git URLs, new full SHAs in `requirements.txt` / `pyproject.toml`. |
| Affected | Docs, condition proofs, `manage.py check` IDs. Seed, views, TrustGroup UI, and list SQL are unchanged. |
| Authorization | Unchanged seeded allow/deny. `Trust:own` still means `u == o.settlor` on both `has_perm` and `.permitted()`. Project still has no condition. Public / private stays a group grant. |

## Old → new

```python
# Old (example tests / docs taught public node construction)
from trusts.conditions import Expr, condition_refs

u, p, o = condition_refs()
record = handle.registry.get_permission_condition_record(Trust, "own")
assert isinstance(record.expr, Expr)
assert record.func is None
# TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS leftover → trusts.E002

# New (Zero donates a builder at startup; prove public outcomes only)
handle.register_permission_condition(
    Trust, "own", lambda u, p, o: u == o.settlor,
)
user.has_perm("trusts.change_trust:own", trust)
Trust.objects.permitted("change:own", user)
# leftover TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS=True → trusts.E007
```

Unchanged public call sites: `User.has_perm`, `Project.objects.permitted`,
`trusts.decorators.permission_required` + `K("pk")`, trustee /
TrustGroup writers, `ProjectsConfig.ready()` `register_zero_content`.

## Changes (example)

### 13. Drop public condition-node construction and compiler-storage asserts

| | |
| --- | --- |
| Previous | Tests imported `Expr` and asserted `record.expr` / `record.func is None`. Docs taught `condition_refs()` plus an `Expr` for a future Project condition. `manage.py check` was documented against `trusts.E001` / `trusts.E002`. |
| New | Application modules import no Core condition nodes. Tests prove `Trust:own` through object `has_perm`, queryset `.permitted()`, and fail-closed unknown Project `:own`. Builder donation is zero-SQL at startup / isolated re-register. Leftover callback setting, if True, is `trusts.E007` and does not enable callbacks. |
| Replacement | `handle.register_permission_condition(Model, "code", lambda u, p, o: ...)`. Do not import `condition_refs` / `Expr`. Do not read `record.expr` / `record.func`. |
| Affected | `projects/tests.py`, README, `docs/TRUSTS_FIT.md`, pin comments. Views and seed are unchanged. |
| Authorization | Same grants as the Zero-install pin. `:own` still narrows an existing Trust grant to the settlor; it does not create a grant. |

### 14. Dependency pair is the reviewed Core A + Zero Z-convert heads

| | |
| --- | --- |
| Previous | Zero PR #20 + core PR #121. |
| New | Exact pair above. Packaged install must resolve those git commits (`direct_url.json`). |
| Replacement | Same install files; new SHAs. |
| Affected | `requirements.txt`, `pyproject.toml`, CI install step. |
| Authorization | Unchanged once the pair is installed. A mixed pin would fail closed (Zero builders against pre-A Core, or example Expr asserts against Stage A records). |

## Fail-closed rollout

1. Example `dev` stays at `1e12335821d698b7cd4fcc822addde7c054f7dea` until this PR.
2. Pin Core `710b3ea…` and Zero `bceb024…` together. Do not pin only one.
3. Convert tests and docs in the same PR as the pin bump.
4. `python manage.py check` and the full SQLite / MySQL matrix must be green before undrafting.
5. Core Stage B (reject `Expr` / hide public node imports) waits until this example head is green on the pair.

## Rollback

Revert this example PR (or restore the previous pin pair and Expr proofs).
Do not rewrite `master` or tag `dev_split_core_attempt_1`. No Trusts
schema or seed rewrite is involved, so rollback does not migrate data.

## Migration-bot checklist

- [ ] Confirm `requirements.txt` / `pyproject.toml` pin Core
      `710b3ea26778ff069d1f5329adc9f2f481a1ea92` and Zero
      `bceb0241b482fdc4f31dd72c7600c52eeb4e6cff` (full SHAs).
- [ ] Search application modules (`projects/`, `example/`, excluding
      tests) for `condition_refs`, `Expr`, `from trusts.conditions
      import`, `from django_trusts import`. Those construction imports
      must be gone.
- [ ] Search tests for `record.expr`, `record.func`,
      `isinstance(..., Expr)`. Replace with `has_perm` /
      `.permitted()` / `AttributeError` on unknown `:code`.
- [ ] Search for `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS`,
      `trusts.E002`, `trusts.W001`. The leftover-setting error is
      `trusts.E007`. Do not set the flag.
- [ ] Confirm `Trust:own` object and listing decisions still agree
      (`change_trust:own` / `Trust.objects.permitted("change:own", user)`).
- [ ] Confirm Project has no `:own` (unknown code fails closed).
- [ ] Confirm first-party builder donation is `assertNumQueries(0)`
      and happens during startup (`ZeroConfig.ready()`).
- [ ] Confirm `python manage.py check` is clean of `trusts.E001` /
      `trusts.E007`.
- [ ] Keep `permission_required` + `K("pk")`. Do not adopt
      `require_authorized` here (#138).
- [ ] Do not apply a new Trusts schema or data migration; none was added.
- [ ] Do not rewrite or fast-forward `master` or
      `dev_split_core_attempt_1`.
- [ ] Do not start Core Stage B, #138, #137, #145, GH permissions,
      Windows ACL, or deployment (#7/#13) in this PR.

## Deployment / migration checklist (example)

Deployment remains separately owned by #7/#13. This issue creates no
infrastructure action.

- [ ] Install Zero at `bceb0241b482fdc4f31dd72c7600c52eeb4e6cff` and
      core at `710b3ea26778ff069d1f5329adc9f2f481a1ea92`.
- [ ] Deploy later from `dev` if an operator chooses; do not advance
      the preserved `master` branch.
- [ ] `python manage.py check` (must be clean of `trusts.E001` /
      `trusts.E007`).
- [ ] `python manage.py migrate --noinput` (no new Trusts migration
      expected; loader keys unchanged).
- [ ] `python manage.py seed_demo` only if the database is new or local
      TrustGroup rows are missing.
- [ ] `python manage.py test projects`
- [ ] Keep `AUTHENTICATION_BACKENDS` as
      `trusts.zero.backends.TrustModelBackend`.
- [ ] Do not set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS`.
- [ ] Set `CSRF_TRUSTED_ORIGINS` on HTTPS deploys (unchanged).

## Out of scope (this slice)

- Runtime callbacks, portable JSON, registration identity (#145)
- Core Stage B removals
- `require_authorized` / decorator inference (#138)
- Deployment / infrastructure (#7/#13)
- #137, GH permissions, Windows ACL, unrelated cleanup

# #131 E1: Zero-example on Core C1 + Zero Z1 handle API

This record is the **executable E1 delta** on live `dev`. Historical
sections above stay as written, including the first Zero split (#11)
and the #142 E-convert builders pair. Those describe earlier stairs.

Authorization **data**, seeded identities, TrustGroup intersection,
list/direct agreement, fail-closed anonymous/inactive behavior, fixed
query bounds, and the no-Python-permission-loop rule are unchanged. No
Trusts schema migration is added. Repository `master` and tag
`dev_split_core_attempt_1` stay on the pre-Zero baseline.

## Pin

| | |
| --- | --- |
| Previous | Core `710b3ea26778ff069d1f5329adc9f2f481a1ea92` + Zero `bceb0241b482fdc4f31dd72c7600c52eeb4e6cff` (example `dev` `0cb7ea23708610e467915abd4c2f768b5aece839`). |
| New | Core C1 `e9fd4cd4f77624f3d5351b505808c1d6fa8bcbc4` (merged django-trusts#158) **and** Zero Z1 `fb32d70e82f6a63d03287eb959732db52bd266c8` (merged django-trusts-zero#31). |
| Replacement | Same git URLs, new exact SHAs in `requirements.txt` / `pyproject.toml` / CI pin-integrity tests. No floating branch. |
| Affected | Package install, host donation call, pin-integrity constants, docs. |
| Authorization | Same seeded allow/deny. `register_zero_content` still donates Project TUP + both TGP plans; only the helper argument changes. |

## Old → new

```python
# Old (pre-Z1 helper took a registry; example keyed idempotency on it)
registry = zero_config().configured_backend(CANONICAL_BACKEND_PATH).registry
register_zero_content(registry, Project)

# New (Z1 helper takes the configured handle; donation is idempotent)
handle = zero_config().configured_backend(CANONICAL_BACKEND_PATH)
register_zero_content(handle, Project)
```

Do not read `handle.registry` for idempotency or to inspect condition
records. Keep proving `Trust:own` and Project grants through
`user.has_perm` and `.permitted()`.

## Changes (example)

### 15. Host donation uses the configured handle

| | |
| --- | --- |
| Previous | `ProjectsConfig.ready()` called `register_zero_content(registry, Project)` and stored `handle.registry` for re-entry. |
| New | `register_zero_content(handle, Project)`. ZeroConfig still owns Trust TUP/TGP via `handle.register`. Z1 donation is idempotent, so the example does not key off `.registry`. |
| Replacement | Same helper name; argument is the handle. Do not construct `Ref`, call `.registry.register(`, or write `Along(`. |
| Affected | `projects/apps.py` only. Seed, views, and forms do not register relations. |
| Authorization | Missing this helper still fail-closes every Project list/object check. |

### 16. Dependency pair is the merged C1 + Z1 heads

| | |
| --- | --- |
| Previous | Core Stage A `710b3ea…` + Zero Z-convert `bceb024…`. |
| New | Exact pair above. Packaged install must resolve those git commits (`direct_url.json`). |
| Replacement | Same install files; new SHAs. |
| Affected | `requirements.txt`, `pyproject.toml`, pin-integrity tests, README / TRUSTS_FIT pin lines. |
| Authorization | Unchanged once the pair is installed. |

## Migration-bot checklist (E1)

Search for:

```text
710b3ea26778ff069d1f5329adc9f2f481a1ea92
bceb0241b482fdc4f31dd72c7600c52eeb4e6cff
register_zero_content(registry
.registry
from trusts.core import Ref
Ref(
.registry.register(
Along(
```

Then:

- [ ] Pin Core `e9fd4cd4f77624f3d5351b505808c1d6fa8bcbc4` and Zero `fb32d70e82f6a63d03287eb959732db52bd266c8` in `requirements.txt`, `pyproject.toml`, and `CORE_PIN_SHA` / `ZERO_PIN_SHA`.
- [ ] Confirm `register_zero_content(handle, Project)` in `ProjectsConfig.ready()`.
- [ ] Confirm application code does not read `handle.registry` for idempotency or condition-record inspection.
- [ ] Keep existing `has_perm` / `.permitted()` Trust:own and Project proofs.
- [ ] Keep `dev` in push CI. Do not rewrite `master` or `dev_split_core_attempt_1`.
- [ ] `python manage.py check` clean of `trusts.E001` / `trusts.E007`.
- [ ] `python manage.py test projects` on Python 3.12–3.14.
- [ ] Fresh `migrate --noinput` + `seed_demo` (no new Trusts schema).
- [ ] `collectstatic` + admin static fetch.
- [ ] MySQL 8 smoke against the exact pair.
- [ ] Do **not** Dokku-deploy this revision.
- [ ] Do not start G1, C1-fold, W1, C2, #146, #159/#160, or release/version work.

## Deployment / migration checklist (example)

Do **not** Dokku-deploy this E1 revision. After Chat review, a later
redeploy from `dev` can follow (no new Trusts schema).

- [ ] Install Core at `e9fd4cd4f77624f3d5351b505808c1d6fa8bcbc4` and Zero at `fb32d70e82f6a63d03287eb959732db52bd266c8`.
- [ ] `python manage.py check` (must be clean of `trusts.E001` / `trusts.E007`).
- [ ] `python manage.py migrate --noinput` (no new Trusts migration expected).
- [ ] `python manage.py seed_demo` only if the database is new or local TrustGroup rows are missing.
- [ ] `python manage.py test projects`
- [ ] Keep `AUTHENTICATION_BACKENDS` as `trusts.zero.backends.TrustModelBackend`.
- [ ] Do not set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS`.
- [ ] Set `CSRF_TRUSTED_ORIGINS` on HTTPS deploys (unchanged).

# #131 E-methods: Zero-example on the final configured-backend pair

This record is the **executable E-methods delta** on live `dev`. Historical
sections above stay as written, including the first Zero split (#11),
the #142 E-convert builders pair, and the E1 handle-API stair. Those
describe earlier stairs.

Authorization **data**, seeded identities, TrustGroup intersection,
list/direct agreement, fail-closed anonymous/inactive behavior, fixed
query bounds, and the no-Python-permission-loop rule are unchanged. No
Trusts schema migration is added. Repository `master` and tag
`dev_split_core_attempt_1` stay on the pre-Zero baseline.

## Pin

| | |
| --- | --- |
| Previous | Core C1 `e9fd4cd4f77624f3d5351b505808c1d6fa8bcbc4` + Zero Z1 `fb32d70e82f6a63d03287eb959732db52bd266c8` (example `dev` `efb4ed2fc780991130ac9e0d0cd3cc98d0994bb9`). |
| New | Core C-methods `f5211c11047eb6810680f5d1b13bf34b2c376635` (merged django-trusts#172) **and** Zero Z-methods `2e3cccedb92b4cf85e9d6a3cd2d51821aad1d716` (merged django-trusts-zero#33). |
| Replacement | Same git URLs, new exact SHAs in `requirements.txt` / `pyproject.toml` / CI pin-integrity tests. No floating branch. |
| Affected | Package install, host donation wording, pin-integrity constants, docs. |
| Authorization | Same seeded allow/deny. `register_zero_content` still donates Project TUP + both TGP plans; only the helper argument name and Core method names change. |

## Old → new

```python
# Old (E1 helper took the configured handle; docs taught temporary methods)
handle = zero_config().configured_backend(CANONICAL_BACKEND_PATH)
register_zero_content(handle, Project)
handle.register(
    TrustUserPermission, user="entity", permission="permission",
    content="trust__projects_project",
)
handle.register_permission_condition(
    Trust, "own", lambda u, p, o: u == o.settlor,
)

# New (Z-methods helper takes the configured backend; donation is idempotent)
backend = zero_config().configured_backend(CANONICAL_BACKEND_PATH)
register_zero_content(backend, Project)
backend.register_relationship(
    TrustUserPermission, user="entity", permission="permission",
    content="trust__projects_project",
)
backend.add_named_filter(
    Trust, "own", predicate=lambda u, p, o: u == o.settlor,
)
```

Do not read the private store for idempotency or to inspect condition
records. Keep proving `Trust:own` and Project grants through
`user.has_perm` and `.permitted()`. Isolated tests wrap an unfrozen
`TrustsRegistry()` in a `BackendHandle`; they do not donate onto a
bare store.

## Changes (example)

### 17. Host donation uses the configured backend

| | |
| --- | --- |
| Previous | `ProjectsConfig.ready()` called `register_zero_content(handle, Project)`. Docs taught `handle.register` and `handle.register_permission_condition`. |
| New | `register_zero_content(backend, Project)`. ZeroConfig still owns Trust TUP/TGP via `backend.register_relationship`. Named filters use `backend.add_named_filter(..., predicate=...)`. Z-methods donation is idempotent, so the example does not key off the private store. |
| Replacement | Same helper name; argument is the backend. Do not construct `Ref`, call the temporary register methods, or write `Along(`. |
| Affected | `projects/apps.py`, README / TRUSTS_FIT examples, isolated condition-donation test wrap. Seed, views, and forms do not register relations. |
| Authorization | Missing this helper still fail-closes every Project list/object check. |

### 18. Dependency pair is the merged C-methods + Z-methods heads

| | |
| --- | --- |
| Previous | Core C1 `e9fd4cd…` + Zero Z1 `fb32d70…`. |
| New | Exact pair above. Packaged install must resolve those git commits (`direct_url.json`). |
| Replacement | Same install files; new SHAs. |
| Affected | `requirements.txt`, `pyproject.toml`, pin-integrity tests, README / TRUSTS_FIT pin lines. |
| Authorization | Unchanged once the pair is installed. |

## Migration-bot checklist (E-methods)

Search active code and docs (not the labeled historical stairs above) for:

```text
e9fd4cd4f77624f3d5351b505808c1d6fa8bcbc4
fb32d70e82f6a63d03287eb959732db52bd266c8
register_permission_condition(
.register(
handle
.registry
register_zero_content(handle
register_zero_content(registry
```

Classify Django `BaseCommand.handle` and `@admin.register` separately.
Those are not Trusts donation APIs.

Then:

- [ ] Pin Core `f5211c11047eb6810680f5d1b13bf34b2c376635` and Zero `2e3cccedb92b4cf85e9d6a3cd2d51821aad1d716` in `requirements.txt`, `pyproject.toml`, and `CORE_PIN_SHA` / `ZERO_PIN_SHA`.
- [ ] Confirm `register_zero_content(backend, Project)` in `ProjectsConfig.ready()`.
- [ ] Confirm application code does not read the private store for idempotency or condition-record inspection.
- [ ] Confirm README / TRUSTS_FIT teach `backend.register_relationship` and `backend.add_named_filter`, not the temporary register methods.
- [ ] Keep existing `has_perm` / `.permitted()` Trust:own and Project proofs.
- [ ] Keep `dev` in push CI. Do not rewrite `master` or `dev_split_core_attempt_1`.
- [ ] `python manage.py check` clean of `trusts.E001` / `trusts.E007`.
- [ ] `python manage.py test projects` on Python 3.12–3.14.
- [ ] Fresh `migrate --noinput` + `seed_demo` (no new Trusts schema).
- [ ] `collectstatic` + admin static fetch.
- [ ] MySQL 8 smoke against the exact pair.
- [ ] Do **not** Dokku-deploy this revision.
- [ ] Do not start #7, GH implementation, Windows ACL, Core cleanup, schema/data changes, decorator redesign, or release/version work.

## Deployment / migration checklist (example)

Do **not** Dokku-deploy this E-methods revision. After Chat review, a later
redeploy from `dev` can follow (no new Trusts schema). Issue #7 remains
the operator/browser proof.

- [ ] Install Core at `f5211c11047eb6810680f5d1b13bf34b2c376635` and Zero at `2e3cccedb92b4cf85e9d6a3cd2d51821aad1d716`.
- [ ] `python manage.py check` (must be clean of `trusts.E001` / `trusts.E007`).
- [ ] `python manage.py migrate --noinput` (no new Trusts migration expected).
- [ ] `python manage.py seed_demo` only if the database is new or local TrustGroup rows are missing.
- [ ] `python manage.py test projects`
- [ ] Keep `AUTHENTICATION_BACKENDS` as `trusts.zero.backends.TrustModelBackend`.
- [ ] Do not set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS`.
- [ ] Set `CSRF_TRUSTED_ORIGINS` on HTTPS deploys (unchanged).

# #191 E2: view guards import `trusts.zero.decorators`

This record is the **Zero Example import-migration delta** on live `dev`
(Core #191 train, leg 2). Historical sections above stay as written,
including the first Zero split (#11), the #142 E-convert builders pair,
the E1 handle-API stair, and the E-methods configured-backend pair.
Those describe earlier stairs.

This is relocation of the **import path only**. Authorization **data**,
seeded identities, TrustGroup intersection, list/direct agreement,
fail-closed anonymous/inactive behavior, fixed query bounds, and the
no-Python-permission-loop rule are unchanged. Views keep
`permission_required` + `K("pk")`. They do **not** switch to Core
`authorization_required`. No Trusts schema migration is added.
Repository `master` and tag `dev_split_core_attempt_1` stay on the
pre-Zero baseline.

## Pin

| | |
| --- | --- |
| Previous | Core C-methods `f5211c11047eb6810680f5d1b13bf34b2c376635` + Zero Z-methods `2e3cccedb92b4cf85e9d6a3cd2d51821aad1d716` (example `dev` `ac62897da26b493356cc149154d878018ee6a5fb`). |
| New | Same Core C-methods pin **and** Zero `517307170f954f187da78c56e236ec1779c46e29` (merged django-trusts-zero#36 squash of reviewed head `3dfcf629fb647cd0ac55987a39296fc41eb31c48`). |
| Replacement | Same git URLs, new Zero SHA in `requirements.txt` / `pyproject.toml` / CI pin-integrity tests. No floating branch. |
| Affected | Package install, view-guard import, pin-integrity constants, README / TRUSTS_FIT. |
| Authorization | Same seeded allow/deny. Decorator behavior is the relocated Zero copy of the Core legacy family. |

## Old → new

```python
# Old (0.x / leftover Core path)
from trusts.decorators import permission_required, K

# New (Zero-owned compatibility surface)
from trusts.zero.decorators import permission_required, K
```

Public compatibility surface:

```python
from trusts.zero.decorators import P, R, K, G, O, permission_required
```

This example uses `permission_required` and `K("pk")` only. Do not
replace that family with Core `authorization_required` in this train.

## Changes (example)

### 19. View guards import the Zero legacy request family

| | |
| --- | --- |
| Previous | `projects/views.py` imported `permission_required` and `K` from `trusts.decorators`. Docs said view guards stayed on schema-neutral Core. |
| New | Same decorator names and `pk=K("pk")` usage, imported from `trusts.zero.decorators`. Direct URLs still fail closed through `has_perm`. |
| Replacement | Same function names; new module path. Do not adopt `authorization_required`. |
| Affected | `projects/views.py`, README / TRUSTS_FIT, pin-integrity and import-path tests. |
| Authorization | Unchanged allow/deny for seeded Alice/Bob/Carol/Dave paths. |

### 20. Zero pin includes the merged #191 decorator family

| | |
| --- | --- |
| Previous | Zero Z-methods `2e3ccced…`. |
| New | Exact Zero SHA above (current tip of Zero `dev` at merge of #36). Packaged install must resolve that git commit (`direct_url.json`). Core stays on the reviewed E-methods C-methods SHA. |
| Replacement | Same install files; new Zero SHA. |
| Affected | `requirements.txt`, `pyproject.toml`, pin-integrity tests, README / TRUSTS_FIT pin lines. |
| Authorization | Unchanged once the pair is installed. |

## Migration-bot checklist (#191 E2)

Search active code and docs (not the labeled historical stairs above) for:

```text
from trusts.decorators import
trusts.decorators.permission_required
trusts.decorators
2e3cccedb92b4cf85e9d6a3cd2d51821aad1d716
authorization_required
```

Classify historical `migrates.md` stairs separately. Those stay as
written.

Then:

- [ ] Pin Core `f5211c11047eb6810680f5d1b13bf34b2c376635` and Zero `517307170f954f187da78c56e236ec1779c46e29` in `requirements.txt`, `pyproject.toml`, and `CORE_PIN_SHA` / `ZERO_PIN_SHA`.
- [ ] Confirm `projects/views.py` imports `permission_required` and `K` from `trusts.zero.decorators`.
- [ ] Confirm application modules have no `from trusts.decorators import`.
- [ ] Confirm views still use `permission_required` + `K("pk")` and do not import `authorization_required`.
- [ ] Confirm README / TRUSTS_FIT teach the Zero decorator import.
- [ ] Keep existing `has_perm` / `.permitted()` Trust:own and Project proofs.
- [ ] Keep `dev` in push CI. Do not rewrite `master` or `dev_split_core_attempt_1`.
- [ ] `python manage.py check` clean of `trusts.E001` / `trusts.E007`.
- [ ] `python manage.py test projects` on Python 3.12–3.14.
- [ ] Fresh `migrate --noinput` + `seed_demo` (no new Trusts schema).
- [ ] `collectstatic` + admin static fetch.
- [ ] MySQL 8 smoke against the exact pair.
- [ ] Do **not** Dokku-deploy this revision.
- [ ] Do not start Core #191 removal, #189 coverage, view redesign, #7, GH implementation, Windows ACL, schema/data changes, or release/version work.

## Deployment / migration checklist (example)

Do **not** Dokku-deploy this #191 E2 revision. After Chat review, a later
redeploy from `dev` can follow (no new Trusts schema). Issue #7 remains
the operator/browser proof.

- [ ] Install Core at `f5211c11047eb6810680f5d1b13bf34b2c376635` and Zero at `517307170f954f187da78c56e236ec1779c46e29`.
- [ ] `python manage.py check` (must be clean of `trusts.E001` / `trusts.E007`).
- [ ] `python manage.py migrate --noinput` (no new Trusts migration expected).
- [ ] `python manage.py seed_demo` only if the database is new or local TrustGroup rows are missing.
- [ ] `python manage.py test projects`
- [ ] Keep `AUTHENTICATION_BACKENDS` as `trusts.zero.backends.TrustModelBackend`.
- [ ] Do not set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS`.
- [ ] Set `CSRF_TRUSTED_ORIGINS` on HTTPS deploys (unchanged).

# Public recorder: the projects app freezes its own catalog

This record is the **Zero Example public-API delta** on live `dev`
(Core #334, Zero #53). Historical sections above stay as written,
including the configured-backend donation and the #191 E2 decorator
import. Those describe earlier stairs.

Authorization **data**, seeded identities, TrustGroup intersection,
list/direct agreement, fail-closed anonymous/inactive behavior, fixed
query bounds, and the no-Python-permission-loop rule are unchanged.
No Trusts schema migration is added. Repository `master` stays on the
pre-Zero baseline. README and `docs/TRUSTS_FIT.md` are Chat's.

## Pin

| | |
| --- | --- |
| Previous | Core `f5211c11047eb6810680f5d1b13bf34b2c376635` + Zero `517307170f954f187da78c56e236ec1779c46e29` (example `dev` `8a0706510c48a476537c45e23098f79195023e49`). |
| New | Core `57da11607859e43987258a312a388f247a906571` (django-trusts #334) and Zero `8f25dd9faf5110b001c0c7fea28d4d0920ab401b` (django-trusts-zero #53, branch `cursor/public-core-api-519d`). |
| Replacement | Same git URLs, new SHAs in `requirements.txt` / `pyproject.toml` / pin-integrity tests. No floating branch. |
| Affected | Package install, `ProjectsConfig`, `AUTHENTICATION_BACKENDS`, tests that imported removed modules. |
| Authorization | Same seeded allow/deny once Project is recorded on the projects recorder and both backends are listed. |

## Old → new

```python
# Old: donate onto Zero's configured backend
from trusts.zero.apps import CANONICAL_BACKEND_PATH, zero_config
from trusts.zero.registration import register_zero_content

backend = zero_config().configured_backend(CANONICAL_BACKEND_PATH)
register_zero_content(backend, Project)

# New: this app freezes its own recorder
from trusts.apps import TrustsConfigMixin
from trusts.zero.registration import register_zero_content

class ProjectsConfig(TrustsConfigMixin):
    def ready(self):
        register_zero_content(self.recorder, Project)
        super().ready()
```

`AUTHENTICATION_BACKENDS` keeps `trusts.zero.backends.TrustModelBackend`
(ZeroConfig still requires that path) and adds
`projects.backends.ProjectsBackend`. Each backend answers only for the
relations its app recorded. App order does not matter.

An unknown `has_perm` suffix is false. `.permitted()` with an unknown
condition name raises `trusts.errors.TrustsConfigurationError`.

## Changes (example)

### 21. ProjectsConfig owns the Project recorder

| | |
| --- | --- |
| Previous | `ProjectsConfig.ready()` called `zero_config().configured_backend(CANONICAL_BACKEND_PATH)` and `register_zero_content(backend, Project)`. `AUTHENTICATION_BACKENDS` listed only Zero's backend. |
| New | `ProjectsConfig(TrustsConfigMixin)` calls `register_zero_content(self.recorder, Project)` before `super().ready()`. `projects.backends.ProjectsBackend` is listed next to Zero's backend. |
| Replacement | Public `TrustsConfigMixin` and `TrustModelBackendMixin`. Do not call `configured_backend`. Do not import `trusts.core`, `trusts.conditions`, `trusts.plan`, `trusts.compile`, or `trusts.inspect`. |
| Affected | `projects/apps.py`, `projects/backends.py`, `example/settings.py`. |
| Authorization | Project `has_perm` / `.permitted()` / view guards read the projects catalog. Trust `:own` stays on Zero's catalog. |

### 22. Tests stop pinning removed modules

| | |
| --- | --- |
| Previous | Tests imported `trusts.core` (`BackendHandle`, `PlanQueryCompiler`, `TrustsRegistry`, `any_plan_records`) and Zero helpers `donate_installed_permission_conditions` / `donate_content_permission_conditions`. Unknown Project `:own` expected `AttributeError`. |
| New | Those tests are gone. Seeded allow/deny, `has_perm`, `.permitted()`, and the view guards stay. Unknown Project `:own` is false on `has_perm` and `TrustsConfigurationError` on `.permitted()`. |
| Replacement | Public outcomes only. |
| Affected | `projects/tests.py`. |
| Authorization | Unchanged seeded allow/deny. |

## Migration-bot checklist (public recorder)

Search active code (not the labeled historical stairs above, and not
README / `docs/TRUSTS_FIT.md`) for:

```text
configured_backend
zero_config(
from trusts.core import
from trusts.conditions import
trusts.plan
trusts.compile
trusts.inspect
donate_installed_permission_conditions
donate_content_permission_conditions
f5211c11047eb6810680f5d1b13bf34b2c376635
517307170f954f187da78c56e236ec1779c46e29
```

Classify historical `migrates.md` stairs separately. Those stay as
written. README and `docs/TRUSTS_FIT.md` belong to Chat.

Then:

- [ ] Pin Core `57da11607859e43987258a312a388f247a906571` and Zero `8f25dd9faf5110b001c0c7fea28d4d0920ab401b` in `requirements.txt`, `pyproject.toml`, and `CORE_PIN_SHA` / `ZERO_PIN_SHA`.
- [ ] Confirm `ProjectsConfig` subclasses `TrustsConfigMixin` and calls `register_zero_content(self.recorder, Project)` before `super().ready()`.
- [ ] Confirm `AUTHENTICATION_BACKENDS` lists `trusts.zero.backends.TrustModelBackend` and `projects.backends.ProjectsBackend`, and not `trusts.backends.TrustModelBackend`.
- [ ] Confirm application and test modules do not import `trusts.core`, `trusts.conditions`, `trusts.plan`, `trusts.compile`, or `trusts.inspect`.
- [ ] Keep `has_perm` / `.permitted()` Trust:own and Project proofs, and the view/decorator proofs.
- [ ] Keep `dev` in push CI. Do not rewrite `master`.
- [ ] `python manage.py check` clean of error-level messages (`trusts.E001` / `trusts.E007` stay absent).
- [ ] `python manage.py test projects` on Python 3.12–3.14.
- [ ] Fresh `migrate --noinput` + `seed_demo` (no new Trusts schema).
- [ ] `collectstatic` + admin static fetch.
- [ ] MySQL 8 smoke against the exact pair.
- [ ] Do **not** Dokku-deploy this revision.
- [ ] Do not merge. Do not start schema/data changes, decorator redesign, or release/version work.

## Deployment / migration checklist (example)

Do **not** Dokku-deploy this public-recorder revision. After Chat review,
a later redeploy from `dev` can follow (no new Trusts schema). Issue #7
remains the operator/browser proof.

- [ ] Install Core at `57da11607859e43987258a312a388f247a906571` and Zero at `8f25dd9faf5110b001c0c7fea28d4d0920ab401b`.
- [ ] `python manage.py check` (must be clean of error-level messages).
- [ ] `python manage.py migrate --noinput` (no new Trusts migration expected).
- [ ] `python manage.py seed_demo` only if the database is new or local TrustGroup rows are missing.
- [ ] `python manage.py test projects`
- [ ] Keep `AUTHENTICATION_BACKENDS` as `trusts.zero.backends.TrustModelBackend` and `projects.backends.ProjectsBackend`.
- [ ] Do not set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS`.
- [ ] Set `CSRF_TRUSTED_ORIGINS` on HTTPS deploys (unchanged).

# Register Project at the end of models.py

This record is the **Zero Example registry-at-models delta** on the
public-recorder stair (Core #338, Zero #54). Historical sections above
stay as written, including `register_zero_content(self.recorder, Project)`
in `ProjectsConfig.ready()`. Those describe earlier stairs.

Authorization **data**, seeded identities, TrustGroup intersection,
list/direct agreement, fail-closed anonymous/inactive behavior, fixed
query bounds, and the no-Python-permission-loop rule are unchanged.
No Trusts schema migration is added. Repository `master` stays on the
pre-Zero baseline. README and `docs/TRUSTS_FIT.md` are Chat's.

## Pin

| | |
| --- | --- |
| Previous | Core `57da11607859e43987258a312a388f247a906571` (django-trusts #334) and Zero `8f25dd9faf5110b001c0c7fea28d4d0920ab401b` (django-trusts-zero #53). Example head `54f35142e812848ba3ae8f31f31c29538ff45534`. |
| New | Core `154dd32da822147fcada3782d0a0f92213e14705` (django-trusts #338, branch `registry-at-models`) and Zero `66f21235988264f0ea23f3da45efb54cb768bf29` (django-trusts-zero #54, branch `registry-at-models`). |
| Replacement | Same git URLs, new SHAs in `requirements.txt` / `pyproject.toml` / pin-integrity tests. No floating branch. |
| Affected | Package install, `projects/models.py`, `ProjectsConfig.ready()`. |
| Authorization | Same seeded allow/deny once Project is recorded on `ProjectsBackend().get_registry()` and both backends are listed. |

## Old → new

```python
# Old: donate on the app config's recorder inside ready()
from trusts.zero.registration import register_zero_content

class ProjectsConfig(TrustsConfigMixin):
    def ready(self):
        register_zero_content(self.recorder, Project)
        super().ready()

# New: public registry, at the end of models.py
from .backends import ProjectsBackend
from trusts.zero.registration import register_zero_content

register_zero_content(ProjectsBackend().get_registry(), Project)
```

`ProjectsConfig` still subclasses `TrustsConfigMixin`. `ready()` imports
signals and calls `super().ready()`. It does not register.
`AUTHENTICATION_BACKENDS` is unchanged: Zero's backend and
`projects.backends.ProjectsBackend`. Each backend answers only for the
relations its app recorded.

## Changes (example)

### 23. Project registration moves to models.py

| | |
| --- | --- |
| Previous | `ProjectsConfig.ready()` called `register_zero_content(self.recorder, Project)` before `super().ready()`. |
| New | The end of `projects/models.py` calls `register_zero_content(ProjectsBackend().get_registry(), Project)`. `ready()` does not register. |
| Replacement | Public `get_registry()` and `register_zero_content`. Do not read `self.recorder`. Do not import `trusts.core`, `trusts.conditions`, `trusts.plan`, `trusts.compile`, or `trusts.inspect`. |
| Affected | `projects/models.py`, `projects/apps.py`. |
| Authorization | Project `has_perm` / `.permitted()` / view guards read the projects catalog. Trust `:own` stays on Zero's catalog. |

## Migration-bot checklist (registry at models)

Search active code (not the labeled historical stairs above, and not
README / `docs/TRUSTS_FIT.md`) for:

```text
self.recorder
57da11607859e43987258a312a388f247a906571
8f25dd9faf5110b001c0c7fea28d4d0920ab401b
```

Classify historical `migrates.md` stairs separately. Those stay as
written. README and `docs/TRUSTS_FIT.md` belong to Chat.

Then:

- [ ] Pin Core `154dd32da822147fcada3782d0a0f92213e14705` and Zero `66f21235988264f0ea23f3da45efb54cb768bf29` in `requirements.txt`, `pyproject.toml`, and `CORE_PIN_SHA` / `ZERO_PIN_SHA`.
- [ ] Confirm the end of `projects/models.py` calls `register_zero_content(ProjectsBackend().get_registry(), Project)`.
- [ ] Confirm `ProjectsConfig.ready()` does not register and does not read `self.recorder`.
- [ ] Confirm `AUTHENTICATION_BACKENDS` lists `trusts.zero.backends.TrustModelBackend` and `projects.backends.ProjectsBackend`, and not `trusts.backends.TrustModelBackend`.
- [ ] Confirm application and test modules do not import `trusts.core`, `trusts.conditions`, `trusts.plan`, `trusts.compile`, or `trusts.inspect`.
- [ ] Keep `has_perm` / `.permitted()` Trust:own and Project proofs, and the view/decorator proofs.
- [ ] Keep `dev` in push CI. Do not rewrite `master`.
- [ ] `python manage.py check` clean of error-level messages (`trusts.E001` / `trusts.E007` stay absent).
- [ ] `python manage.py test projects` on Python 3.12–3.14.
- [ ] Fresh `migrate --noinput` + `seed_demo` (no new Trusts schema).
- [ ] `collectstatic` + admin static fetch.
- [ ] MySQL 8 smoke against the exact pair.
- [ ] Do **not** Dokku-deploy this revision.
- [ ] Do not merge. Do not start schema/data changes, decorator redesign, or release/version work.

## Deployment / migration checklist (example)

Do **not** Dokku-deploy this registry-at-models revision. After Chat
review, a later redeploy from `dev` can follow (no new Trusts schema).
Issue #7 remains the operator/browser proof.

- [ ] Install Core at `154dd32da822147fcada3782d0a0f92213e14705` and Zero at `66f21235988264f0ea23f3da45efb54cb768bf29`.
- [ ] `python manage.py check` (must be clean of error-level messages).
- [ ] `python manage.py migrate --noinput` (no new Trusts migration expected).
- [ ] `python manage.py seed_demo` only if the database is new or local TrustGroup rows are missing.
- [ ] `python manage.py test projects`
- [ ] Keep `AUTHENTICATION_BACKENDS` as `trusts.zero.backends.TrustModelBackend` and `projects.backends.ProjectsBackend`.
- [ ] Do not set `TRUSTS_ALLOW_LEGACY_PERMISSION_CALLBACKS`.
- [ ] Set `CSRF_TRUSTED_ORIGINS` on HTTPS deploys (unchanged).

## Pin (1.1.0b1 train)

| | |
| --- | --- |
| Previous | Core `d38a4991b46948c860b1c4f7c4e4e518a93eabca` (django-trusts #344) and Zero `3d91640a38933a70b6c0ffdd9ce0878d323185be` (django-trusts-zero #57). |
| New | Core `7139aaa51cd417466cc368b3b8669cb8ecbbae18` (django-trusts #378, 1.1.0b1 metadata) and Zero `fdbb4e5ca332987be53538e4849e2dea00533e1b` (django-trusts-zero #62, user-first `.permitted()`). |
| Replacement | Same git URLs; full SHAs in `requirements.txt`, `pyproject.toml`, and `CORE_PIN_SHA` / `ZERO_PIN_SHA`. Root lists `django-trusts` before `django-trusts-zero` so pip resolves Core to `7139aaa` despite Zero's nested Core pin (`ba3f927`). |
| Affected | Pin comments, queryset `.permitted()` call sites. `User.objects.permitted(content, perm)` is unchanged. |

## Old → new (content queryset `.permitted()`)

```python
# Old (content-first)
Project.objects.permitted("read_project", user)
Trust.objects.permitted("change:own", user)

# New (user-first)
Project.objects.permitted(user, "read_project")
Trust.objects.permitted(user, "change:own")
```

## Migration-bot checklist (1.1.0b1)

Search active code for `objects.permitted("` with permission before user (content-first order).

Then:

- [ ] Pin Core `7139aaa51cd417466cc368b3b8669cb8ecbbae18` and Zero `fdbb4e5ca332987be53538e4849e2dea00533e1b` in `requirements.txt`, `pyproject.toml`, and `CORE_PIN_SHA` / `ZERO_PIN_SHA`.
- [ ] Replace content-first `Model.objects.permitted(codename, user)` with `Model.objects.permitted(user, codename)` in application and tests.
- [ ] Keep existing `has_perm` / `.permitted()` Trust:own and Project proofs.
- [ ] `python manage.py test projects` on Python 3.12–3.14.
- [ ] MySQL 8 smoke against the exact pair.
- [ ] Do not merge. Do not tag or publish.


