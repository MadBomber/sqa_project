# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Workspace Overview

`sqa_project/` is not a single repository — it's a workspace containing the independent repos that make up the **SQA (Simple Qualitative Analysis)** ecosystem, a Ruby toolset for stock market technical analysis, trading strategy backtesting, and portfolio optimization. SQA is explicitly an **educational/learning tool, not production trading software** — financial risk warnings in each repo's README must be preserved.

Each subdirectory is its own git repo with its own `Gemfile`, tests, and (usually) its own `CLAUDE.md`. When working inside one, that sub-repo's `CLAUDE.md` takes precedence for project-specific guidance — this file covers cross-repo structure only.

This workspace has [asgard](https://github.com/MadBomber/asgard) `.loki` task files set up (root `.loki`, `repo_dev.loki`, `ws_*.loki`, plus one `.loki` per repo) — run `asgard help` from the workspace root or any repo for the available commands instead of memorizing raw `rake`/`bundle` invocations.

## Repos in this workspace

- **`sqa/`** — the **core `sqa` gem**: `SQA::Stock`, `SQA::DataFrame` (pure-Ruby columnar table), trading strategies, backtesting, portfolio management, genetic programming, KBS (RETE rule engine), real-time streaming, risk management, and more. This is the foundation every other repo depends on. A single `main`-branch checkout — there is no `develop` worktree anymore (it was collapsed back into `main` at some point; if you see references to `sqa/main` or `sqa/develop` elsewhere, e.g. in stale docs or `Gemfile`/`CLAUDE.md` text, they're outdated). See `sqa/CLAUDE.md` for its detailed architecture.
- **`sqa-tai/`** — `sqa-tai` gem, a Ruby wrapper around the TA-Lib C library providing 136+ technical indicators (SMA, RSI, MACD, Bollinger Bands, etc.). The `sqa` gem delegates all indicator math here via `SQAI` / `SQA::TAI` — **do not add indicators to `sqa` itself**, contribute to `sqa-tai` instead. Requires the TA-Lib C library installed (`brew install ta-lib`).
- **`sqa-bi/`** — `sqa-bi` gem, Bayesian inference over discrete outcomes from time series data (`SQA::BI`): priors with Laplace smoothing, Gaussian KDE likelihoods, and a posterior carrying entropy / confidence / KL divergence. Like `sqa-tai` it is a **leaf** — no runtime dependencies, and deliberately **not** dependent on `sqa`, so `sqa` can depend on it. An LLM can optionally supply the prior or act as a likelihood function over textual evidence; `ruby_llm` is required lazily so the core math loads without it. Ported 2026-09-20 from the `bayesian_inference` prototype in `experiments/ai_misc/`. See `sqa-bi/CLAUDE.md`.
- **`sqa-chart/`** — `sqa-chart` gem, Vega-Lite price charts of `sqa` market data (`SQA::Chart`): candlesticks or a close line, moving averages and a volume panel, on a dark high-contrast theme. Reads prices **only** through `SQA::Store.market` (never opens `sqa.db`, never downloads), builds the spec as a plain Ruby Hash, renders it with the external `vl-convert` binary (GitHub releases, no brew formula) and shows it inline in iTerm2 with `imgcat`. Ships the `sqa-chart` executable; `sqa-cli` (`sqa chart`) and `sqa-advisor` (`PriceChart` tool) depend on it. Has no Rakefile — use `asgard`. MkDocs site in `docs/` (CLI guide + integration guide). Created 2026-12-11.
- **`sqa-cli/`** — `sqa-cli` gem, command-line interface built on top of `sqa` (depends on a pinned `sqa` version in its gemspec; in dev bundle mode its `Gemfile.local` overrides with `path: "../sqa"` — see "Bundle mode" below). Exposes analysis/backtesting/portfolio commands.
- **`sqa-advisor/`** — `sqa-advisor` gem, an agentic CLI that wraps Claude (via RubyLLM) with 14 financial tools built on `sqa` + Yahoo Finance data, producing structured Markdown investment reports. Its `Gemfile.local` also overrides `sqa` with `path: "../sqa"` for dev bundle mode. Its technical-analysis and strategy-lab tools read daily bars from `sqa`'s market store (and so write to `sqa.db`); live quotes and fundamentals still come straight from Yahoo. See `sqa-advisor/CLAUDE.md` for its agent/tool architecture.
- **`sqa-rails/`** — Rails 8 demo web app for SQA (uses ClaudeOnRails; see `sqa-rails/.claude-on-rails/context.md`). Renamed from `sqa_demo-rails`; the GitHub remote is still `madbomber/sqa_demo-rails`. Not a packaged gem — no `build`/`install`/`release` tasks.
- **`sqa-sinatra/`** — Sinatra demo web app for SQA with ApexCharts.js-based interactive charts; requires TA-Lib and Redis (for KBS strategy). Renamed from `sqa_demo-sinatra`; the GitHub remote is still `madbomber/sqa_demo-sinatra`. Packaged as the `sqa_demo-sinatra` gem (underscore differs from the directory name).

There is no `sqa-tai_backup/` anymore — it was a stale, stuck-mid-rebase checkout and has been removed from the workspace.

## Dependency order

```
sqa-tai  ─┐
sqa-bi   ─┴→  sqa  →  sqa-chart ─┐
                   →  sqa-cli    ←┤   (sqa-cli and sqa-advisor also
                   →  sqa-advisor←┘    depend on sqa-chart)
                   →  sqa-rails
                   →  sqa-sinatra
```

When making a change that spans repos (e.g. adding an indicator), start in `sqa-tai`, then update `sqa`'s dependency, then downstream consumers as needed. Each downstream gemspec sets a `sqa` version floor (`sqa-cli`/`sqa-sinatra`/`sqa-chart` `>= 0.1.0`, the first SQLite-store release; `sqa-advisor` `>= 0.4.0` for `SQA::Lab`). RubyGems only has `sqa` 0.0.38, so prod bundle mode cannot resolve for those four until a newer `sqa` is released. `sqa-cli` and `sqa-advisor` also require `sqa-chart >= 0.0.1` (unreleased; dev mode only).

## Bundle mode (direnv + `.bundle_mode`)

The workspace follows the `robot_lab_project` direnv/loki pattern. The root `.envrc` reads `.bundle_mode` (gitignored, `watch_file`-tracked) and exports `BUNDLE_GEMFILE` for the whole workspace:

- **dev** (default) → `Gemfile.local` — sibling checkouts via `path:` overrides
- **prod** → `Gemfile` — released gems only

Switch with `asgard dev` / `asgard prod` (or `asgard set_env` to toggle) from the workspace root; direnv reloads every shell at its next prompt. Each component's `.envrc` does `source_up` and exports `RR` (plus `RAILS_ROOT` in `sqa-rails`) but must **not** re-export `BUNDLE_GEMFILE` — a component-level export would silently override the workspace-wide mode (`asgard dev`/`prod` warns if one appears).

## Common Commands

Prefer `asgard` (see Workspace Overview above) — `asgard quality` runs the full gate (Tests+Coverage, RuboCop, Flog, Flay, Reek) identically in every gem repo. Underlying raw commands, for reference — all 6 Rakefile gem repos (`sqa`, `sqa-tai`, `sqa-bi`, `sqa-cli`, `sqa-advisor`, `sqa-sinatra`) follow the same pattern (`sqa-chart` has no Rakefile, so only the `asgard` tasks and the single-file `ruby -Ilib:test ...` form apply there):

```bash
bundle install
bundle exec rake test                          # run all tests (Minitest), with SimpleCov coverage
bundle exec rubocop                             # style/complexity gate, shared config (see below)
bundle exec rake flog_check                     # complexity gate (warn >=20, fail >=50)
bundle exec rake flay_check                      # duplication gate (mass >= 50)
bundle exec rake reek_check                      # code-smell gate (baseline-aware; see below)
ruby -Ilib:test test/path/to_test.rb            # run a single test file
bundle exec rake build                          # build the gem into pkg/
bundle exec rake install                        # install locally
```

Reek runs in two equivalent places, both baseline-aware (fail only on new/worsened files vs `.quality/reek_baseline.txt`): as a **Rake task** — `bundle exec rake reek_check`, included in each gem's `rake quality` gate alongside flog/flay — and in the **loki** (`repo_dev.loki`'s `reek_scan`/`reek_gate`), reachable via `asgard reek` / `asgard quality`. The rake task requires `reek` in the bundle (now an explicit dev dependency in every gemspec); the loki path loads reek from asgard's own environment. Ratchet the floor down after a genuine improvement with `asgard reek_baseline`.

`sqa-rails` is a standard Rails 8 app (`bin/rails test`, `bin/rails server` / `bin/dev`, `bin/rubocop`) — use `asgard test` / `asgard server` / `asgard rubocop` there rather than the gem-lifecycle commands above. It's not part of the shared RuboCop/Reek setup below (it uses `rubocop-rails-omakase` instead).

### RuboCop — shared config

All 7 gem repos (the 6 above plus `sqa-chart`) share one `.rubocop.yml`, generated from `sqa_project/.rubocop.yml.common` — **edit the `.common` file, then run `asgard sync_rubocop` to propagate it**, don't edit a repo's `.rubocop.yml` directly (it'll just get overwritten next sync). The shared config is adapted from `robot_lab_project`'s real, working `.rubocop.yml` (Metrics thresholds, Style relaxations), not a generic default — see its own comments for why each cop is tuned the way it is. Notable repo-specific carve-outs already in there, so you don't have to rediscover them:
- `Style/OpenStructUse` and `Style/GlobalVars` disabled globally — both are deliberate architecture in this codebase (OpenStruct vectors, `$DEBUG_ME`/`$data`), not accidents.
- `Naming/VariableNumber` excludes `lib/api/alpha_vantage_api.rb`, `lib/sqa/tai/overlap_studies.rb`, `lib/sqa/tai/momentum_indicators.rb` — these mirror Alpha Vantage/TA-Lib's own literal API names (`t3`, `timeperiod1/2/3`) verbatim; renaming would break the API calls, not just the style.
- `Metrics/ModuleLength` excludes `lib/sqa/tai/pattern_recognition.rb`, `lib/sqa/tai/momentum_indicators.rb`, and the two largest `sqa-sinatra` helper modules — many independent thin indicator/route-handler wrappers, long by breadth not complexity.
- A few individual methods (data-extraction tools in `sqa-advisor`, already on the `Rakefile`'s `FLOG_EXCEPTIONS` list) carry inline `# rubocop:disable Metrics/AbcSize` for the same "field count, not logic" reason.

### Reek — grandfathered baseline, not a clean slate

Reek found ~450 pre-existing smells across the then-5 repos when first enabled (2026-07-01) — nowhere near zero, and that's fine: the gate (`repo_dev.loki`'s `reek_gate`) only fails on **new or worsened** files per `.quality/reek_baseline.txt` in each repo, matching `robot_lab_project`'s own actual practice (most of its repos aren't clean either). Don't try to drive every repo to zero smells in one pass; fix smells opportunistically, and run `asgard reek_baseline` to ratchet the floor down after a genuine improvement. The shared `.reek.yml` lives at the workspace root (resolved by walking up from cwd, same mechanism as `robot_lab_project`'s).

### flog/flay/coverage gotcha (Ruby 4.x)

`flog`/`flay` depend on `prism`'s `ruby_parser` translation shim. Older `prism` (<1.9.0) needs the separate `ruby_parser` gem and will silently `exit(1)` on `require "flog"` if it's missing from the bundle — no error message, just a dead process. Newer `prism` (≥1.9.0) fixed that shim to use `sexp_processor` instead, which is already a transitive dependency. `flog` also needs `racc`, which isn't guaranteed to be pulled in transitively by a gem's other dependencies. Each gemspec here pins `flog`, `flay`, `racc`, `reek`, and `simplecov` as explicit dev dependencies for exactly this reason — if `flog_check`/`quality` ever silently produces zero output and a bare exit code 1 again after a dependency bump, check the resolved `prism` version first (`bundle exec ruby -e 'require "prism"; puts Prism::VERSION'` — want ≥1.9.0).

## Cross-cutting notes

- All gems require Ruby >= 3.1/3.2 — check each gemspec. The active dev Ruby in this workspace is 4.0.x (rbenv) — `sqa-rails` currently pins `.ruby-version` to `4.0.0-preview2`, which isn't installed (only 4.0.4/4.0.5 are); `asgard`/`bundle`/etc. will fail there with an rbenv "version not installed" error until that's reconciled.
- `sqa`'s `SQA::DataFrame` holds its columns in a pure-Ruby `SQA::DataFrame::Table` (`lib/sqa/data_frame/table.rb`) — `polars-df` was removed 2026-11-28, so no component has a Rust/native DataFrame dependency anymore (it had no precompiled gem for Ruby 4.1 previews and blocked `bundle install` there). `df.data` is that Table; `df["col"].to_a` gives a plain Array. Tables are immutable: operations return a new one.
- TA-Lib arrays must be **oldest-first** (ascending chronological) — this convention from `sqa`/`sqa-tai` propagates to any code in `sqa-cli`/`sqa-advisor`/the demo apps that touches price arrays.
- API keys (Alpha Vantage, Anthropic/OpenAI) are read from environment variables only across all repos — never hardcoded.
- Gems in the shared rbenv gemset (`~/.rbenv/versions/4.0.5/...`) can get modified/removed by something outside any single repo's `bundle install` while you're mid-session (observed 2026-07-01: `bundle exec rubocop`/`rake` intermittently died with a bare exit code and zero output, or `Bundler::GemNotFound`/"gemspec ... missing or broken" for an unrelated gem, then worked again moments later with no code change). If a command that worked a minute ago suddenly fails with a missing/corrupt gem error, re-run `bundle install` (or `gem pristine <name>`) and retry before assuming it's a real regression — it likely isn't.

### Other Ruby 3.5/4.x compatibility fixes already applied in `sqa`

These were real bugs surfaced by running the test suite under Ruby 4.0, not tooling artifacts — if similar errors reappear (e.g. after a `minitest` upgrade), check whether they've regressed:
- `ostruct` is a "bundled gem" (not default) in Ruby 3.5+; `sqa.gemspec` declares it explicitly since `lib/sqa/{backtest,multi_timeframe,stream}.rb` and `SQA::Strategy` vectors rely on `OpenStruct`.
- `Minitest::Mock` was split out of `minitest` into the separate `minitest-mock` gem starting at `minitest` 5.27 — `sqa.gemspec` now declares `minitest-mock` explicitly and `test/test_helper.rb` requires `minitest/mock`.
