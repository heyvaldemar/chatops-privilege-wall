# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.3.21] - 2026-12-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:12da7194e45b…` to `sha256:6f1ea4f51093…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.20] - 2026-12-17

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:758d04216452…` to `sha256:8451adc2cf05…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:cb7bf507198e…` to `sha256:12da7194e45b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.19] - 2026-12-11

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:8771d62653c0…` to `sha256:cb7bf507198e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.18] - 2026-12-09

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:1e1f6334529d…` to `sha256:758d04216452…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:8301d6f60957…` to `sha256:8771d62653c0…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this repository's CI.** A test script had `grep -q` at the end of a pipe under `pipefail`: `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race (ShellCheck SC2337). It now reads the whole stream. The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.3.17] - 2026-11-25

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:8301d6f60957…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.16] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.15] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.3.14] - 2026-11-06

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:7984cf56cead…` to `sha256:1e1f6334529d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.13] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.12] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.11] - 2026-10-30

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:8bcfa47b04b8…` to `sha256:7984cf56cead…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.10] - 2026-10-27

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:bf12ecc0bea3…` to `sha256:8bcfa47b04b8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.9] - 2026-10-23

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:c50ccfb66e5c…` to `sha256:bf12ecc0bea3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.8] - 2026-10-22

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:2d9aefe2fef0…` to `sha256:c50ccfb66e5c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.7] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.6] - 2026-10-17

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.3.5] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.4] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.3.3] - 2026-10-04

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:2dd78ad5cf13…` to `sha256:2d9aefe2fef0…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.2] - 2026-10-02

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:79e7a9b9ff1c…` to `sha256:2dd78ad5cf13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.1] - 2026-09-26

### Changed

- **The read timeout also answers to `TRAEFIK_READ_TIMEOUT`**, the name every
  Traefik stack in the fleet takes. When set it wins; `WALL_REQUEST_TIMEOUT`
  keeps working, and with neither set the default is still 60s.

## [1.3.0] - 2026-09-26

### Added

- **The write and idle timeouts on Traefik's HTTPS entry point can be set from `.env`.**
  `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT` join `WALL_REQUEST_TIMEOUT`,
  which already set the read timeout, and default to Traefik's own values (0s,
  180s), so nothing changes unless you set them. The same variables now exist in
  every Traefik stack in the fleet, after a user of the
  [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
  asked for a way to tune them without replacing the whole command.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.2.3] - 2026-09-22

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:1a63a53928ce…` to `sha256:79e7a9b9ff1c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.2] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.1] - 2026-09-18

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:7415fbc3c9e4…` to `sha256:1a63a53928ce…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.0] - 2026-09-12

### Added

- **`canary.sh`, and a worker that knows a probe from an incident.** A
  privileged endpoint nobody checks is one you find out about on the day it
  matters, and this one cannot be checked by doing anything: every action it can
  perform is an action nobody asked for. So it is checked by being refused,
  twice, at the two gates that must never stop working. One probe uses an id
  that is not on the operator list. The other uses an id that is, with a token
  nobody issued, which means it has to pass the operator list to reach the gate
  it tests.

  Both refusals are the check passing. The worker logs them and does not
  announce them, because two messages a day saying nothing happened is how a
  channel stops being read, and a channel nobody reads is where the refusal that
  mattered goes to die. The skip prints its own line, so the path taken is
  visible rather than assumed.

  `CANARY_ID_PREFIX` decides what counts as a probe. It is a prefix rather than
  an id so the probe identities stay in `canary.sh` instead of being copied into
  configuration to drift apart from it.

  **And the id has to be unmistakable.** In the system this pattern comes from,
  the canary's entry looked exactly like a colleague's and sat under a comment
  naming three people. During a tidy-up the list was read as stale and the entry
  was deleted with the genuinely dead ones. The health check broke that night,
  and the first anybody saw of it was two refusal cards at one minute past
  midnight. The canary now says precisely that when its own id is missing,
  rather than failing vaguely: *"is not in ALLOWED_USER_IDS, so this probe
  stopped at the operator list and never reached token validation."*

  A junk argument to `canary.sh` is rejected with exit 2 rather than ignored.
  Ignoring it would run a probe nobody asked for and then report success for it.

- Two scenarios, which are one test in halves: the canary's refusal is not
  announced, and an ordinary refusal still is. Proving only that the canary is
  quiet cannot tell a working exemption from a notifier that has stopped working
  altogether. Eighteen scenarios now.

## [1.1.0] - 2026-09-11

### Added

- **`update.sh`, and a CI run that upgrades rather than starts fresh.** A
  deployed host had no way to move between release tags, and CI proved only
  that the current release boots on empty volumes. Neither says anything about
  what a deployed host actually does, which is `git pull && docker compose
  up -d` over a token store and a queue the previous release wrote.

  The script refuses to cross a major version unattended, refuses to run over
  local changes, and names any variable that became required since your version
  before anything has moved. It waits for the worker to report healthy before
  calling the update finished: the worker is judged by its queue loop, and one
  that comes back unable to read its queue leaves every button silently doing
  nothing while `up -d` returns 0 over it.

  CI now starts the previous release on this project's volumes first, waits for
  it to be healthy, and stops it keeping the volumes, so the ordinary `up -d`
  that follows is an upgrade and every check after it judges an upgraded stack.

## [1.0.0] - 2026-09-11

### Added

- **A wall between a chat button and the privilege it triggers.** The usual
  build is one container that listens for the click and holds a Docker socket,
  which makes the most exposed component you run the most privileged one as
  well. A Docker socket is root on the host: anything holding it can start a
  container that mounts `/`, and `:ro` on the mount changes nothing because the
  API is the same API either way.

  Two containers here. The `edge` listens and can do nothing else: no socket, no
  host mounts, no credentials, a read-only filesystem, every capability dropped,
  and a network declared `internal: true` so it has no route out. Its entire
  vocabulary is "write a file into the queue directory". The `worker` reads that
  directory, judges, and acts. It has no inbound path at all: nothing published,
  no port, and it is not on the network the edge is on.

  The two share one volume and nothing else. A directory is the channel on
  purpose, because there is nothing in a directory that can carry more authority
  than a filename.

- **Only declared fields cross.** `FORWARD_FIELDS` names them, each is
  stringified and truncated, and everything else in a request stops at the edge.
  The privileged side never sees an object it did not ask for.

- **An empty operator list means nobody.** Written the natural way, `if ALLOWED
  and user not in ALLOWED`, an empty list stops meaning "nobody" and starts
  meaning "skip the check". That shipped in the system this template comes from,
  the list was empty the whole time, and nothing had gone wrong only because
  nobody had tried.

- **A refusal names the id and is announced where it can be seen.** An action
  was once refused because the id recorded for an operator was not that
  operator's id, and the log named the human rather than the one value that
  could be compared against the list. Separately, three operators clicked
  against a stale allowlist, all three were refused, and all three saw nothing:
  the reply in an HTTP response is one copy, visible to one person, in a place
  the worker cannot read back.

- **A refused action gives the buttons back.** Tokens are spent on use so one
  message cannot be actioned twice, which also meant a declined action left a
  message with no buttons and a green tick. A refusal restores them and says
  plainly that nothing happened.

- **Actions are judged by exit code, not by output.** Reading the last line and
  calling it the result renders every refusal as a success.

- **The worker is judged by its queue loop.** The heartbeat is written in the
  loop that has to be alive for a button to mean anything, so a healthcheck
  cannot call a deaf worker healthy. `HEARTBEAT_MAX_AGE` defaults above
  `ACTION_TIMEOUT`, because the loop writes the heartbeat between requests and a
  shorter window would report a healthy worker as dead every time somebody
  restarts something sizeable.

- **Caps on what an open endpoint can cost you.** `MAX_BODY`, `FIELD_MAX`, and
  `MAX_QUEUE`, which answers 503 rather than writing: an open endpoint plus a
  stopped worker is otherwise a full disk.

- **A request is published by a rename.** It is written as `.tmp` and renamed to
  `.req`, so the worker never reads a half-written file, and it is unlinked
  before the action runs, so a worker that dies part way through does not replay
  it on the next start.

- `tests/e2e-privilege-wall.sh`, sixteen scenarios against a running stack, run
  by CI. The design's claims are negative ones and a negative claim nobody tests
  is a comment.


[Unreleased]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.21...HEAD
[1.3.21]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.20...v1.3.21
[1.3.20]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.19...v1.3.20
[1.3.19]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.18...v1.3.19
[1.3.18]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.17...v1.3.18
[1.3.17]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.16...v1.3.17
[1.3.16]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.15...v1.3.16
[1.3.15]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.14...v1.3.15
[1.3.14]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.13...v1.3.14
[1.3.13]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.12...v1.3.13
[1.3.12]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.11...v1.3.12
[1.3.11]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.10...v1.3.11
[1.3.10]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.9...v1.3.10
[1.3.9]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.8...v1.3.9
[1.3.8]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.7...v1.3.8
[1.3.7]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.6...v1.3.7
[1.3.6]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.5...v1.3.6
[1.3.5]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.2.3...v1.3.0
[1.2.3]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/heyvaldemar/chatops-privilege-wall/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/heyvaldemar/chatops-privilege-wall/releases/tag/v1.2.0
[1.1.0]: https://github.com/heyvaldemar/chatops-privilege-wall/releases/tag/v1.1.0
[1.0.0]: https://github.com/heyvaldemar/chatops-privilege-wall/releases/tag/v1.0.0
