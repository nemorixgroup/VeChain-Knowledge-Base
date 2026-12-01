# HD Wallet (BIP-32)

**Phase:** 1 - Foundations  
**Status:** ✅ Done ([`0.0.7-dev`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#007-dev))  
**Files:** [`vechain_hdkey.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/hdkey/vechain_hdkey.dart) | [`vechain_hdkey_exception.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/exceptions/vechain_hdkey_exception.dart) | [`vechain_secp256k1.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/crypto/vechain_secp256k1.dart)

## Summary

A hierarchical deterministic (HD) wallet derives a whole tree of keys
from one seed, so backing up a single mnemonic is enough to restore
every account. `VeChainHDKey` is one node of that tree: it derives its
children, exposes its address, and signs through its key pair.

With this release, the path from the words a user writes down to an
account address is complete:

```text
mnemonic -> seed (0.0.6-dev) -> HD node m/44'/818'/0'/0 -> child i -> address
```

```dart
final root = VeChainHDKey.fromMnemonic(mnemonic); // m/44'/818'/0'/0
print(root.deriveChild(0).address); // first account
```

## How BIP-32 Works

1. **Master node:** `HMAC-SHA512(key: "Bitcoin seed", data: seed)`. The
   first 32 bytes are the master private key; the last 32 are the
   **chain code**, extra entropy that keeps children unpredictable
   without it.
2. **Child `i`:** `HMAC-SHA512(key: chainCode, data: data || i)`. The
   first 32 bytes (IL) are added to the parent key modulo n; the last
   32 are the child chain code.
3. **Two kinds of children:**
   - **Normal** (`i < 2^31`): `data` is the parent's compressed public
     key, so child public keys can be derived without any private key.
   - **Hardened** (`i ≥ 2^31`, written with `'`): `data` is `0x00` plus
     the parent's private key, so they need the private key.

**Source:** [BIP-32 specification](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki)

## The VeChain Derivation Path

```text
m / 44' / 818' / 0' / 0 / i
│   │     │      │    │   └── account number: 0, 1, 2...
│   │     │      │    └────── 0 = external (receiving) addresses, BIP-44
│   │     │      └─────────── account 0
│   │     └────────────────── 818 = VeChain, registered in SLIP-44
│   └──────────────────────── 44 = the BIP-44 purpose
└──────────────────────────── master node
```

The official SDK defines `VET_DERIVATION_PATH = "m/44'/818'/0'/0"` and
obtains each account with `deriveChild(i)` on that node. The SDK
exposes the same value as `VeChainHDKey.vetDerivationPath`, and
`fromMnemonic` returns that node by default.

**Sources:**
[vechain-sdk-js: HDKey.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/hdkey/HDKey.ts) |
[BIP-44 specification](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) |
[SLIP-44 registered coin types](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)

## Design Decision: Implemented in the SDK

BIP-32 is implemented with pointycastle: `HMac(SHA512Digest(), 128)`
for every derivation step, and point addition for public derivation.
Point compression and validation reuse the internal
`VeChainSecp256k1` class.

**Why:** like the mnemonic, the HD tree holds the keys of every
account, so the SDK keeps it inside code it controls. The algorithm is
short and is verified against the official BIP-32 vectors and the
official VeChain addresses.

## Design Decision: Accept Every Valid BIP-32 Path

`derive` accepts any syntactically valid path: `m` followed by
`/`-separated decimal indexes, each optionally hardened with `'`, every
index below 2^31. Malformed paths throw `VeChainHDKeyException`.

**Why:** the official SDK is inconsistent here. Its
`isDerivationPathValid` only accepts three hardened levels followed by
one or two normal ones (it rejects `m/0'/1'/2/3'/4'`), but its `derive`
accepts any valid path, and its own tests derive `m/0/1` and
`m/0/1/4/2/4/3`. The SDK follows what the official `derive` does, and
rejects the same malformed paths the official tests use
(`m/0/1/4/2/4/h`, `0/1/4/2/4/h`).

**Source:** [vechain-sdk-js: HDKey tests](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/tests/hdkey/HDKey.unit.test.ts)

## Design Decision: A Validated Mnemonic as Input

`VeChainHDKey.fromMnemonic` takes a `VeChainMnemonic`, not a list of
words, plus an optional ASCII passphrase.

**Why:** a `VeChainMnemonic` has already passed the word and checksum
checks of `0.0.6-dev`, so the HD key never derives accounts from an
unchecked phrase. The official SDK takes the raw words.

## Design Decision: Watch-Only Nodes

`VeChainHDKey.fromPublicKey(publicKey, chainCode)` creates a node with
no private key. It derives normal children by adding the point of IL
to the parent public key, so it produces the same addresses as the
full node. It cannot sign or derive hardened children, and
`privateKey` returns null.

**Why:** the official SDK offers the same capability. It lets, for
example, a server generate receiving addresses without ever holding a
private key.

**Source:** [vechain-sdk-js: HDKey.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/hdkey/HDKey.ts)

## Design Decision: Throw on an Invalid Child

BIP-32 says that if an index produces an invalid key (IL ≥ n, or a
child key of zero), the wallet should move to the next index. The SDK
throws `VeChainHDKeyException` instead.

**Why:** the odds are about 1 in 2^127, but if `deriveChild(5)`
silently returned child 6, an app would show or use a different account
than the one requested. Throwing makes the event visible, and the
message suggests using the next index explicitly.

## Design Decision: Extended Keys Out of Scope

Extended keys (`xprv`/`xpub`, Base58Check) are not implemented yet.
Nodes are created and restored from raw keys and chain codes, as the
official `fromPrivateKey` and `fromPublicKey` do.

**Why:** VeChain wallets rarely expose extended keys, and leaving them
out keeps this release focused on derivation. To still test against
the official BIP-32 vectors, each official `xprv` was decoded (with its
Base58Check checksum verified) into its raw chain code and private key.

## Design Decision: The Chain Code Is Sensitive

Getters return copies, and `toString` shows only the depth, index,
address and watch-only flag, never the private key or the chain code.

**Why:** this is a property of BIP-32 itself: a public key plus its
chain code reveals the public keys of every normal child, and if one
normal child's private key also leaks, the parent private key can be
computed. The chain code is therefore treated almost like a private
key.

## Supporting Change: Shared Public Key Compression

Public key compression moved from a private method of `VeChainKeyPair`
to `VeChainSecp256k1.compressPublicKey`, which also validates the key.
`VeChainHDKey.fromPublicKey` needs it for keys received from outside,
and `VeChainKeyPair` now uses the same implementation.

## Test Vectors

| Source | Data |
|---|---|
| BIP-32 specification | Test vectors 1 and 2: 12 nodes with normal and hardened children and extreme indexes (`1000000000`, `2147483647'`, `2147483646'`) |
| vechain-sdk-js (HDKey tests) | Addresses of accounts 0 to 4 under `m/44'/818'/0'/0` for the official test mnemonic |
| vechain-sdk-js (Mnemonic tests) | Private keys at `m/44'/818'/0'/0/0`, `m/0/1` and `m/0/1/4/2/4/3` |

Every vector was recomputed with a separate BIP-32 implementation
written from scratch (HMAC-SHA512 and secp256k1 arithmetic in Python),
and all of them matched. The converted BIP-32 vectors live in
`test/support/bip32_vectors.dart`.

| Account | Official address |
|---|---|
| 0 | `0x339Fb3C438606519E2C75bbf531fb43a0F449A70` |
| 1 | `0x5677099D06Bc72f9da1113aFA5e022feEc424c8E` |
| 2 | `0x86231b5CDCBfE751B9DdCD4Bd981fC0A48afe921` |
| 3 | `0xd6f184944335f26Ea59dbB603E38e2d434220fcD` |
| 4 | `0x2AC1a0AeCd5C80Fb5524348130ab7cf92670470A` |

## What 0.0.7-dev Tests Actually Check

**Official BIP-32 vectors**

1. Every node matches the official private key and chain code.
2. Every node matches the official public key.
3. Depth and index follow the path.

**The official VeChain mnemonic**

4. `fromMnemonic` derives the official addresses of accounts 0 to 4.
5. Account 0 has the official private key.
6. The custom paths `m/0/1` and `m/0/1/4/2/4/3` give the official private keys.
7. `deriveChild(i)` equals the full path to account `i`.
8. A passphrase gives different accounts.

**`fromPrivateKey`**

9. A restored node derives the official addresses.
10. A chain code that is not 32 bytes throws (official case).
11. An invalid private key throws (official cases).
12. Its inputs are copied.

**Watch-only (`fromPublicKey`)**

13. It derives the official addresses with no private key.
14. Public derivation matches the official BIP-32 public keys.
15. A hardened child throws.
16. `keyPair` throws.
17. An invalid chain code or public key throws (official cases).

**`keyPair`**

18. Account 0 signs and recovers as the official address.

**Paths and indexes**

19. `m` returns the same node.
20. The official invalid paths and other malformed ones are rejected.
21. Every valid BIP-32 path shape is accepted, including one the official `isDerivationPathValid` rejects.
22. An index of 2^31 or more in a path is rejected.
23. `deriveChild` rejects indexes outside `[0, 2^31 - 1]`.
24. A hardened `deriveChild` equals the hardened path.

**Seeds**

25. Seeds of 16 to 64 bytes are accepted, and others rejected.

**Secret protection**

26. `toString` never shows the private key or the chain code.
27. Getters return copies.

**Exception**

28. `VeChainHDKeyException` exposes its message.
29. `VeChainHDKeyException.toString` includes the type name and message.
30. `VeChainHDKeyException` is an `Exception`.

See [`test/src/hdkey/vechain_hdkey_test.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/src/hdkey/vechain_hdkey_test.dart),
[`test/src/exceptions/vechain_hdkey_exception_test.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/src/exceptions/vechain_hdkey_exception_test.dart)
and the shared vectors in [`test/support/bip32_vectors.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/support/bip32_vectors.dart).

## Out of Scope for 0.0.7-dev

- **Extended keys (`xprv`/`xpub`):** may be added later if a feature
  needs them.
- **Encrypted keystores:** arrive in `0.0.8-dev`.
- **Web platform support:** to be evaluated at the Phase 1 closing
  audit (`0.1.0-dev`).

## Related

- Previous: [Mnemonic](https://github.com/nemorixgroup/VeChain-Knowledge-Base/blob/main/docs-sdk/phase-1/mnemonic/README.md) (`0.0.6-dev`)
- Next: Keystore (`0.0.8-dev`)
- [CHANGELOG entry for 0.0.7-dev](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#007-dev)
- Module 02: Accounts and Keys

## Sources

- [BIP-32 specification](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki)
- [BIP-44 specification](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki)
- [SLIP-44 registered coin types](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)
- [vechain-sdk-js: HDKey.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/hdkey/HDKey.ts)
- [vechain-sdk-js: HDKey tests](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/tests/hdkey/HDKey.unit.test.ts)
- [vechain-sdk-js: Mnemonic tests](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/tests/vcdm/mnemonic/Mnemonic.unit.test.ts)
- [bcgit/pc-dart: hmac.dart](https://github.com/bcgit/pc-dart/blob/master/lib/macs/hmac.dart)
