# Mnemonic (BIP-39)

**Phase:** 1 - Foundations  
**Status:** ✅ Done ([`0.0.6-dev`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#006-dev))  
**Files:** [`vechain_mnemonic.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/mnemonic/vechain_mnemonic.dart) | [`bip39_english_wordlist.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/mnemonic/bip39_english_wordlist.dart) | [`generate_bip39_wordlist.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/scripts/generate_bip39_wordlist.dart) | [`vechain_mnemonic_exception.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/exceptions/vechain_mnemonic_exception.dart)

## Summary

A mnemonic is the human-readable backup of a wallet: 12 to 24 English
words that encode random entropy plus a checksum. From those words,
BIP-39 derives a 64-byte seed, the input of the HD wallet that produces
every account (`0.0.7-dev`).

`VeChainMnemonic` generates, parses and validates mnemonics, and
derives their seed.

```dart
final mnemonic = VeChainMnemonic.generate(); // 12 words
final seed = mnemonic.toSeed(); // 64 bytes
```

## How BIP-39 Works

With 12 words as an example:

1. **Entropy:** 128 random bits (16 bytes).
2. **Checksum:** the first 4 bits of the SHA-256 of the entropy are
   appended (132 bits in total).
3. **Words:** the 132 bits are cut into 12 groups of 11 bits; each
   group (a number from 0 to 2047) is the index of a word in the
   official 2048-word list.
4. **Seed:** PBKDF2-HMAC-SHA512 with the words as the password,
   `"mnemonic" + passphrase` as the salt, 2048 iterations, and a
   64-byte output.

| Words | Entropy | Checksum |
|---|---|---|
| 12 | 128 bits | 4 bits |
| 15 | 160 bits | 5 bits |
| 18 | 192 bits | 6 bits |
| 21 | 224 bits | 7 bits |
| 24 | 256 bits | 8 bits |

The checksum is what detects a mistyped word or two words in the wrong
order.

**Source:** [BIP-39 specification](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)

## Design Decision: Implemented in the SDK

BIP-39 is implemented with pointycastle (`SHA256Digest` for the
checksum, and `PBKDF2KeyDerivator` with `HMac(SHA512Digest(), 128)`
for the seed) instead of a third-party BIP-39 package.

**Why:** the mnemonic is the master secret of every account derived
from it, so the SDK keeps it inside code it controls and tests. The
algorithm is short, pointycastle already provides every primitive,
and the implementation is verified against all 24 official vectors.

**Sources:**
[BIP-39 specification](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) |
[bcgit/pc-dart: pbkdf2.dart](https://github.com/bcgit/pc-dart/blob/master/lib/key_derivators/pbkdf2.dart)

## Design Decision: A Generated, Verified Wordlist

The 2048-word list is not typed by hand. The script
`scripts/generate_bip39_wordlist.dart` downloads the official
`english.txt` from the BIP-39 repository, checks its SHA-256
(`2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda`),
and only then writes it as a Dart constant. A unit test computes the
same SHA-256 over the generated list on every run.

**Why:** a single wrong word would make some valid mnemonics fail, or
map words to the wrong bits. Checking the hash of the official file,
both when generating and in the tests, guarantees the list is
byte-for-byte the official one, and that any accidental edit is caught.

**Source:** [BIP-39 English wordlist](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt)

## Design Decision: English Only, Same Word Counts as VeChain

The SDK supports the English wordlist and 12, 15, 18, 21 or 24 words,
with 12 by default.

**Why:** this is exactly what the official VeChain SDK supports
(`Mnemonic.of`, with the English wordlist from `@scure/bip39`).

**Source:** [vechain-sdk-js: Mnemonic.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/Mnemonic.ts)

## Design Decision: One Normalization for Validation and Derivation

`VeChainMnemonic.parse` trims the phrase, accepts any whitespace
between words, and lowercases them. The same normalized words are
validated and later used to derive the seed.

**Why:** the official SDK lowercases the words when deriving a key
(`toPrivateKey`), but not when validating (`isValid`), so an uppercase
mnemonic would fail validation yet derive keys. Using one
normalization for both removes that inconsistency.

## Design Decision: Optional ASCII Passphrase

`toSeed` accepts an optional passphrase, empty by default, and rejects
passphrases with non-ASCII characters.

**Why:**

- With the default empty passphrase, the seed is exactly the one the
  official VeChain SDK derives, since it never uses a passphrase.
- Supporting a passphrase is what makes the 24 official BIP-39 vectors
  testable: all of them use the passphrase `"TREZOR"`.
- BIP-39 requires Unicode NFKD normalization of the mnemonic and the
  passphrase. English words are ASCII and need none, but a passphrase
  with accents would. The Dart core libraries do not provide NFKD, so
  accepting only ASCII guarantees the seed is always the one BIP-39
  defines, without adding a Unicode dependency.

## Design Decision: The Words Never Leak

- `toString` shows only the word count: `VeChainMnemonic(12 words)`.
- An invalid word is reported by its position ("word 4 is not in the
  BIP-39 English wordlist"), never by the word itself.
- `words` and `entropy` return copies.

**Why:** anyone holding the words controls every account derived from
them. A mnemonic printed in a log, or a word echoed in an error report,
would leak part of that secret. The official SDK follows the same
principle ("words are not leaked").

**Source:** [vechain-sdk-js: Mnemonic.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/Mnemonic.ts)

## Test Vectors

| Source | Data |
|---|---|
| BIP-39 (trezor/python-mnemonic, linked by the specification) | 24 vectors from 12 to 24 words: entropy, mnemonic, and seed with the passphrase `"TREZOR"` |
| vechain-sdk-js (Mnemonic tests) | The mnemonic `ignore empty bird silly journey junior ripple have guard waste between tenant` |
| Independently computed | Its entropy `0x70c9245a645786f26e934d675ef456ef` and its seed without passphrase `0x28bc1962...3c7bb49f` |
| BIP-39 repository | SHA-256 of the official `english.txt` |

The official vectors were converted to Dart automatically from the
official `vectors.json`, without manual copying. The independent values
were computed with Python's `hashlib` and checked against the BIP-39
checksum rule. The same VeChain mnemonic has official private key
vectors, which `0.0.7-dev` uses to verify the full path from mnemonic to
address.

**Sources:**
[BIP-39 test vectors](https://github.com/trezor/python-mnemonic/blob/master/vectors.json) |
[vechain-sdk-js: Mnemonic tests](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/tests/vcdm/mnemonic/Mnemonic.unit.test.ts)

## What 0.0.6-dev Tests Actually Check

**Official BIP-39 vectors**

1. `fromEntropy` produces all 24 official mnemonics.
2. `parse` recovers all 24 official entropies.
3. `toSeed` with the passphrase `"TREZOR"` gives all 24 official seeds.

**The official VeChain mnemonic**

4. It parses with the expected entropy and seed.
5. The default passphrase is the empty passphrase.
6. A passphrase gives a different seed.
7. Every seed is 64 bytes.

**Generation**

8. Each supported word count is generated and round-trips through `parse`.
9. The default is 12 words.
10. Two generated mnemonics are different.
11. An unsupported word count throws.

**Entropy**

12. Unsupported entropy lengths (0, 15, 17, 33 bytes) throw.
13. The entropy is copied, so later changes do not affect it.

**Parsing**

14. Letter case and extra whitespace are ignored.
15. An unsupported number of words throws.
16. An empty phrase throws.
17. An unknown word is reported by position, never by the word itself.
18. A wrong checksum throws.
19. Two swapped words break the checksum.

**Secret protection**

20. A non-ASCII passphrase throws.
21. `toString` shows the word count but never the words.
22. `words` and `entropy` return copies.

**Wordlist**

23. It has exactly 2048 words.
24. It matches the SHA-256 of the official file byte for byte.
25. It is sorted, unique, and lowercase ASCII.
26. It starts with `abandon` and ends with `zoo`.

**Exception**

27. `VeChainMnemonicException` exposes its message.
28. `VeChainMnemonicException.toString` includes the type name and message.
29. `VeChainMnemonicException` is an `Exception`.

See [`test/src/mnemonic/`](https://github.com/nemorixgroup/vechain-flutter-sdk/tree/main/test/src/mnemonic),
[`test/src/exceptions/vechain_mnemonic_exception_test.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/src/exceptions/vechain_mnemonic_exception_test.dart)
and the shared vectors in [`test/support/bip39_vectors.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/support/bip39_vectors.dart).

## Out of Scope for 0.0.6-dev

- **HD derivation:** turning the seed into account keys at
  `m/44'/818'/0'/0` arrives in `0.0.7-dev`.
- **Other wordlists:** not supported by the official VeChain SDK either.
- **Non-ASCII passphrases:** would need Unicode NFKD normalization.
- **Web platform support:** to be evaluated at the Phase 1 closing
  audit (`0.1.0-dev`).

## Related

- Previous: [Signatures](https://github.com/nemorixgroup/VeChain-Knowledge-Base/blob/main/docs-sdk/phase-1/signatures/README.md) (`0.0.5-dev`)
- Next: HD Wallet (`0.0.7-dev`)
- [CHANGELOG entry for 0.0.6-dev](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#006-dev)
- Module 02: Accounts and Keys

## Sources

- [BIP-39 specification](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)
- [BIP-39 English wordlist](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt)
- [BIP-39 test vectors (trezor/python-mnemonic)](https://github.com/trezor/python-mnemonic/blob/master/vectors.json)
- [vechain-sdk-js: Mnemonic.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/Mnemonic.ts)
- [vechain-sdk-js: Mnemonic tests](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/tests/vcdm/mnemonic/Mnemonic.unit.test.ts)
- [bcgit/pc-dart: pbkdf2.dart](https://github.com/bcgit/pc-dart/blob/master/lib/key_derivators/pbkdf2.dart)
