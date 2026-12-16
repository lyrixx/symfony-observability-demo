# AGENTS.md

Instructions for AI agents working on this project.

This is a Symfony application. `composer.json` gives the versions of Symfony and
PHP. `symfony.lock` lists the recipes that ran. Check both before you assume
that a package is installed.

## Fundamental rule: never run PHP/Composer on the host machine

Everything goes through the `builder` container, via Castor:

```bash
castor builder -- bin/console cache:clear    # one-off command
castor builder -- bin/console make:migration # one-off command
```

Host prerequisites only: Docker, Bash, Castor.

## Essential commands

```bash
castor start                                 # build + install + up + migrate + provision
castor stop                                  # stop the stack
castor logs [--service=service]              # logs (frontend, postgres, vector, ...)
castor app:install                           # composer install + qa:install
castor app:db:migrate                        # Doctrine migrations (alias: castor migrate)
castor app:provision                         # (re)provisions the Kibana/Redash dashboards (Grafana: files)
castor pg -- select 1                        # one-off query against PostgreSQL (alias: castor postgres)
castor about                                 # list every URL exposed by the stack
castor media                                 # regenerate the README screenshots (needs Node.js on the host)
```

Docker:

```bash
castor docker:build [--service=service]
castor docker:up [--service=service]
```

## Castor contexts

The context changes how tasks are executed (`APP_ENV`, compose files, etc.):

```bash
castor --context=test qa:phpunit             # APP_ENV=test, for tests
castor --context=ci ...                      # like test, tuned for CI
```

Always run tests and anything touching the database with `--context=test`.
Without option, the `default` context applies. The test database needs
migrating once (after a fresh checkout, or after a new migration is added):
`castor --context=test app:db:migrate`.

## Stack

- Symfony app at the repo root (docroot = `public/`)
- PostgreSQL 18: user/pass/db = `app`/`app`, `DATABASE_URL` already configured
- nginx + php-fpm (service `frontend`), Traefik router, HTTPS on `<root_domain>` (see `castor.php`)
- Observability stack: Vector collects every log record and fans it out to
  Elasticsearch (+ Kibana), Loki (+ Grafana) and ClickHouse (+ Redash)
- Each of Kibana/Grafana/Redash has a pre-provisioned "Observability overview"
  dashboard: Grafana is file-based provisioning
  (`infrastructure/docker/services/grafana/`), Kibana and Redash are
  provisioned via `bin/console app:provision-dashboards`
  (`src/Command/ProvisionDashboardsCommand.php`, idempotent), run inside the
  `builder` container by `castor app:provision` so it can reach them by
  their plain Docker hostname (no `/etc/hosts`, no router, no TLS — needed
  for this to work in CI). Grafana and Kibana need no login; Redash:
  `admin@observability.test` / `observability`. The homepage's "Explore"
  links point straight at these dashboards, not at the tools' bare root.
  The homepage also embeds two panels of the Grafana dashboard in iframes,
  by panel id (`GF_SECURITY_ALLOW_EMBEDDING`).

## Frontend

Assets are managed by Symfony AssetMapper, not Node/yarn: the entrypoint is
`assets/app.js`, wired into `templates/base.html.twig` via
`{{ importmap('app') }}`. To add a JS/CSS package:

```bash
castor builder -- bin/console importmap:require <package>
```

## QA — before considering a task done

Tools run inside the builder.

```bash
castor qa                                    # everything: cs + phpstan + twig-cs + phpunit
castor qa:cs [--dry-run]                     # PHP-CS-Fixer (.php-cs-fixer.php)
castor qa:phpstan [-b] [--fix]               # PHPStan level 6 (phpstan.neon)
castor qa:twig-cs [--dry-run]                # Twig-CS-Fixer
castor qa:phpunit                            # PHPUnit (needs the test DB migrated, see above)
```

After any PHP/Twig code change: `castor qa:cs --dry-run`, `castor qa:twig-cs --dry-run`,
`castor qa:phpstan`, then `castor --context=test qa:phpunit`.

## Conventions

1. **Never invoke `docker compose` by hand**: use the `docker_compose()` /
   `docker_compose_run()` functions from `.castor/docker.php` to write new tasks.
2. **Never hardcode ports or project names**: git worktree support automatically
   isolates project/volumes/ports. Use `variable('project_name')` etc.
3. New recurring task? Make it a Castor task (`castor.php` or `.castor/*.php`),
   not a shell script.
4. QA tool dependencies live in `tools/<tool>/composer.json`
   (not in the root `composer.json`).

## Installing packages

Before writing infrastructure code or adding a third-party library, check
whether a Symfony component does the job: Lock, Cache, HttpClient, Mailer,
Messenger, Scheduler, RateLimiter, Workflow... Usually there is one, and
`castor builder -- composer require` installs it.

## Configuration

- Since Symfony 8.2, each component is configured at its own root key:
  `messenger:`, `cache:`, `mailer:`, `validation:`... not under `framework:` as
  in older versions.
- `config/reference.php` describes every option of the installed bundles, and
  `config/schema.json` is their JSON schema, which editors use and `lint:yaml`
  checks when `opis/json-schema` is installed. Both are regenerated when the
  container is rebuilt in debug mode. Read them instead of guessing an option.
- Prefer attributes to configuration files: `#[Route]`, `#[IsGranted]`,
  `#[AsCommand]`, `#[AsEventListener]`, `#[AsMessageHandler]`, `#[Autowire]`,
  `#[Target]`... Services are autowired and autoconfigured, so a service
  definition in YAML is the last resort.
- Map request data with `#[MapRequestPayload]` and `#[MapQueryString]` on the
  arguments of an action. These attributes deserialize and validate the data,
  unlike `json_decode()`.
- `.env` is committed and contains default values only. Secrets go in
  `.env.local`, which is ignored by git, or in the vault
  (`castor builder -- bin/console secrets:set`).

## Running the app

- Run every command through the `builder` container (see above): it reaches
  the other services by their Docker hostname. `castor start` starts the
  stack.
- There's no need to clear the cache in dev: the kernel rebuilds what changed.
- When something fails, read `var/log/dev.log` and the profiler (`/_profiler`
  lists the last requests) before changing code.
- Makers (`castor builder -- bin/console make:*`) ask for missing arguments,
  and a non-interactive shell then waits forever. Pass all the arguments, with
  `--no-interaction`.

## Tests

Run PHPUnit with `castor --context=test qa:phpunit`. Extend `WebTestCase` to
test HTTP requests and `KernelTestCase` to test services. These helpers replace
a lot of setup code:

- `$client->loginUser($user)` instead of submitting a login form;
- `MessengerAssertionsTrait`: a message sent to an async transport isn't handled
  during a test. Call `consumeQueuedMessages()` and check what the handler did,
  such as the email it sent, or the handler stays untested;
- `#[UseRecord]` to record HTTP exchanges once and replay them, instead of
  calling real APIs;
- `ClockSensitiveTrait::mockTime()` to control the time.

## Writing

These rules apply to comments, commit messages, docs and anything written for
the team:

- Write plain, factual English, because many readers aren't native speakers.
  Write one idea per sentence and use verbs in their everyday sense. Repeat the
  noun instead of using a pronoun that makes the reader look back.
- State facts, not how good they are. Avoid words like "robust", "seamless",
  "powerful" or "simply", exclamation marks and emoji.
- Start with what changes for the reader, then explain why. Don't repeat what
  the code or the diff already shows.
- Use commas, colons and parentheses, not em-dashes.
- A commit message says what changed in one line, plus a sentence or two when
  the reason isn't obvious.

## Code

- Write a comment only for what the code can't say, such as a reason, a
  reference to a spec or a non-obvious constraint. Don't narrate the code.
- Don't set an option to its default value. `config/reference.php` shows the
  defaults.
- Fix a bug by writing a test that reproduces it first.
- Keep the diff to what the task needs: no unrelated renames, reformatting or
  refactoring.

## When a package gets in the way

These rules apply to bugs, missing features, slow code paths and APIs that make
the app write boilerplate, in Symfony or in any other package:

- Before you write a workaround, check that the problem is real. Reproduce it in
  a few lines, compare the installed version with the latest release, and
  search the issues and pull requests of the project.
- For a performance issue, measure it first, with the profiler or a benchmark,
  and keep the numbers.
- Keep the workaround small. Link the workaround to the upstream issue or pull
  request in a comment, so that it can be removed after the fix is released.
- Offer to report it upstream. Draft the issue with the reproduction or the
  numbers, or a pull request with a test when the fix is clear. Ask before
  posting anything, since it is published under the name of the person you
  work for.
- Report security issues privately, as the security policy of the project says,
  never in a public issue. For Symfony, see
  https://symfony.com/doc/current/contributing/code/security.html.

## Look it up

Symfony's APIs change between versions, and what you remember may be outdated.
The application can tell what exists (run `bin/console` through
`castor builder --`):

- `bin/console debug:autowiring <keyword>`: the services you can type-hint;
- `bin/console debug:autoconfiguration <keyword>`: the attributes and interfaces
  that make a class a command, a listener, a voter, a message handler...;
- `bin/console debug:config <root key>`: the configuration as resolved;
- `bin/console debug:router`, `debug:container --env-vars`, `debug:messenger`,
  `debug:event-dispatcher`...;
- `bin/console lint:container`, `lint:yaml config/`, `lint:twig templates/`: to
  catch errors before running;
- `vendor/symfony/<package>/CHANGELOG.md`: what each version added, deprecated
  or removed. Read the sections of the recent versions before you use a
  component;
- the source and the docblocks in `vendor/`;
- https://symfony.com/doc/current/, switched to the version of `composer.json`
  when it differs.
