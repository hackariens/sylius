# AGENTS.md

Sylius site template. Infra/config only. The Sylius app is generated into
`apps/` (gitignored) and runs under Docker Swarm via `lampy/`
(external checkout, gitignored).

## Prerequisites

- `task` (go-task)
- Node 24 (`.nvmrc`)
- Docker (+ Swarm)
- `lampy` repo at `./lampy`
- host `sylius.traefik.me` resolving (traefik.me)

## Setup

```sh
cp .env.example .env
task set-env-ids          # writes UID/GID into .env
task exec                 # copysql, pull images, create apps, deploy, wait
task install-first        # composer install in apps/ (if not already)
```

`task exec` is the full bootstrap. Individual steps: `task create:apps`,
`task getapacheconf`, `task deploy`, `task waiting`.

Git hooks: `task hooks:install` (`.githooks/`: pre-commit lint,
commit-msg conventional commits).

## Run / inspect

- `task shell` - shell in `www` container (stack `{{.PROJECT_NAME}}`).
- `task cmd COMMAND="..."` - exec in `www`.
- `task composer:exec CMD="..."` - composer in apps.
- `task ls` - list stacks/services.
- `task remove` - tear down stack.

## Tests

- Lint all: `task lint:all` (yml, md, action, docker). Needs `npm install`.
- E2E: Cypress against `https://sylius.traefik.me`
  (`cypress.config.js` loads `.env`).
  `npx cypress run` or `npx cypress run --spec cypress/e2e/spec.cy.js`.
  Requires running stack.

## Boundaries (do not commit)

- `apps/`, `lampy/`, `conf/apache2/`
- `docker-compose-*.yml` except `docker-compose-lampy.yml`
- `.env`
- `taskfiles/` is a git submodule (koromerzhin/taskfiles). Edit upstream.

DB init: `database_init/01_sylius.sql` (creates `sylius_bdd`/`sylius`).

## Notes

- Task names have no `sylius:` prefix (refactored from older `sylius:*`).
- CI uses ubuntu-26.04, Node from `.nvmrc`, lampy ref 6.1.1.
- Branches `main`/`develop`.
- `conf/php.ini-development` is mounted into the container.
