# SCRIPT.md — scriptmgr Master Template

This file is the master template for every repository in the `scriptmgr`
GitHub organization. It is copied verbatim into each repo as `AI.md`, and
governs a single-purpose bash bootstrap/installer for one service or
application (netbird, pbx, ispconfig, incus, keycloak, …).

Placeholders: `{name}` (repo/service slug, e.g. `netbird`), `{Name}`
(capitalized display form, e.g. `Netbird`), `{NAME}` (upper-snake prefix for
env vars, e.g. `NETBIRD`).

## PART 0 — Repository Identity

- GitHub org: `scriptmgr` — one repo per service; repo name is `{name}`.
- Purpose: a single `install.sh` that bootstraps `{Name}` (or another
  service) onto a fresh Linux host — package install, config, service
  enablement — runnable two ways:
  - `git clone` + `./install.sh`
  - `curl -fsSL https://raw.githubusercontent.com/scriptmgr/{name}/main/install.sh | sh`
- `project_type: script-collection` (see `project_type_conventions.md`) —
  no compiled toolchain, no Makefile-driven build, no CI/CD by default.
  Test gate substitute: `bash -n install.sh` + `script-lint`. Documentation
  gate substitute: Documentation Triple Sync (`__help()`, man page,
  completions via the `doc-sync` agent) where the repo ships one.
- **CI/CD run history when present:** This template does not create CI/CD workflows. If a repository has provider run history, after a successful run the AI may delete older completed failed runs and their logs for the same workflow and ref without asking. Retain failures until such a success; preserve running and successful runs, tags, releases and published artifacts. Use existing authenticated provider access only; never add credentials, secrets or permissions. Artifact retention remains separate.
- **Standalone-by-default, config-enhanced-if-present**: `install.sh` must
  run to completion on a bare host with zero external config and produce a
  working install using hardcoded sane defaults. If a casjay-base-style
  config source is detected on the host (see PART 5), the script layers
  its values on top of the same defaults — it never *requires* that config
  to exist, and never fails or degrades when it doesn't.
- Two source-of-truth files, same precedence rule as every other claudemgr
  family: `AI.md` (THE HOW — this file, copied verbatim) defines structure
  and rules; `IDEA.md` (THE WHAT — per-repo) defines the actual service
  being installed, its variables, and any service-specific logic; `CLAUDE.md`
  is a loader pointing at both.

## Repository Rename

**When the user says to rename the project or repository, or to move it to another organization, the AI changes everything in the files and on the remote, and never moves or renames the local directory.** Moving a directory out from under a running session or process breaks it, so only the user does that.

- **Change:** every reference the naming rules of this file say a rename changes, the remote repository's name or owner, the `origin` URL, and the repository description, website and topics
- **Record:** add an item to `TODO.AI.md` with the old and new organization and name, the current directory, the directory expected by the path pattern, and the `mv` command for the user
- **While the directory is still old:** the new names are current. Take them from `IDEA.md` and the `origin` URL, never from the directory name, and never change a new name back to match the directory
- **After the user moves it:** when the directory matches the recorded path, remove the item; the old names are history

## Repository Metadata

**The AI keeps the remote repository's description, website and topics true; the user never does this by hand. This is standing permission to edit these three fields without asking.**

| Field | Value |
|-------|-------|
| **Description** | One plain line saying what the project is and does, taken from what the script installs or manages (its README). A placeholder (`repo for …`, the bare name) or an empty value is always replaced |
| **Website** | The official site, else the published documentation site (ReadTheDocs, then Pages), else empty; never guessed or derived from the name |
| **Topics** | A few lowercase tags: language, project type and main features |

- **When:** after the first push, whenever the source of a value changes, and whenever a placeholder or stale value is noticed
- **How:** the provider's CLI or API (GitHub: `gh repo edit` with `--description`, `--homepage`, `--add-topic`; `glab` and `tea` or their APIs elsewhere)
- **Visibility:** the AI never changes it unless the user specifically says so ("make the repo public", or similar wording)
- **Never:** change the name (except on a rename the user asks for, "Repository Rename"), default branch or any other setting; edit a repository the user does not own (forks and external contributions); put private or secret information in a value
- A provider that cannot be reached or refuses is reported, and does not block the work

## Project scope and path base

This specification governs only the repository that contains this `AI.md`.
For a Git checkout, `{project_dir}` is the Git top-level from
`git rev-parse --show-toplevel`; without Git metadata, it is the directory
containing `AI.md`. Repository source, tests, docs, and maintenance checks are
scoped to that directory. A path outside it is not subject to this repo's
layout, naming, contents, or validation rules; a mismatch there is not a defect
here. Do not inspect or change an outside path solely to make it agree. Paths
the installer intentionally manages on a user's host are product behavior, not
repository source files.

## PART 1 — Non-Negotiable Rules

1. One service per repo. `install.sh` installs exactly one thing end to end.
2. Interpreter is `bash` unless the service genuinely needs to run on a
   shell without bash (embedded/minimal images) — declare the choice in
   IDEA.md. Shebang is `#!/usr/bin/env bash` (bash) or `#!/bin/sh` (POSIX).
3. `set -euo pipefail` at the top of every bash script (`set -eu` for
   POSIX sh — no `pipefail` there). No exceptions; a script that needs a
   command to be allowed to fail wraps that one call, it does not relax
   the global flag.
4. Every function is prefixed `__` (e.g. `__detect_distro`, `__check_root`,
   `__install_pkg`). Every exported/global variable is prefixed
   `{NAME}_` (e.g. `NETBIRD_CONFIG_DIR`). This disambiguates the script's
   own symbols from anything sourced from a shared functions file.
5. Idempotency is mandatory — running `install.sh` twice must not error,
   duplicate config blocks, or re-download what's already present. Every
   destructive or one-time step is guarded by a check (package already
   installed, file already contains the block, service already enabled).
6. Never hardcode a package name inline in the main body — always go
   through the distro/package abstraction in PART 4. Never hardcode a
   distro-specific path inline — resolve it through a `__detect_distro`
   branch or a variable with a documented default.
7. No secrets committed. Any credential the script needs (admin password,
   API token) is either generated at install time (random, printed once or
   written to a root-only file) or read from an environment variable with
   a documented `{NAME}_*` name — never a literal value in the script.
8. Root check is explicit and early — the script must refuse to run
   destructive steps as a non-root, non-sudo user with a clear error, not
   fail midway with a permission-denied.
9. Output is human-readable status text via color-coded helper functions
   (`__log`/`__warn`/`__error`/`__success` — exact names may vary per
   repo, but the four roles are mandatory), with `NO_COLOR`/non-tty
   detection disabling color. Verbose/debug detail goes to a log file, not
   the terminal, unless `--debug` is passed. `__log` and `__success` write to
   stdout; `__warn` and `__error` write to stderr (`>&2`).
10. `--help` is mandatory and documents every flag. `--version` prints the
    `VERSION` string. Other common flags (`--uninstall`, `--debug`,
    `--no-color`, `--force`) are added only when the service needs them.
11. Comments go above the line they describe, never inline. `grep` calls
    always use `--` before the pattern. No useless use of `cat`.
12. Commit via `gitcommit --dir {abs_path} all` only, per global
    conventions — never raw `git commit`.
13. Output streams and exit codes follow the shared standard: every error,
    warning and usage message goes to stderr (`>&2`), requested output
    (`--help`, `--version`) to stdout, and every non-zero exit is preceded
    by a one-line reason on stderr. Exit codes: `0` success, `1` general
    error, `2` usage error (bad flag), `69` a required capability is
    unavailable (unsupported distro, no network, missing tool), `75`
    temporary failure (a retry helps), `77` not root (`EX_NOPERM`), `78`
    invalid configuration. `65`-`78` are the sysexits.h values and are used
    only for these meanings; `126`, `127` and `128+n` belong to the shell.
14. **Truthy/falsey:** Booleans are never hardcoded: every value or reply is read with `__is_true` / `__is_false`, never compared with a literal `yes`, `no`, `1`, `0`, `true`, `false` or `on`. Empty or unset takes the default. `ask` is neither: it means prompt the user and read the reply with the same helpers (an empty reply takes the default, anything else unrecognized asks again; with no TTY the default applies).
15. **Research uncertain external facts:** Internet access is available and must be
    used to check current authoritative documentation, project sites, standards/RFCs,
    release notes, security advisories/CVEs, and other sources needed to verify a
    technical fact. Ask only if a project-specific behavior choice remains undefined.

```bash
# The one list of boolean words
__is_true() {
  case "$(printf '%s' "${1:-}" | tr '[:upper:]' '[:lower:]')" in
  1|y|t|yes|true|on|ok|okay|enable|enabled|yep|yup|\
  yeah|ja|aye|si|oui|da|hai|affirmative|accept|allow|grant|agree|\
  approve|confirm|permit|include|active|sure|totally|always) return 0 ;;
  *) return 1 ;;
  esac
}
__is_false() {
  case "$(printf '%s' "${1:-}" | tr '[:upper:]' '[:lower:]')" in
  0|n|f|no|false|off|disable|disabled|nope|nah|nay|nee|\
  nix|nein|non|niet|iie|lie|negative|reject|block|revoke|deny|disagree|\
  decline|cancel|forbid|exclude|inactive|noway|never|none) return 0 ;;
  *) return 1 ;;
  esac
}
```

### Path Checks

**Check the type, not just the name. This is the one place for the rules about what a path must be before it is used; other rules point here.**

| Expected | Test |
|----------|------|
| Directory, or a link to one | `test -d` |
| Regular file, or a link to one | `test -f` |
| Program to run | `test -f` and `test -x` |
| Socket, named pipe | `test -S`, `test -p` |
| Anything | `test -e` |
| Nothing | `! -e` and `! -L`: a broken link fails `-e` but still occupies the name |

- **Missing:** a directory or file that may be created is created, with its parent directories; anything required that cannot be created is an error naming the path
- **Wrong type:** an error that names the path, what was expected and what was found. It is never deleted, renamed or replaced to make it fit, with the one exception of "A file where a directory belongs"
- **Not expected:** where nothing should be there, something there is an error or is left alone, never overwritten
- **A check that fails for another reason** (permission denied, I/O error) is an error, not "missing"
- **Links** count as what they point to, except where another rule of this document says a link is not followed or not accepted; a link is never replaced by a real file or directory
- **Where another user or process could swap the path,** check what was actually opened (the handle), not only the name
- **The script's own paths** (config, data, cache, log): a missing directory is created with `mkdir -p` by the step that needs it; being unable to create one on a writable filesystem is a bug in the script

**A file where a directory belongs.** It is deleted and the directory created, and only when every one of these is true:

- the path is, or is inside, a directory the script itself owns (its own config, data, cache or log tree). Where it is does the deciding, not how it was named: a flag, variable or setting that points elsewhere never makes a file there deletable
- what is there is a regular file: not a link, not a socket, pipe or device
- the deletion is logged as a warning naming the path

In doubt, do not delete: report the wrong type. The reverse never applies: a directory where a file is expected is never deleted.

| Found where a directory is expected | Action |
|-------------------------------------|--------|
| The script's own config directory is a regular file | Delete it, create the directory, log it |
| A configured directory set to `/etc/aliases`, or to any path the script does not own, and a file is there | **Do not delete.** Error naming the path |
| A link, at the app's own path, that points to a file | **Do not delete.** The link was made on purpose: error |

## PART 2 — Standard Repository Tree

```
{name}/
├── install.sh
├── Makefile            (optional — lint/install convenience targets only, never a build gate)
├── release.txt
├── LICENSE.md
├── README.md
├── AI.md
├── IDEA.md
├── CLAUDE.md
├── .gitignore
└── .claude/
    └── settings.json
```

No `Dockerfile`, no `.github/workflows/`, no `go.mod`/`Cargo.toml` — this
family never carries a compiled toolchain.

## PART 3 — install.sh Canon

### File anatomy, in order

```bash
#!/usr/bin/env bash
# - - - - - - - - - - - - - - - - - - - - - - - - -
##@Version           :  YYYYMMDDHHMM-git
# @@Author           :  {author}
# @@Contact          :  {email}
# @@License          :  MIT or LICENSE.md
# @@ReadME           :  install.sh --help
# @@Description      :  Bootstrap installer for {Name}.
# - - - - - - - - - - - - - - - - - - - - - - - - -
set -euo pipefail

VERSION="YYYYMMDDHHMM-git"
{NAME}_CONFIG_DIR="${{NAME}_CONFIG_DIR:-/etc/{name}}"
{NAME}_LOG_FILE="${{NAME}_LOG_FILE:-/var/log/{name}/install.log}"
{NAME}_STATE_DIR="${{NAME}_STATE_DIR:-/var/lib/{name}}"

# Output helpers (color when interactive + NO_COLOR unset, plain otherwise)
__log()     { ... }
__warn()    { ... }
__error()   { ... }
__success() { ... }

__check_root()      { ... }   # exits sysexits.h EX_NOPERM (77) if not root/sudo
__detect_distro()   { ... }   # reads /etc/os-release into DISTRO / DISTRO_VERSION
__have_cmd()         { command -v -- "$1" >/dev/null 2>&1; }

# Distro/package abstraction — see PART 4
__install_pkg()     { ... }
__remove_pkg()       { ... }

# Idempotency helpers — see PART 5
__skip_if_done()     { ... }
__mark_done()         { ... }

# Optional config layering — one narrow check per subsystem, each
# looking for a distinctive signal that a casjay-base-provisioned
# config for that subsystem is already in place; if found, adapt to
# it instead of overwriting — see PART 5
__has_casjaybase_config()  { ... }   # e.g. `postconf -h smtpd_banner | grep -qi CasjaysDev`

__usage() { ... }   # --help text, every flag documented

main() {
  __check_root
  __detect_distro
  # each service-specific install step, from IDEA.md, calls
  # __has_casjaybase_config for its own subsystem before writing config
}

case "${1:-}" in
  -h|--help)    __usage; exit 0 ;;
  -v|--version) printf '%s\n' "$VERSION"; exit 0 ;;
  --uninstall)  __uninstall; exit 0 ;;
esac

main "$@"
```

### Rules per section

- **Version header**: `##@Version` comment and `VERSION=` variable must
  match, and both are updated on every functional change to `install.sh`.
- **Global vars**: every path the script writes to is a variable with an
  env-var override and a hardcoded default (`"${VAR:-default}"`) — this is
  what makes the script runnable in a container/CI test as well as on a
  real host.
- **Output helpers**: exactly four roles (log/warn/error/success); color
  via ANSI codes gated on `[ -t 1 ] && [ -z "${NO_COLOR:-}" ]`.
- **`__check_root`**: uses `id -u` (or `$EUID`), not `whoami`; exits with
  a POSIX sysexits code (`EX_NOPERM`=77) and a one-line remediation
  message ("run as root or with sudo").
- **`__detect_distro`**: sources `/etc/os-release` if present (`ID`,
  `VERSION_ID`, `ID_LIKE`), falls back to `/etc/redhat-release` /
  `/etc/debian_version` when `/etc/os-release` is absent. Sets `DISTRO`
  and `DISTRO_VERSION`. Unknown distro is a hard error (exit `69`, reason on stderr), not a silent
  guess — the script must not fabricate a package manager.
- **`__usage`**: lists every flag the script accepts, with a one-line
  description each; exits 0.
- **`main()`**: the only place service-specific steps live; kept as a
  short, readable sequence of already-defined function calls — the bulk
  of service logic goes in step functions, not inline in `main`.
- **Flag parsing**: a `case` on `"${1:-}"` handles the informational flags
  (`--help`/`--version`/`--uninstall`) before `main` runs; a script needing
  more than a handful of flags uses a `while [ $# -gt 0 ]; do case "$1" in`
  loop instead — never `getopt`/`getopts` unless the service already
  depends on it, to keep the script portable.

## PART 4 — Distro & Package Abstraction

Borrowed as a convention (not literal code) from `pkmgr`'s per-distro
scripts: package names, service names, and paths differ across distro
families, so every reference to one goes through a small abstraction
layer instead of being written inline at the call site.

- `__detect_distro` classifies the host into a family: `debian`
  (debian/ubuntu/raspbian), `rhel` (rhel/centos/alma/rocky/fedora), `arch`
  (arch/manjaro), `alpine`, `suse`. Anything else is an error.
- A `{NAME}_PKG_*` variable map translates the logical package name to the
  distro-specific one where they differ, e.g.:

  ```bash
  case "$DISTRO_FAMILY" in
    debian) PKG_NGINX="nginx" ;;
    rhel)   PKG_NGINX="nginx" ;;
    arch)   PKG_NGINX="nginx" ;;
    alpine) PKG_NGINX="nginx" ;;
  esac
  ```

  When names genuinely diverge (not this trivial), the map is what
  changes — call sites always read `$PKG_NGINX`, never a literal string.
- `__install_pkg()` / `__remove_pkg()` wrap the family's native manager
  (`apt-get`/`dnf`/`pacman`/`apk`/`zypper`) behind one call each, and are
  idempotent: check-if-installed before installing, no-op if already
  present or already absent.
- `__system_service_enable()` / `__system_service_exists()` wrap
  `systemctl` the same way, so a repo targeting an init-less distro
  (containers, some embedded) can swap the implementation once.
- Optional, on request only: source a small shared-functions library with
  a three-tier fallback (local `functions/` in the repo → a system path →
  a `curl` fetch to a documented URL) rather than duplicating the same
  distro-detection code in every repo. This is an opt-in convention, not a
  requirement — a repo with no shared-library dependency is equally
  correct as long as PART 3/4's rules are met inline.

## PART 5 — Idempotency & Config Layering

Borrowed as a convention (not a literal file list) from `casjay-base`'s
sync/generation pattern: config that the script writes to a host path is
never blindly overwritten — it is written idempotently, with the same
distro-abstraction discipline as packages.

- **Paths**: creating and checking them follows "Path Checks" (PART 1)
- **Backup before overwrite**: any existing file the script is about to
  replace is copied to `{file}.bak.$(date +%s)` first (or skipped if
  content is already correct — see next point). Never overwrite silently.
- **Write only if different**: before writing a config file or block,
  compare against what would be written; skip the write (and any
  service restart it would trigger) if nothing changed. This is what
  makes repeated runs cheap and safe.
- **State tracking**: a state file at `${{NAME}_STATE_DIR}/install_inventory`
  (or `${{NAME}_CONFIG_DIR}/state.json` for structured state) records
  which steps have completed, via `__skip_if_done "step-name"` /
  `__mark_done "step-name"` — a step already marked done is skipped on
  re-run instead of being re-executed from scratch, unless `--force` is
  passed.
- **Config layering (standalone-by-default, per PART 0)**: "if my layout
  is in place for a given subsystem, follow it" — not a single global
  marker check, but a set of narrow, per-subsystem checks, one per
  config domain the script actually touches. Each check looks for a
  distinctive, already-observable signal that a casjay-base-provisioned
  config for *that specific subsystem* exists, and if so, the script
  adapts to/leaves it alone instead of overwriting it with its own
  defaults. `install.sh` never reads from a casjay-base git checkout at
  runtime — casjay-base already wrote its files straight to the live
  filesystem when the host was bootstrapped (see `pkmgr/{distro}/scripts/
  min.sh`); the script only ever looks at the live, already-applied
  result, one subsystem at a time.
- **Pattern A — distinctive live-signal detection.** Query the running
  service/tool for a value only a casjay-base-provisioned config would
  set, and branch on it. From `scriptmgr/pbx/install.sh` (Postfix):
  ```bash
  postconf -e "mydomain = ${SYSTEM_DOMAIN}"        2>/dev/null || true
  postconf -e "myorigin = ${SYSTEM_FQDN}"          2>/dev/null || true

  # A pre-existing casjay-base satellite-relay main.cf sets its own
  # inet_interfaces/inet_protocols (typically "all", to relay through a
  # smarthost). Detect it via its distinctive banner and leave those two
  # directives alone rather than silently forcing loopback-only/ipv4 over
  # an already-deliberate network policy.
  if postconf -h smtpd_banner 2>/dev/null | grep -qi "CasjaysDev"; then
      info "Existing casjay-base Postfix satellite-relay config detected — leaving inet_interfaces/inet_protocols as configured"
  else
      postconf -e "inet_interfaces = loopback-only"    2>/dev/null || true
      postconf -e "inet_protocols = ipv4"              2>/dev/null || true
  fi
  ```
  Same repo, fail2ban — the signal is a file's mere existence, because
  that file is never shipped by the upstream package itself:
  ```bash
  # jail.local is not shipped by the fail2ban package itself — its presence
  # means a pre-existing global policy (e.g. a casjay-base bootstrap) already
  # set [DEFAULT] action/banaction. jail.local loads AFTER jail.d/*.conf, so
  # it would silently override whatever action we set here anyway — omit our
  # own action line in that case and let the existing policy win, instead of
  # writing a value that gets silently discarded.
  local _f2b_action_line="action   = ${_f2b_action}"
  if [ -f /etc/fail2ban/jail.local ]; then
  ```
- **Pattern B — known-layout matching.** When a script's logic must
  target one specific file shape per distro anyway, write it to match
  casjay-base's actual, known layout for that distro, and document the
  match with a comment naming the exact casjay-base path it mirrors, so
  it stays independently checkable against the source of truth. From
  `scriptmgr/ispconfig/install.sh`:
  ```bash
  # module ships disabled by default (matches casjay-base/debian and
  # /ubuntu mods-available/suexec.load)
  a2enmod suexec
  ```
  ```bash
  # This base image's httpd.conf hand-lists every LoadModule directly
  # (matching casjay-base/rhel/etc/httpd/conf/httpd.conf) with no
  # IncludeOptional conf.modules.d/*.conf
  ```
  followed there by a direct `sed` insertion of the `LoadModule` line,
  rather than dropping a file into `conf.modules.d/` — because on a
  casjay-base/rhel-provisioned host, `conf.modules.d` drop-ins are
  never read in the first place.
- **The actual per-distro layout Pattern B targets** — confirmed by
  reading `casjay-base/{alpine,arch,centos,debian,fedora,raspbian,
  ubuntu}/etc/**` directly, not inferred:
  - **Apache/httpd path and shape split by packaging family, not by
    distro name.** RPM family (`arch`, `centos`, `fedora`) ships
    `etc/httpd/conf/httpd.conf` with all ~89 `LoadModule` lines
    hand-listed inline and no `IncludeOptional conf.modules.d/*.conf`
    anywhere in the file, even though `conf.modules.d/` exists on disk
    with a handful of extra per-feature `.conf` files (php, wsgi, cgi,
    dav, …) — those are pulled in via `conf.d/*.conf`, not
    `conf.modules.d`. Debian family (`debian`, `raspbian`, `ubuntu`)
    ships `etc/apache2/apache2.conf`, which instead does
    `IncludeOptional mods-enabled/*.load` +
    `IncludeOptional mods-enabled/*.conf` +
    `IncludeOptional conf-enabled/*.conf` — the
    `mods-available`/`mods-enabled` + `a2enmod` symlink model. `alpine`
    is its own third shape: `etc/apache2/httpd.conf` (RPM-style
    filename) directly under `etc/apache2/` (Debian-style dirname),
    with a flat `conf.d/` and no `mods-available` at all. A script
    branching on Apache config layout must key off packaging family
    (`rpm` vs `deb` vs `alpine`), never off `httpd` vs `apache2` as a
    stand-in for distro, and alpine needs its own branch, not a fallback
    to either.
  - **nginx is identical across every distro casjay-base ships** —
    `alpine`, `centos`, and `debian` all place byte-identical
    `nginx.conf` at `etc/nginx/nginx.conf`, with the same
    `include /etc/nginx/conf.d/*.conf`, `include
    /etc/nginx/vhosts.d/*.conf`, and `include
    /etc/nginx/services.d/*.conf` directives and the same
    `global.d/`/`vhosts.d/`/`conf.d/`/`services.d/` subdirectory set.
    A distro-layout check for nginx is unnecessary — Pattern A alone
    (a live signal, e.g. a marker file under `global.d/`) is enough;
    there is no Pattern B branching to write.
  - **Postfix is likewise path-identical across distros** —
    `etc/postfix/main.cf` in the same location with the same content
    in `alpine`, `centos`, and `debian`, including the exact line
    `smtpd_banner = CasjaysDev Satellite Server` and
    `inet_interfaces = all` / `inet_protocols = all` — this is the
    literal source of the `pbx/install.sh` `smtpd_banner` check quoted
    above; there is no per-distro path split to account for, only the
    live-signal check.
  - **fail2ban's `jail.local` exists at the identical path on all seven
    distros** casjay-base ships (`alpine`, `arch`, `centos`, `debian`,
    `fedora`, `raspbian`, `ubuntu`) — same `etc/fail2ban/jail.local`
    path alongside packaged `jail.conf`/`jail.d/`/`action.d/`/
    `filter.d/` everywhere. This is the literal source of the
    `pbx/install.sh` `[ -f /etc/fail2ban/jail.local ]` check quoted
    above — a Pattern-A-only case for existence, no Pattern B needed
    for path.
  - **`jail.local`'s content, by contrast, is not identical — `md5sum`
    across all seven splits into four distinct variants**:
    `{centos, fedora}` share one hash, `{debian, raspbian, ubuntu}`
    share a second, and `alpine`/`arch` are each their own. This is
    exactly why `pbx/install.sh` treats the file's mere *existence* as
    the signal, never its content — the four variants agree on the
    part that matters (every jail entry sets `action = shorewall` in
    `[DEFAULT]`, i.e. "route through the shorewall firewall action
    already configured on this host," which is the actual policy the
    existence check is protecting from being silently overridden) and
    differ only in distro-specific plumbing: each variant's
    `[INCLUDES] before = paths-{distro}.conf` line names a different
    `fail2ban` paths file (`paths-fedora.conf` — used by both `centos`
    *and* `fedora`, another RPM-family-but-not-quite-transitive case;
    `paths-alpine.conf`; `paths-arch.conf`; `paths-debian.conf` — used
    by `debian`/`raspbian`/`ubuntu`), and each jail's `logpath` tracks
    the same per-distro log locations already documented above: sshd
    at `/var/log/secure` (centos/fedora) vs `/var/log/auth.log`
    (everyone else); apache at `/var/log/httpd/*error_log`
    (centos/fedora/arch) vs `/var/log/apache2/*error_log` (alpine/
    debian/raspbian/ubuntu); postfix at `/var/log/maillog`
    (centos/fedora) vs `/var/log/mail.log` (everyone else).
    `mysqld-auth`'s `/var/log/mysql/mysql.log` is the one logpath that
    doesn't split by family — it's the same on every distro that ships
    it, package-family split or not.
  - **php-fpm's pool config is content-identical on the one directive
    that matters, across every packaging shape** — `listen =
    127.0.0.1:9000` (plus `listen.backlog = 511` and
    `listen.allowed_clients = 127.0.0.1`) appears verbatim in
    `centos`/`fedora`/`arch`'s `php-fpm.d/www.conf`, `debian`'s
    `php/8.2/fpm/pool.d/www.conf`, and `alpine`'s
    `php8/php-fpm.d/www.conf` — a deliberate departure from the
    php-fpm package default (a Unix socket, not a TCP listen). A
    script that needs to detect "casjay-base already configured
    PHP-FPM" can grep the resolved pool file for this `listen` line as
    a Pattern-A live signal, once it has located the file via the
    packaging-family path split documented two bullets up.
  - **samba's `smb.conf` and proftpd's `proftpd.d/tls.conf` are both
    byte-identical across all seven distros** (`md5sum` matches on
    every copy) — `smb.conf` sets `workgroup = WORKGROUP`,
    `server string = %h`, and shares named `tmp`/`backups`;
    `tls.conf` sets `TLSEngine on`, `TLSRequired off`,
    `TLSProtocol TLSv1 TLSv1.1 TLSv1.2`, `TLSVerifyClient off`, and
    points `TLSRSACertificateFile`/`TLSRSACertificateKeyFile` at
    `/etc/letsencrypt/live/domain/{fullchain,privkey}.pem`. Neither
    needs a distro branch at all — Pattern A only, one shared path.
  - **`etc/ssh/sshd_config` is likewise byte-identical across all
    seven** — same hash on every copy, confirming (independently of
    path) the same finding already made against the live host in an
    earlier pass. Distinctive, non-default lines a Pattern-A check
    could key off: `PermitRootLogin yes` (upstream default is
    `prohibit-password`) and `MaxSessions 99999` (upstream default is
    `10`) — either is a value no stock `sshd_config` would carry, so
    either alone is enough to detect "this host's sshd config is
    casjay-base-provisioned" without needing a full-file compare.
  - **php splits three ways, by packaging family.** RPM family
    (`arch`, `centos`, `fedora`) ships `php-fpm.conf` + `php-fpm.d/`
    directly under `etc/` (arch additionally nests `php.ini` under
    `etc/php/`), unversioned. Debian family (`debian`, `raspbian`,
    `ubuntu`) ships a version-numbered tree,
    `etc/php/{7.3,8.2,...}/{cli,fpm,apache2}/`, each version's pool
    config at `etc/php/{version}/fpm/pool.d/` — a script targeting
    Debian-family PHP-FPM must resolve the installed version directory
    first, it cannot assume a fixed path the way RPM family allows.
    `alpine` merges both traits: version-numbered dirname
    (`etc/php8/`) but RPM-style flat contents inside it
    (`php-fpm.conf`, `php-fpm.d/`, `php.ini` all directly under
    `etc/php8/`, no further per-subversion nesting).
  - **named/bind's `etc/named` vs `etc/bind` split does not follow a
    single RPM/Debian rule — each distro was individually verified,
    not assumed from the others.** `centos` and `arch` both keep
    `etc/named/` minimal: just the 3 package files (`named.conf`,
    `rfc1912.zone`, `root.key`), nothing else. `alpine` mirrors that
    same minimal 3-file set but at `etc/bind/` instead, because
    alpine's `bind` package installs there. `fedora`, despite being
    RPM family like centos, is not the same shape as centos — its
    `etc/named/` merges the 3 package files *together with* a full
    casjay-base zone-data/config tree (`zones/`, `hosted/`, `keys/`,
    `config/`, `common/`, plus `certbot-update.conf`) in the same
    directory; assuming fedora matches centos here would be wrong.
    `debian`/`ubuntu` split the two concerns across two different
    top-level dirs instead of merging them: the real package path
    `etc/bind/named.conf` holds only the top-level file and
    explicitly repoints BIND's data directory away from Debian's
    packaged default —
    `debian/etc/bind/named.conf` line 4 reads
    `directory "/var/named";` (not `/var/cache/bind`, the Debian
    package default) — and the actual zone data casjay-base ships
    lives at the *separate* path `etc/named/{zones,hosted,keys,
    config,common}/`, which is not BIND's package path on this
    family at all.
  - **The `var/named` zone-data half confirms the same file
    references, read directly rather than inferred from names.**
    `debian/etc/named/zones/000-localdomain.zone` declares
    `zone "myserverdomainname" { type master; file
    "master/localdomain.conf"; ... }` — a relative path that,
    combined with the `directory "/var/named"` line above, resolves
    to `var/named/master/localdomain.conf`, and that exact file
    exists and is a full zone template (SOA/NS/A/AAAA/SPF/CAA
    records) using the same `myserverdomainname` placeholder that
    `pkmgr/rhel/scripts/min.sh` substitutes via `sed`. `fedora`'s
    `etc/named/zones/zone.primary.conf` similarly declares
    `file "master/template.zone"`, and `fedora/var/named/master/
    zone.template` exists as that data, itself `$INCLUDE`-ing
    `/etc/named/hosted/host.conf` and `/etc/named/common/*.inc` —
    the same `etc/named/{hosted,common}` subtree fedora keeps merged
    in-place (previous bullet) rather than split out like debian's.
    `centos`, `arch`, and `alpine` — the three with minimal 3-file
    named/bind config — have no `var/named` tree at all; only the
    distros whose `etc` config actually references a zone `file`
    outside itself (`debian`/`ubuntu`, `fedora`) carry the matching
    `var/named` data.
  - **Apache's log directory name matches its own package name, split
    exactly like the `etc/httpd` vs `etc/apache2` split already
    documented above** — `httpd`-named distros (`arch`, `centos`,
    `fedora`) log to `var/log/httpd/`; `apache2`-named distros
    (`alpine`, `debian`, `raspbian`, `ubuntu`) log to
    `var/log/apache2/`; every one of the seven carries the same
    `webmail_log` filename inside that directory regardless of which
    parent name it uses.
  - **The web docroot path is a three-way split, verified per
    distro, not paired off by packaging family the way `etc/httpd`
    was.** `centos`, `fedora`, `debian`, `raspbian`, and `ubuntu` all
    use `var/www/html/`, with the identical subdirectory set
    `{default,vnstat,sysinfo,munin}` and an identical
    `default/info.php` file — RPM and Debian family agree here even
    though they disagree on the config path. `alpine` instead uses
    `var/www/localhost/htdocs/` — OpenRC-apache's own default docroot
    — carrying the same four subdirectory names underneath it.
    `arch` carries no `var/www` directory at all — casjay-base
    provisions no default docroot for arch, unlike every other distro
    it ships.
  - **`var/log/maillog` and `var/log/secure` sit at the identical
    path on all seven distros**, and `var/lib/system-scripts/{run,
    log}/` (empty placeholder directories, `.keep` only, verified
    directly — no hidden content) likewise exists identically
    everywhere — two more Pattern-A-only cases: a script can check
    for these without any per-distro branching.
  - **A full sweep of every remaining top-level `etc/**` subsystem**
    (`shorewall`, `shorewall6`, `docker`, `snmp`, `tor`, `rsync.d`,
    `certbot`, `cockpit`, `munin`, `cron.d`, `logrotate.d`, `skel`,
    `mysql`, `casjaysdev`, `apt`, `dnf`, `sysconfig`/`selinux`/`pki`,
    `default`, `conf.d`) — content-hashed, not path-inferred — falls
    into three groups:
    - **Byte-identical everywhere they ship, no branching needed at
      all**: `shorewall`/`shorewall6` (43/40 files, same hash on all
      seven), `docker`, `snmp`, `tor`, `rsync.d`, `certbot`, and
      `cockpit` — each a single shared config regardless of distro.
    - **Same file set, near-identical content, with small
      deliberate per-distro substitutions** — verified by diffing
      each pair, not assuming from the matching filenames: `munin`'s
      `plugin-conf.d/munin-node` differs only in
      `env.amavislog` (`/var/log/mail.log` vs `/var/log/maillog`,
      tracking the same maillog-path split as fail2ban above) and its
      package-manager section header (`[yum*]` on centos vs `[dnf*]`
      on fedora — fedora again breaking the RPM-family pattern, same
      as `etc/named`); `logrotate.d/named` differs only in the log
      target path (`/var/cache/bind/data/named.*` on alpine vs
      `/var/named/data/named.*` elsewhere), matching each distro's
      own BIND data-directory choice documented above; `skel`'s
      `.config/bash/aliases/00-default.lin` differs only in which
      package-manager alias it defines (`alias yum='sudo yum '` vs
      `alias dnf='sudo dnf '`) — fedora is the one RPM-family distro
      using the dnf variant, again not transitively matching centos.
    - **`cron.d`'s job set differs per distro, but by role, not by
      random drift** — every distro ships the same *shared* jobs
      (`certbot`, `clean-system`, `dhparam`, `fun-stuff`, `munin`,
      `network_check`, `process-check`, `run-os-update`,
      `tor-hostname`, `update-resolver`) plus exactly one
      package-manager-update job named after that manager
      (`apk-update` alpine, `pacman-update` arch, `yum-update`
      centos, `dnf-update` fedora, `apt-update` debian/ubuntu) — and
      the two Raspberry Pi distros (`raspbian`, and, oddly,
      `debian` — not `ubuntu`) additionally carry `check-network`,
      `rpimonitor`, and `update-rasbian`/`update-raspbian`. A script
      enumerating expected cron jobs must key off packaging family
      for the update job and must not assume `debian` and `ubuntu`
      carry the same job set just because they share a packaging
      family — `debian` here also carries raspbian-labelled jobs.
    - **`sysconfig`/`default`/`conf.d` are the same underlying file
      set — `webalizer`, `kernel`, `network`, `system-scripts.sh`,
      `network-scripts/ifcfg-eth0.sample` — under three different
      directory names, one per packaging family, with byte-identical
      content in every copy verified (`network` and `kernel` hashed
      identically across all seven).** `centos`/`fedora` use
      `etc/sysconfig/` (plus `selinux`/`pki` extras unique to that
      family — `etc/selinux/config` and
      `etc/pki/ca-trust/source/anchors/CasjaysDev.crt`, neither
      present anywhere else); `arch`/`debian`/`raspbian`/`ubuntu` use
      `etc/default/`; `alpine` uses `etc/conf.d/`. The directory
      *name* is the packaging-family signal here — the file *content*
      inside it never needs a per-distro branch once the right
      directory has been picked.
    - **`mysql`, `casjaysdev`, and `apt` ship only on the Debian
      family** (`debian`/`raspbian`/`ubuntu`) — `mysql/my.cnf` is
      byte-identical across all three; `apt/apt.conf` is
      byte-identical between `debian` and `ubuntu` (raspbian adds its
      own `sources.list.d/{raspi,rpimonitor}.list`, matching its
      extra cron jobs above); `casjaysdev/updates/versions/*.txt`
      names differ per distro (`ubuntu.txt`, `raspbian.txt`) — this is
      the same install-tracking metadata already excluded below as a
      layering signal, not new information. `dnf/dnf.conf` ships on
      all three RPM-family distros, but `arch/etc/dnf/dnf.conf`
      is vestigial — arch's actual package manager is `pacman`, not
      `dnf`, so this file exists in the tree without a corresponding
      package or use, unlike `centos`/`fedora` where dnf is the real
      package manager. A script must not assume `arch/etc/dnf/`
      implies dnf is installed or usable on arch.
- **There is no general-purpose "config is in place" marker.**
  `/etc/casjaysdev/**` is pkmgr's own install-tracking metadata
  (`updates/versions/*.txt`, motd/legal banners) written as a side
  effect of `min.sh`'s bootstrap — it says a bootstrap ran, not that any
  particular subsystem's config is safe to treat as authoritative. Don't
  key config-layering logic off it; use Pattern A or B, scoped to the
  subsystem actually being installed.
- **Never** ship a generator step that rewrites file *contents* per distro
  the way `casjay-base`'s own bootstrap does — that pattern belongs to
  OS-provisioning (`pkmgr/{distro}/scripts/min.sh`), not an installer.
  `install.sh` never writes into a casjay-base checkout and never needs
  one present on disk.

## PART 6 — README.md Canon

Same section order and emoji-header convention as the rest of the
claudemgr family, adapted to a single-script install:

1. 🚀 Welcome / one-line description
2. 📖 Description — what `{Name}` is and what this repo installs
3. ⚡ Installation — the two invocation forms from PART 0
4. ⚙️ Configuration — every `{NAME}_*` env var, with defaults, in a table
5. 🔧 Usage — flags (`--help`, `--uninstall`, …)
6. 📁 Paths — config/log/state directories the script writes to
7. 🔒 Security — what runs as root, what credentials are generated
8. 📋 Requirements — supported distros/families
9. 👤 Author

Facts in the README (defaults, paths, flags) must match `install.sh`
exactly — verified as part of PART 7.

## PART 7 — Verification & Commit

Every unit of work must pass all applicable local verification gates before commit, regardless of task type or files changed. Fix failures and rerun the affected gates until they pass; CI being absent or filtered never waives local verification.
A project built from this template is incomplete until every applicable requirement in this AI.md is implemented, every specified test and validation gate passes, and every applicable final checklist item is complete. A failed test or gate blocks commit. Never delete, skip, weaken, or bypass a test or gate just to make it pass; fix the implementation or a demonstrated defect in the test/spec while preserving the intended coverage. Commit only after all required checks and checklist items pass.


Before every commit:

1. `bash -n install.sh` — syntax check.
2. `script-lint install.sh` (fallback: `shellcheck install.sh`) — zero
   violations.
3. Idempotency check — run `install.sh` twice in a disposable
   container/VM; second run must exit 0 with no unexpected changes.
4. Cross-check every `{NAME}_*` variable referenced in `install.sh`
   appears in the README's Configuration table, and vice versa.
5. Cross-check every flag handled in the `case`/flag-parsing block is
   documented in both `--help` output and the README.
6. Write `{dir}/.git/COMMIT_MESS` from the actual diff (a subject that names the actual change, never a status line such as "all todo items completed"), re-read it against
   the diff, then `gitcommit --dir {dir} all`.

A check of a script never writes to the live system. No AI action, script, test or build step creates, overwrites, moves or deletes a file under a system path: `/usr`, `/bin`, `/sbin`, `/lib`, `/lib64`, `/etc`, `/var`, `/opt` or `/boot` (on current systems `/bin`, `/sbin` and `/lib` are symlinks into `/usr`, so a write to `/bin/x` replaces `/usr/bin/x`). Outside the project directory and the project temp tree (`${TMPDIR:-$HOME/.local/tmp}`) nothing is written unless the task names that path; the product's own install on a person's machine is its install path, never AI or development work. A test that needs a fake command (`uname`, `curl`, `git`, a mock server) writes it ONLY into a directory it created with `mktemp -d` under the project temp tree, puts that directory first on `PATH` for the child process alone, and removes it on exit. Every such script starts with `set -u` and checks the directory before its first write: it is non-empty, it is an existing directory, and its resolved path (`realpath`) lies under the project temp tree, never `/`, `/usr`, `/bin` or `/etc`; a failed check aborts before any write. A system file reported as modified (`rpm -V`, `dpkg -V`) is reported to the user at once and never repaired silently.

### Project Memory (`.claude/memory/`)

Same convention as other claudemgr families: one markdown file per
durable topic (e.g. `service-quirks.md` for install gotchas discovered
after shipping), YAML frontmatter, indexed from a `MEMORY.md`, committed
(never gitignored), same credential-masking rule as everywhere else.

## PART 8 — Examples (from real repos)

- **`scriptmgr/netbird`** — the lean end of the spectrum: POSIX `sh`,
  `__`-prefixed functions, `NB_`-prefixed vars, a `##@Version` header, a
  flat single-script layout, no shared-functions dependency.
- **`scriptmgr/pbx`** — the heavy end: bash, `PKG_*` package-name map,
  `skip_if_done`/`mark_done` idempotency state in
  `/var/lib/pbx/install_inventory`, 32 management scripts installed to
  `/usr/local/bin/pbx-*`, incus-container test workflow, a `/health` JSON
  endpoint.
- **`pkmgr/template/scripts/{debian,arch}.sh`** — the distro-abstraction
  reference: `test_pkg`/`install_pkg`/`remove_pkg` wrapping the native
  package manager, a three-tier shared-functions sourcing fallback
  (local → system path → remote `curl` fetch).
