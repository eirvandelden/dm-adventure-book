# Delivery account: ruby-4-1

## Behaviour delivered

- Ruby 4.0.10 to 4.1.0: `.ruby-version` and RuboCop `TargetRubyVersion`. No Dockerfile exists here, and no workflow names a Ruby version, so the Dockerfile and workflow decision changes nothing.
- `Gemfile.lock` refreshed on 4.1.0. nokogiri 1.19.4 to 1.20.0, sqlite3 2.9.6 to 2.12.0 (the 4.0 binaries cap Ruby below 4.1). The precompiled ffi 1.17.4 platform variants are dropped from the lockfile only, so ffi builds from source; CI needs a compiler and libffi.
- Advisory bumps, minor and patch: rails 8.1.4.1 family, rack 3.2.9, puma 8.0.6, debug 1.11.2, action_text-trix, loofah, rails-html-sanitizer, crass, msgpack, ransack, addressable, bootsnap, rdoc, websocket-driver, websocket-extensions.
- Major bump: net-ssh 5.0.2 to 8.3.1, with sshkit 1.25.1, capistrano 3.20.1, capistrano-rails 1.7.0. No capistrano configuration changed.
- alchemy_cms 8.3.14 to 8.4.9 and alchemy-devise 8.3.0 to 8.4.2, constraints tightened to `~> 8.4`. `dragonfly ~> 1.4` is now a direct dependency and the app keeps the dragonfly storage adapter. Two Alchemy migrations are copied and `db/schema.rb` is updated.
- Three integration tests pin the restricted page access rule.

## Release warning

The next release sets `permitted_roles = ["member"]` on every existing page and backfills `cached_tag_list`. Take a backup first and run `db:migrate` on purpose. An editor or admin account without the `member` role loses read access to restricted pages: check production users and restricted pages before the release.

## Evidence

Ruby 4.1.0, all fresh against the final code: `bin/rails test` 14 runs, 0 failures; `bin/rubocop` 81 files, no offenses; `bin/brakeman` no warnings; `bin/bundler-audit` no vulnerabilities. Migration replay on a scratch copy of the development database passed. The app boots on 4.1.0 with Alchemy 8.4.9.

## Limitations

The development database holds no pages, so the migration data updates touched no rows. Nothing was released.

## Review

Five rounds by an Opus reviewer. Round 1 found one Important finding (restricted page access) and three nits, all fixed. Later rounds found plan-format problems, fixed. The last round reports no findings.
