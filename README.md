# baseplate

[![CI](https://github.com/Barnett-Studios/baseplate/actions/workflows/ci.yml/badge.svg)](https://github.com/Barnett-Studios/baseplate/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/baseplate)](https://crates.io/crates/baseplate)
[![docs.rs](https://img.shields.io/docsrs/baseplate)](https://docs.rs/baseplate)
[![ghcr.io](https://img.shields.io/badge/ghcr.io-baseplate-blue?logo=docker)](https://github.com/Barnett-Studios/baseplate/pkgs/container/baseplate)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](#license)

**Status: Folding** ([why](#why-it-is-folding)). See the [component map](https://github.com/Barnett-Studios).

**A small, dependency-light Rust crate of shared types and helpers, with two consumers.** In it:
verification result types (kept / broken / partial / skipped), trace types, path resolution, YAML
registry loading, Java-test detection, regex helpers and a client for the cxpak code-context server.
Three of those (registry, Java-test, regex) are also a JSON-in, JSON-out CLI. Depend on it and use
only the pieces you need.

Publicly, [attestr](https://github.com/Barnett-Studios/attestr) — the Verifier — pins
`baseplate = "0.4"`; privately, `conductr` does the same. Nothing else in the family links it.

> Part of the Barnett Studios agentic-harness toolkit → cxpak · commitward · abproof · cascadr ·
> cordon · slicr · corpus · attestr · **baseplate**

## What it looks like

A match is an answer, a pattern that does not compile is also an answer, and only a malformed
request is an error:

```console
$ echo '{"pattern":"rm +-rf","content":"sudo rm -rf build"}' | baseplate patterns match
{"schema_version":"1","status":"ok","body":{"compiles":true,"match_count":1,"matches":[{"start":5,"end":11,"text":"rm -rf"}]}}
$ echo '{"pattern":"(unclosed","content":"x"}' | baseplate patterns match
{"schema_version":"1","status":"ok","body":{"compiles":false,"error":"regex parse error:\n    (unclosed\n    ^\nerror: unclosed group","matches":[]}}
$ echo '{}' | baseplate java-test analyze; echo "exit $?"
{"schema_version":"1","status":"error","body":{"message":"invalid java-test request JSON: missing field `paths` at line 1 column 2"}}
exit 1
```

## Why it is folding

baseplate is the one repo in the family with no architectural position of its own, and it is being
dissolved into the components that actually use its contents — tracked in
[#4](https://github.com/Barnett-Studios/baseplate/issues/4). It calls itself a substrate, but a
115-byte library surface with two consumers whose largest file is a cxpak MCP client is a grab-bag,
not a floor. A client belongs with its server; verification types belong with the verifier.
baseplate is deliberately *not* a tool with a behavioral contract of its own, and it is not the floor
under the toolkit either — that is the claim #4 retracts.

**Nothing is archived and no published version is yanked.** Every release on crates.io stays
available and anything depending on one keeps working. Destinations are still being decided
per-module; this README is updated with the map once the moves land, rather than announcing
them in advance.

## What's inside

| Module | Responsibility |
|---|---|
| `model` | Promise-Theory verification value types — `Observation` (Kept/Broken/Partial/Skipped), `Confidence`, `PromiseType`, `PromiseSpec`, `ReviewDecision`. **Not** a model registry: there are no model identifiers, tiers or aliases here. The module name is a misnomer, and it is left in place rather than renamed because the module is moving out under [#4](https://github.com/Barnett-Studios/baseplate/issues/4). |
| `trace` | The shared trace/finding value types tools exchange (a turn's observed edits). |
| `paths` | Root resolution — `$BASEPLATE_HOME`-anchored, git-tree aware, with no hard-coded home. |
| `registry` | Loading and merging YAML **promise/checkpoint** registries with a stable schema. Unrelated to `model`. |
| `cxpak` | A thin [rmcp](https://crates.io/crates/rmcp) client for the cxpak MCP server (child-process transport). |
| `java_test` | Detection of Java test files (unit `*Test.java`, integration `*IT.java`, system `*SIT.java`). |
| `patterns` | Shared regex primitives compiled once, reused across tools. |

## Use

```toml
[dependencies]
baseplate = "0.4"
```

While it is Folding, published releases keep working exactly as they do today. No release is
yanked and no API is removed without a version bump.

```rust
use baseplate::{model, registry, trace};

// Load a YAML registry (promises/checkpoints) from an explicit path.
let reg = registry::load(std::path::Path::new("registry.yaml"), None)?;
```

Root resolution honours `$BASEPLATE_HOME` (the distribution-safe anchor for a binary installed
outside a git tree), else the git tree the binary lives in, else the current directory — no hard-coded
`$HOME` path. It pulls a small, boring dependency set (serde, regex, tokio, rmcp) and nothing
language-model-specific.

## The query CLI — the invocable ops as a one-shot container

baseplate's dominant value is the shared **types** other crates compile against — a role that has
no runtime surface and stays a compile-time crate dependency. But a subset of its modules have
genuinely-invocable ops, and those ship as a self-contained CLI (a `cli` feature) packaged as a
container image, so any harness can use them without linking the crate. Each op reads a JSON
request on stdin and writes a `{schema_version, status, body}` envelope on stdout, network-free:

```console
$ echo '{"paths":["src/test/java/x/FooTest.java","src/main/java/x/Foo.java"]}' \
    | docker run --rm -i --network none ghcr.io/barnett-studios/baseplate java-test analyze
{"schema_version":"1","status":"ok","body":{"results":[{"path":"src/test/java/x/FooTest.java","is_java_test":true},...]}}
```

| Op | Request | Answers |
|---|---|---|
| `java-test analyze` | `{paths: [String]}` | which paths are Java test files |
| `patterns match` | `{pattern, content, case_insensitive?}` | does a regex compile, and where it matches |
| `registry load` | `{registry_yaml, overrides_yaml?}` | parse + summarize a promise registry (valid? version, promises) |

An uncompilable pattern or invalid registry is a *result* (`compiles: false` / `valid: false`),
not a failure; only a malformed **request** yields `status: "error"` + a non-zero exit, so a
consumer falls back to its in-process path rather than trusting an empty result.

`baseplate --version` (or `-V`) prints `baseplate <version>` and exits 0.

Only the `?`-marked fields are optional. Omitting any other is a malformed request — an absent
`paths` would otherwise answer *none of them* and an absent `content` *not found*, for input that
was never read. `overrides_yaml` is a **different schema** from `registry_yaml`: a top-level
`overrides:` mapping keyed by promise id (`overrides:\n  my-promise:\n    enabled: false`), not
`version:`/`promises:`. An overrides document that does not parse, or that has no `overrides:` root
mapping, comes back as `valid: false` naming that document rather than being dropped in silence;
entries naming a promise the registry does not carry are listed in `overrides_unknown`.

**Honest scope.** `model`/`trace` (shared types) and the `cxpak` client (needs a live MCP server)
have no mount-free surface and are intentionally not exposed here — this image is baseplate's
*consumable* face, not its primary role, which stays a linked crate. The image is **standalone**:
no other component derives `FROM` it. Build the binary from source with `cargo build --release
--features cli`; it's also on the [Homebrew tap](https://github.com/Barnett-Studios/homebrew-tap)
(`brew install barnett-studios/tap/baseplate`).

## Stability

Pre-1.0: the surface may change between minor versions. The `cxpak` client tracks the cxpak MCP tool
contract (`op`-parameterized intent tools); a breaking change there is called out in the release notes.
Downstream tools pin a compatible minor.

## Verify a download

Releases after v0.4.2 carry, for each archive, a keyless [cosign](https://github.com/sigstore/cosign)
signature bundle (`<archive>.sigstore.json`), and one `SHA256SUMS` over all archives. v0.4.2 and
earlier have neither.

With cosign 3, download an archive and its bundle from the release page, then:

```sh
cosign verify-blob baseplate-x86_64-unknown-linux-gnu.tar.gz \
  --bundle baseplate-x86_64-unknown-linux-gnu.tar.gz.sigstore.json \
  --certificate-identity-regexp '^https://github\.com/Barnett-Studios/baseplate/\.github/workflows/release\.yml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

`Verified OK` means this repository's release workflow signed exactly that file on a `v*` tag. The
bundle carries the transparency-log proof, but cosign still fetches Sigstore's trust root. To verify
without a network, run `cosign initialize` once while online, then add
`--trusted-root ~/.sigstore/root/tuf-repo-cdn.sigstore.dev/targets/trusted_root.json`.

`SHA256SUMS` on its own detects a corrupted download, not a replaced one.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE) at your option.
Unless you explicitly state otherwise, any contribution you intentionally submit for
inclusion in the work shall be dual-licensed as above, without any additional terms.

---

Built by [Barnett Studios](https://barnett-studios.com/) — part of the agentic-harness toolkit.
The one public crate that depends on baseplate is
[attestr](https://github.com/Barnett-Studios/attestr): `baseplate = "0.4"` since 0.6.0,
`"0.3"` in 0.5.0, `"0.2"` from 0.2.0 to 0.4.1, and 0.1.0 on this crate's former name,
`dotclaude-support`. The other consumer is private. Every other published version of cxpak, commitward, cascadr and abproof declares no
baseplate dependency (checked against the crates.io index, all versions, not just the latest), and
cordon, slicr and corpus are not Rust crates. They are siblings in the toolkit; none of them links
this one. A footer claiming otherwise is what
[#4](https://github.com/Barnett-Studios/baseplate/issues/4) opened over.
