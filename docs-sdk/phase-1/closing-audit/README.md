# Phase 1 Closing Audit

**Phase:** 1 - Foundations  
**Status:** ✅ Done ([`0.1.0-dev`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#010-dev))  
**Files:** [`vechain_network.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/network/vechain_network.dart) | [`vechain_hdkey.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/hdkey/vechain_hdkey.dart) | [`analysis_options.yaml`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/analysis_options.yaml) | [`example/analysis_options.yaml`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/example/analysis_options.yaml)

## Summary

`0.1.0-dev` closes Phase 1 without adding features. Every Phase 1
class was reviewed for accuracy, edge cases, consistency and tooling
before Phase 2 builds the Thor REST client on top of it.

The review found **no errors in the cryptography or the validation
logic**. It found two inaccurate texts, one input rule that Phase 2
needs, three consistency improvements, a gap in the tooling, and a
duplicated heading. All of them were fixed, and web support was
measured instead of guessed.

## What Was Reviewed

- The nine public classes (`VeChainNetwork`, `VeChainHex`,
  `VeChainHash`, `VeChainAddress`, `VeChainKeyPair`,
  `VeChainSignature`, `VeChainMnemonic`, `VeChainHDKey`,
  `VeChainKeystore`) and the internal `VeChainSecp256k1`.
- For each one: error messages, defensive copies, `toString`, input
  validation, annotations, comments and dartdoc.
- The tooling: `pre_commit` scripts, CI and analysis options.
- The README, README.es and CHANGELOG.

## Findings

| ID | Category | Finding | Resolution |
|---|---|---|---|
| A1 | Accuracy | A comment in `VeChainKeystore.fromJson` said version 1 keystores used `Crypto`; go-ethereum tags both versions as `crypto` | Comment corrected |
| A2 | Accuracy | The README roadmap still used the old `0.N.x` version ranges | Ranges corrected in both READMEs |
| B1 | Robustness | `VeChainNetwork.custom` accepted node URLs with a query, a fragment or credentials | Rejected, with tests |
| B2 | Robustness | `VeChainHDKey.address` recomputed Keccak-256 on every read | Computed once, when the node is built |
| B3 | Robustness | `VeChainHDKey.fromPrivateKey` repeated the invalid private key message by hand | Uses the shared secp256k1 validation |
| C1 | Consistency | `VeChainKeyPair`, `VeChainMnemonic` and `VeChainHDKey` lacked `@immutable` | Annotated |
| D1 | Tooling | `example/` was excluded from static analysis | Analyzed with its own options |
| D2 | Tooling | Web support had never been measured | Measured on Chrome (see below) |
| E1 | Documentation | `Quick Start` appeared twice in the README | Duplicate removed |

## Design Decision: Node URLs Without Query, Fragment or Credentials

`VeChainNetwork.custom` now rejects node URLs such as
`https://node.com?key=1`, `https://node.com#main` and
`https://user:pass@node.com`.

**Why:** in Phase 2 the client appends request paths to the node URL
(`/blocks/best`, `/accounts/...`). With a query or a fragment, the
result is a malformed URL. Credentials are worse: the URL appears in
`toString`, in logs and in error reports. The credentials check runs
first, and its message never repeats the URL, so the password cannot
leak through the error itself.

**Source:** [RFC 3986, section 3](https://www.rfc-editor.org/rfc/rfc3986#section-3) (URI components: userinfo, query, fragment)

## Design Decision: The HD Key Address Is Computed When the Node Is Built

`address` became a `final` field, set in the constructor's initializer
list, instead of a getter that hashed the public key on every read.

**Why:** `VeChainKeyPair` already stored its address, and `toString`
read it too. A `late final` field was considered, but combined with
`@immutable` it risks the `prefer_const_constructors_in_immutables`
rule. Computing it in the constructor is deterministic and costs one
Keccak-256 per node, which is negligible next to the elliptic curve
multiplication that every node already performs.

## Design Decision: `@immutable` and `const` Constructors

`VeChainKeyPair`, `VeChainMnemonic` and `VeChainHDKey` were already
immutable in practice (every field `final`, every getter returning a
copy). They now carry `@immutable`, like the other Phase 1 classes,
and the private constructors of `VeChainKeyPair` and `VeChainMnemonic`
became `const`, as the lint rule expects for immutable classes.

**Why:** the annotation turns a convention into a check: if someone
later adds a mutable field, the analyzer reports it.

**Source:** [Dart lint: prefer_const_constructors_in_immutables](https://dart.dev/tools/linter-rules/prefer_const_constructors_in_immutables)

## Design Decision: Analyze the Examples Instead of Running Them

The plan was to add a step to `pre_commit` that runs the example. It
was replaced by including `example/` in static analysis, with a small
`example/analysis_options.yaml` that inherits the package rules and
only allows `print`.

**Why:** twice during Phase 1 an example called a function from a file
that had not been saved, and nothing caught it, because `example/` was
excluded. Analysis catches missing functions and broken imports
without running anything, it is fast, and CI runs it automatically.
Running the example would also take longer every time, because the
keystore example runs scrypt.

The first analysis found 9 issues, all fixed in the files, with no rule
disabled:

- 7 x `dangling_library_doc_comments`: a `library;` directive was
  added after each example's header comment.
- 1 x `prefer_foreach`: a loop in the network example became a
  `forEach` tear-off.
- 1 x `directives_ordering`: the keystore import of the example entry
  point was out of order. This was a real mistake that only analysis
  could reveal.

**Source:** [Dart lint: dangling_library_doc_comments](https://dart.dev/tools/linter-rules/dangling_library_doc_comments)

## Design Decision: Web Measured, Not Declared Yet

The crypto and codec tests were run on Chrome:

```sh
flutter test --platform chrome test/src/crypto test/src/codec
```

| Result | Detail |
|---|---|
| Tests | **94 of 94 passed**, with the same official vectors as on the VM |
| Covered | BLAKE2b-256, Keccak-256, secp256k1 keys, RFC 6979 low-S signatures, public key recovery, EIP-55 addresses, hex |
| Time | 3 minutes 38 seconds (compilation to JavaScript), versus about 23 seconds for the whole suite on the VM |

What this shows:

- pointycastle behaves the same in JavaScript for everything Phase 1
  needs, except the keystore.
- Importing `dart:isolate` does not stop the package from compiling for
  the web; only calling `Isolate.run` would fail at runtime.
- The remaining work is in the keystore: run the key derivation
  without `Isolate.run` on the web, and replace the `n & (n - 1)`
  power-of-two check, because bitwise operators in JavaScript work on
  32 bits.

**Why not declare web now:** the grant targets mobile X-to-Earn apps,
and adapting the keystore deserves its own tests. Web support will be
revisited for the Phase 7 demo app, starting from these measurements.

**Source:** [Dart: Numbers in Dart (web)](https://dart.dev/guides/language/numbers)

## Design Decision: Dependency Upgrades Deferred

`very_good_analysis` 11 and `meta` 1.19 are available. They were not
adopted during the audit.

**Why:** a new major version of the lint set can report many new
issues at once, which would mix lint churn with the audit's own
changes. The upgrade is planned for the start of Phase 2.

## What 0.1.0-dev Tests Actually Check

The 259 existing tests passed unchanged after every change, which
confirms that the audit changed no behavior. Four tests were added:

1. A node URL with a query string is rejected.
2. A node URL with a fragment is rejected.
3. A node URL with credentials is rejected, and the message never contains the password.
4. `VeChainHDKey.address` matches its public key and its key pair, and returns the same instance on every read.

See [`test/src/network/vechain_network_test.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/src/network/vechain_network_test.dart)
and [`test/src/hdkey/vechain_hdkey_test.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/src/hdkey/vechain_hdkey_test.dart).

## Phase 1 at a Glance

| Version | Feature | Main class |
|---|---|---|
| `0.0.1-dev` | Project scaffold | - |
| `0.0.2-dev` | Network configuration | `VeChainNetwork` |
| `0.0.3-dev` | Hashing and hex | `VeChainHash`, `VeChainHex` |
| `0.0.4-dev` | Keypair, address, checksum | `VeChainKeyPair`, `VeChainAddress` |
| `0.0.5-dev` | Signatures and recovery | `VeChainSignature` |
| `0.0.6-dev` | Mnemonic (BIP-39) | `VeChainMnemonic` |
| `0.0.7-dev` | HD wallet (BIP-32) | `VeChainHDKey` |
| `0.0.8-dev` | Keystore (Web3 Secret Storage) | `VeChainKeystore` |
| `0.1.0-dev` | Closing audit | - |

**263 unit tests**, every feature verified against official vectors
(vechain-sdk-js, the BIP specifications, go-ethereum) and recomputed
independently before any Dart code was written.

## Out of Scope for 0.1.0-dev

- **Web support:** measured, to be revisited for the Phase 7 demo app.
- **Dependency upgrades:** planned for the start of Phase 2.
- **New features:** Phase 2 (Thor REST client) starts at `0.1.1-dev`
  with the analysis of the HTTP client.

## Related

- Previous: [Keystore](https://github.com/nemorixgroup/VeChain-Knowledge-Base/blob/main/docs-sdk/phase-1/keystore/README.md) (`0.0.8-dev`)
- Next: HTTP Client (`0.1.1-dev`)
- [CHANGELOG entry for 0.1.0-dev](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#010-dev)
- [Module 02: Accounts and Keys](https://github.com/nemorixgroup/VeChain-Knowledge-Base/blob/main/module-02-accounts-and-keys/README.md)

## Sources

- [RFC 3986: Uniform Resource Identifier (URI), section 3](https://www.rfc-editor.org/rfc/rfc3986#section-3)
- [Dart lint: prefer_const_constructors_in_immutables](https://dart.dev/tools/linter-rules/prefer_const_constructors_in_immutables)
- [Dart lint: dangling_library_doc_comments](https://dart.dev/tools/linter-rules/dangling_library_doc_comments)
- [Dart lint: directives_ordering](https://dart.dev/tools/linter-rules/directives_ordering)
- [Dart lint: prefer_foreach](https://dart.dev/tools/linter-rules/prefer_foreach)
- [Dart: Numbers in Dart](https://dart.dev/guides/language/numbers)
- [Dart API: Isolate.run](https://api.dart.dev/dart-isolate/Isolate/run.html)
- [go-ethereum: passphrase.go](https://github.com/ethereum/go-ethereum/blob/master/accounts/keystore/passphrase.go)
- [very_good_analysis on pub.dev](https://pub.dev/packages/very_good_analysis)
