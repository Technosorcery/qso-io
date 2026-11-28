# Maintainer development

## Development checks

Use a current stable Rust toolchain with rustfmt and Clippy installed:

```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --all-targets --locked
cargo test --doc --locked
RUSTDOCFLAGS="-D warnings -D missing_docs" cargo doc --no-deps --locked
```

The current dependency tree requires Rust 1.88. CI tests that toolchain.
Run the same checks locally:

```sh
rustup toolchain install 1.88.0 --profile minimal
cargo +1.88.0 test --all-targets --locked
cargo +1.88.0 test --doc --locked
```

CI runs parser tests on Linux, Windows, and macOS. It also tests Rust 1.88 on
Linux. The Linux checks cover formatting, Clippy, documentation, and package
verification. Package verification includes tests from an extracted archive.

## Dependency checks

Cargo-deny 0.19.9 checks the resolved dependency graph for RustSec security and
maintenance advisories and for licenses outside the allowlist in `deny.toml`.
The checks include all features and target-specific dependencies, including
build and development dependencies. License approval does not replace required
third-party notices or source-distribution obligations.

Pull requests block on newly introduced **direct** dependencies already reported
as unmaintained. Promoting a transitive dependency to direct use also blocks.
Existing direct dependencies and every transitive maintenance finding warn.
Direct use means use by any workspace member; identity is the actual package
name and Cargo source, independent of aliases, versions and checkout paths.

In the PR's Checks tab, select **Dependency maintenance report** to read the
findings without opening the Actions run. Its name stays fixed; the report title
shows the current counts. Clean maintenance results succeed, non-blocking
warnings have a neutral conclusion, and newly introduced unmaintained direct
dependencies fail. An incomplete evaluation reports failure rather than a clean
scan. The required verification gate separately enforces vulnerabilities,
licenses and maintenance blockers.

The custom report requires a token with `checks: write`. Same-repository PRs,
main pushes, merge groups where enabled, and scheduled/manual runs publish it.
Fork PRs retain warning annotations and Actions summaries with their read-only
token.

The workflow scans the proposed graph and compares direct identities with the
base branch's resolved metadata. It needs no advisory publication dates or
stored scan history. Main-branch, manual and daily runs report all maintenance
findings as warnings. Vulnerabilities, unapproved licenses and scan failures
still fail dependency verification. The daily schedule uses GitHub Actions;
delivery follows the repository's Actions notification settings.
The existing required `Documentation and package` check also requires dependency
verification to pass.

For a local scan from the repository root:

```sh
cargo install cargo-deny --version 0.19.9 --locked
(
set -e
cargo metadata --locked --all-features --format-version 1 > head-metadata.json
cargo deny fetch db
cargo deny --locked --all-features --format json check \
  --metadata-path head-metadata.json --disable-fetch \
  -W unmaintained --audit-compatible-output advisories > advisories.json
cargo deny --locked --all-features check \
  --metadata-path head-metadata.json licenses
cargo run --manifest-path tools/dependency-policy/Cargo.toml \
  -p dependency-policy-cli --locked -- head-metadata.json advisories.json
)
```

To apply the PR maintenance gate locally, generate `base-metadata.json` with
the same Cargo metadata command in a checkout of the comparison base, then
append that file as the final argument to the policy command. Without a base,
the command provides maintenance monitoring only. Keep generated JSON outside
version control. Do not treat a failed cargo-deny invocation as a clean scan.

The isolated Rust workspace under `tools/dependency-policy` contains only
the maintenance classifier and its command-line wrapper. Its regression tests
run in dependency CI because an incorrect classification could block unrelated
PRs or admit an unmaintained direct dependency. This gate scans the project
dependency graph; it is not an audit of every external CI tool.

## Updating fixtures

Find source URLs, licenses, and input classifications in
[Upstream ADI fixtures](../tests/fixtures/README.md). Follow
[Byte preservation and verification](../tests/fixtures/README.md#byte-preservation-and-verification)
for fixture updates.

## Releases

Follow [Releasing qso-io](releasing.md) for release review, publication, and
recovery. Follow [One-time release setup](release-setup.md) to configure
release access and first publication.
