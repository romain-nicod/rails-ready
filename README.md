# rails-ready

**Repository:** https://github.com/romain-nicod/rails-ready

A Rails 8 application template that starts where a project actually starts —
not where `rails new` leaves you.

It is the base taught at Le Wagon's "AI Software Development" bootcamp
(Sprockets, Bootstrap, Font Awesome, Simple Form, the component stylesheet
layout), plus the dozen things a project reaches for in week two and has to
install by hand every single time: background jobs that actually run
asynchronously, a jobs dashboard, live reload, debugging tools, and a `.env`
that Git does not swallow.

Nothing is imposed. Accounts, permissions, search, file uploads and language
models ship **commented out**, each with its exact setup steps — a project
without accounts should not carry Devise.

## How it works

1. **Generate.** One command, at creation time. The template is a generator,
   not a skeleton frozen in this repository, so it does not rot between
   framework releases.
2. **It sets up the base**: Sprockets over Propshaft, the stylesheet
   architecture, Bootstrap wired through the importmap, Simple Form, a
   `pages#home` root.
3. **It adds what the base leaves out**: jobs that actually run
   asynchronously (`:async` in development, Solid Queue in production), the
   Solid Queue Puma plugin one environment variable away, Mission Control, live reload, `dotenv`, Pry, `httplog`, Faker.
4. **It leaves the rest commented**, with pointers to
   [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md).
5. **You read that document before deploying.** One step is deliberately not
   scripted — see "Structural decisions".

## Stack

Ruby 3.3 · Rails 8.1 · PostgreSQL · Sprockets + SCSS · Bootstrap 5.3 ·
Importmap (no Node) · Turbo + Stimulus · Solid Queue / Cache / Cable.

## Structural decisions

Things you would not guess from the code, and would break by accident.

**Sprockets, not Propshaft.** Rails 8 ships Propshaft; the `bootstrap` gem
needs Sprockets. The two do not coexist — reverting means removing
`sprockets-rails` **and** `sassc-rails` **and** restoring `propshaft`. Half
the change leaves an application that does not boot.

**Solid Queue over Sidekiq.** Sidekiq is a fine library, but it needs Redis:
one more service to run locally, deploy, monitor and pay for. The database is
already there.

**The single-database setup is documented, not scripted.** Each `solid_*`
install copies a schema file into a migration, and that schema changes between
patch releases. Generating it blind would produce a migration that silently
does not match the gem. It takes three minutes by hand and it is the difference
between one billed database and four.

**Active Storage stays, its variants do not.** The bootcamp generates with
`--skip-active-storage` and reinstalls it two lectures later; a template cannot
contradict itself, so Active Storage stays in. **Image variants are switched
off**, because nothing optional ships switched on — the rule that keeps Devise
out. `rails new` disagrees: it writes an active `gem "image_processing"` pinned
`"~> 1.2"`, a line frozen at 1.14.0. The template removes it, sets
`variant_processor = :disabled` so no warning fires at every boot, and
[`docs/CONFIGURATION.md`](docs/CONFIGURATION.md) carries the four steps to
switch variants on — including libvips, which is a system library and not a
gem.

**Four deliberate departures from Le Wagon's `minimal.rb`**, each marked
`DEPARTURE` in [`template.rb`](template.rb):

| # | What | Why |
|---|---|---|
| 1 | A `group :development` with `httplog` | Without it, an outgoing API call — a language-model call in particular — is debugged blind |
| 2 | Stylesheets are downloaded **before** the old ones are deleted | A dropped connection at the wrong moment otherwise leaves the app with no CSS at all |
| 3 | `.env*` is *prepended* to `.gitignore`, above `!.env.example` | Git keeps the **last** matching rule; appending it swallows the negation |
| 4 | `.rubocop.yml` is not overwritten, and the CI workflow is not deleted | `minimal.rb` does both silently: documented rules stop being the rules that run, and pull requests lose their checks |

## Run it

```bash
rails new -d postgresql \
  -m https://raw.githubusercontent.com/romain-nicod/rails-ready/main/template.rb \
  my_app

cd my_app
bin/rails db:migrate
bin/dev
```

Requires Ruby 3.3+, Rails 8.1+, and a running PostgreSQL.

Using it inside an already-cloned repository (a project scaffold, for example)
needs `--skip`, so that what is already there wins:

```bash
rails new -d postgresql -m …/template.rb --skip .
```

## Environment variables

| Variable | Required | Used for |
|---|---|---|
| `DATABASE_URL` | in production | PostgreSQL connection |
| `SOLID_QUEUE_IN_PUMA` | no | `1`, `true` or `yes` loads the Solid Queue Puma plugin; unset, `0` and `false` leave it out |
| `OPENAI_API_KEY` | only with `ruby_llm` | language-model calls |
| `CLOUDINARY_URL` | only with `cloudinary` | image hosting |

Real values live in `.env`, which is gitignored. `.env.example` is committed
and lists the names only.

## Quality

```bash
bundle exec rubocop
bundle exec brakeman
bundle exec bundler-audit check --update
```

## Documentation

| Document | What it carries |
|---|---|
| [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md) | Every setting, with what it prevents. The single-database setup, and how to switch each optional gem on |
| [`template.rb`](template.rb) | The generator itself, commented |
| [`Gemfile`](Gemfile) | Three tiers — active, optional, deliberately not picked |

## Licence, and origin

This template is a **derivative work** of `minimal.rb` from
[lewagon/rails-templates](https://github.com/lewagon/rails-templates), which is
published under the MIT License. Roughly seventy percent of its executable
lines come from that file: the gem set, the Sprockets and Bootstrap wiring, the
stylesheet layout and the Simple Form setup are Le Wagon's work, not ours.

What this repository adds is documented under *Structural decisions*: the
dozen things a project installs by hand in week two, and four fixes for defects
that cost time on every project.

This repository's own contribution is released under the
**[GNU Affero General Public License, version 3](LICENSE)** (AGPL-3.0-only,
version 3 only) for the code, and **[CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt)**
for the documents. An application generated with `template.rb` receives no
licence file from this repository: `NOTICE` grants an additional permission,
so that the application picks its own terms. Le Wagon's text is in
[`LICENSES/MIT.txt`](LICENSES/MIT.txt).

Le Wagon's MIT terms attach to their material and continue to apply to it, so
anyone reusing `template.rb` owes both. [`NOTICE`](NOTICE) states which is
which.

### One dependency you should know about

At generation time the template downloads
[lewagon/rails-stylesheets](https://github.com/lewagon/rails-stylesheets) over
`curl`. **That repository declares no licence**, so its terms are undetermined.
This template does not redistribute it: the download happens on your machine,
and the choice to keep those stylesheets is yours. Remove the `Assets` section
of `template.rb` if you would rather not depend on it.

The Le Wagon UI Kit, referenced in the documentation, is likewise Le Wagon's
work. See <https://uikit.lewagon.com/documentation>.
