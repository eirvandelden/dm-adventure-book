# Review: ruby-4-1

The repository has no `REVIEW.md` or `REVIEW.local.md`, so the reviewer's default Bugs, Security, Compliance and Design passes apply.

## Round 1 — 2027-01-02T19:01Z — daaf152

Checks on Ruby 4.1.0 (`rv run`): `bin/rails test` with `RUBYOPT=-W:deprecated` 11 runs, 0 failures; `bin/rubocop` 81 files, no offenses; `bin/brakeman` no warnings; `bin/bundler-audit check --update` no vulnerabilities; `db:migrate:status` shows both Alchemy 8.4 migrations up in development.

Compliance: plan step 1 (`.ruby-version` 4.1.0) and step 2 (`TargetRubyVersion: 4.1`) are in the diff. Step 3 has no work (no Dockerfile, no Ruby version in `.github/workflows`). Proof "`rv`-run `ruby -v` prints 4.1.0" holds. Proof "CI green with 4.1.0 in the log" and "`delivery-evidence`" are not yet possible before the pull request. The dependency bumps, the net-ssh major, Alchemy 8.4 with its migrations and the ffi platform drop match the campaign ledger answers `audit-many`, `audit-majors`, `alchemy-migrations`, `ffi-platforms` and `nokogiri-all`. No test was weakened, skipped or deleted.

- [ ] Important: The Alchemy 8.4 migration sets `permitted_roles = ["member"]` on every page, and 8.4's `Page#readable_by?` and `Page.readable_by` match the user's roles literally. After the deploy, a restricted page is hidden on the front end from an editor or admin account whose `alchemy_roles` lack `member`; 8.3 let any signed-in role read it. No test or evidence covers restricted-page access after the upgrade. Check the production users and restricted pages before the deploy, then add an integration test for the access rule or record why the case cannot occur — `db/migrate/20261229135806_add_permitted_roles_to_alchemy_pages.alchemy.rb:16` → fixed (Test restricted page access after the Alchemy 8.4 upgrade)
- [ ] Nit: `plan.md` keeps `Deviations: none`, and step 4 says the worker never bumps a dependency, but the branch carries the ledger-approved exceptions: the advisory bumps, net-ssh 5 to 8, Alchemy 8.4 with two migrations, the ffi platform drop, and `dragonfly` as a direct dependency. Record these decisions in `plan.md` so the plan matches the branch and the pull request handover — `docs/changes/ruby-4-1/plan.md:7` → fixed (docs: record delivery decisions in the ruby-4-1 plan)
- [ ] Nit: `gem "dragonfly", "~> 1.4"` breaks the alphabetical order of the Gemfile. Put it after `gem "dotenv-rails"` — `Gemfile:10` → fixed (Tighten alchemy gem constraints and order the Gemfile)
- [ ] Nit: `alchemy_cms` and `alchemy-devise` still allow `~> 8.3`, but the schema now holds the 8.4 columns `permitted_roles` and `cached_tag_list`. Tighten both to `~> 8.4`, so a re-resolve cannot return to 8.3 code against an 8.4 schema — `Gemfile:8` → fixed (Tighten alchemy gem constraints and order the Gemfile)

## Round 2 — 2027-01-02T19:11Z — a4163c2

Checks on Ruby 4.1.0 (`rv run`, `ruby -v` prints 4.1.0): `bin/rails test` with `RUBYOPT=-W:deprecated` 14 runs, 23 assertions, 0 failures; `bin/rubocop` 81 files, no offenses; `bin/brakeman` no warnings; `bin/bundler-audit check --update` no vulnerabilities; `db:migrate:status` shows both Alchemy 8.4 migrations up; the app boots in production mode. The two deprecation warnings come from gems (`ActiveSupport::Configurable` and alchemy-devise's own `register_module` initializer), not from app code or Ruby 4.1.

Round 1 fixes hold: the three new tests in `test/integration/navigation_test.rb` pin the 8.4 access rule against `Alchemy::Page#readable_by?` (member reads, anonymous and editor do not), `plan.md` records the delivery decisions, `dragonfly` sits in alphabetical order, and both Alchemy gems require `~> 8.4`. The lockfile changes match the plan's "Decisions during delivery". No `.github` file changed. No test was weakened, skipped or deleted.

Round 1 format: the Important finding had a sentence after its `fixed (...)` slot, so `commit-review` read it as open. Round 2 moves that sentence here and leaves the slot as `fixed (Test restricted page access after the Alchemy 8.4 upgrade)`. The sentence: the PR body tells Etienne to check production users and restricted pages before the deploy. That check stays a manual step before the deploy, because an editor or admin account without the `member` role loses read access to restricted pages.

No findings.
