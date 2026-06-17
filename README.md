# gemfile-fetched-from-test-fixtures

Acceptance fixtures for [LIM-40678](https://apiiro.atlassian.net/browse/LIM-40678) — `FetchedFromSource` classification of Ruby dependencies parsed from `Gemfile.lock`.

Each subdirectory contains a self-contained `Gemfile` + `Gemfile.lock` exercising one variant of the four `Gemfile.lock` source kinds (`GEM`, `GIT`, `PATH`).

## Expected classification

| Fixture | Source kind | Remote in lockfile | Expected `FetchedFromSource` | Expected `FetchedFromSourceUrl` |
|---|---|---|---|---|
| `with-public-registry/` | `GEM` | `https://rubygems.org/` | `PublicRegistry` | `https://rubygems.org/` |
| `with-private-registry/` | `GEM` | `https://gems.example.internal/` | `RemoteUrl` | `https://gems.example.internal/` |
| `with-vcs-https/` | `GIT` + `GEM` | `https://github.com/rails/rails.git` and `https://rubygems.org/` | `Vcs` for `rails`, `PublicRegistry` for `rake` | `git+https://github.com/rails/rails.git` and `https://rubygems.org/` |
| `with-vcs-ssh/` | `GIT` | `git@github.com:example/private-lib.git` | `Vcs` | `git@github.com:example/private-lib.git` (left unchanged — already a recognised git VCS prefix) |
| `with-local-path/` | `PATH` | `../my-local-gem` | `Local` | `file:../my-local-gem` |
| `with-mixed-sources/` | All four | Combination of the above | One row per package matching the rows above | One row per package matching the rows above |

## What the classifier does

`IFetchedFromClassifier.Classify(DependencyType.Gem, sourceUrl)` is called after `GemfileManifestAnalyzer` translates each `Gemfile.lock` source block to a prefixed URL via `AnalyzersUtils.BuildFetchedFromSourceUrl`:

- `GEM` → URL passed through unchanged → classifier matches host against the rubygems.org allowlist.
- `GIT` → URL prefixed with `git+` unless it already starts with a recognised git VCS scheme (`git+`, `git@`, `git://`, `git:`) → classifier sees the prefix → `Vcs`.
- `PATH` → URL prefixed with `file:` → classifier sees the prefix → `Local`.

## How to use

Point an Apiiro scan at this repository (or at a specific subdirectory). For each `DependencyGraphNode` produced, assert that `FetchedFromSource` and `FetchedFromSourceUrl` match the rows in the table above.

The `Gemfile.lock` files here are hand-crafted to exercise the parser — none of the listed gems necessarily exist at the stated revisions, and `bundle install` is not expected to succeed. The dependency-graph extractor only reads the lockfile.
