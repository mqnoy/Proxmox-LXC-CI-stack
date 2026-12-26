# ansible spec

Every requirement is a row with an id. Agents build against approved rows; commits cite the ids they serve. `pullboard spec check` lints this file.

Statuses: approved = decided · draft = proposed · pending = open question · fact = true today · wont = won't build, decided and kept · retired = no longer applies, kept. Ids are permanent: never delete or renumber a row. Tiers: must · aim.

Write each requirement as one row under its section, in this format. The fence keeps the example out of the spec, so no placeholder id is ever committed; your own rows go below, outside it.

```text
- G1 [draft, must] The first thing the client needs, in one line. | gate: the test that proves it
- K1 [draft, must] A constraint, e.g. runs locally with no account. | gate: review
```

## G · Goals: what the client asked for
- G1 [draft, must] Provision Go, Node.js, and Playwright Chromium toolchains for GitLab runner shell executor | gate: review
- G2 [draft, must] Persist systemd-logind LXC override, MTU 1420, and postgres role | gate: review
- G3 [draft, must] Provision GitHub Actions runner with ARM image build (QEMU/Buildx/Podman), GHCR push, and OCI deployment tools | gate: review
- G4 [draft, must] Provision and configure PostgreSQL 19 LXC container (postgres-19) with bootstrap and systemd-logind fixes | gate: review

## K · Constraints
