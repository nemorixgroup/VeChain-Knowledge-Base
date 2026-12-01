# Module 02: Accounts and Keys

This module explains how a VeChainThor account is born and protected: the private key that controls it, the public key and address derived from it, the signatures that prove ownership, and the three standards wallets use to back up and store keys safely: mnemonics, HD derivation, and keystores.

## Table of Contents

1. [Accounts on VeChainThor](#1-accounts-on-vechainthor)
2. [Private and Public Keys](#2-private-and-public-keys)
3. [Addresses](#3-addresses)
4. [Signatures](#4-signatures)
5. [Mnemonics (BIP-39)](#5-mnemonics-bip-39)
6. [HD Derivation (BIP-32 and BIP-44)](#6-hd-derivation-bip-32-and-bip-44)
7. [Keystores (Web3 Secret Storage)](#7-keystores-web3-secret-storage)
8. [Putting It All Together](#8-putting-it-all-together)
9. [What This Means for vechain_flutter_sdk](#9-what-this-means-for-vechain_flutter_sdk)
10. [Summary](#summary)
11. [Sources](#sources)

## 1. Accounts on VeChainThor

### What It Is

An account is an entity on the blockchain identified by an address. It holds a VET balance, a VTHO balance, and, if it is a smart contract, code and storage.

### Two Kinds of Accounts

- **Externally owned accounts (EOA):** controlled by a private key, usually generated in a wallet. Only an EOA can sign and send a transaction.
- **Smart contracts:** deployed program code. They have no private key; they act only when a transaction calls them.

When the Thor REST API returns an account, the `hasCode` flag tells them apart: `true` means a smart contract.

### Why It Matters

Everything in this module is about EOAs. Creating one costs nothing and does not touch the network: an account exists as soon as someone holds a valid private key. It appears "on chain" only when it receives funds or sends its first transaction.

> **Simple example:** generating 1,000 accounts in your app is free and works offline. None of them will show up on the explorer until something is sent to them.

## 2. Private and Public Keys

### What It Is

VeChainThor uses the same elliptic curve as Bitcoin and Ethereum: **secp256k1**.

- A **private key** is a random 32-byte number. It must be between `1` and `n - 1`, where `n` is the order of the curve.
- A **public key** is a point on the curve, computed as `privateKey x G` (G is the curve's generator point).

### Why It Matters

Going from private key to public key is fast. Going back is computationally infeasible. This is why the public key can be shared freely while the private key must never leave the user's control: **whoever has the private key owns the account**.

### Technical Details

| Item | Size | Format |
|---|---|---|
| Private key | 32 bytes | Integer in `[1, n - 1]` |
| Uncompressed public key | 65 bytes | `0x04` + X (32 bytes) + Y (32 bytes) |
| Compressed public key | 33 bytes | `0x02` (Y even) or `0x03` (Y odd) + X (32 bytes) |

The compressed form works because, for a given X, there are only two possible Y values, one even and one odd. One prefix byte is enough to pick the right one.

> **Simple example:** a private key is like the combination of a safe, and the public key is like the safe's serial number. You can publish the serial number; anyone who learns the combination can open the safe.

## 3. Addresses

### What It Is

An address is the 20-byte identifier of an account, written as `0x` followed by 40 hexadecimal characters. VeChainThor addresses have exactly the same format as Ethereum addresses.

### How It Is Derived

1. Take the uncompressed public key and drop the `0x04` prefix (64 bytes remain).
2. Hash those 64 bytes with **Keccak-256** (the original Keccak, not the standardized SHA3-256).
3. Keep the **last 20 bytes** of the hash.

### Worked Example

Using the private key from the official VeChain SDK tests:

```text
private key  0x5434c159b817c377a55f6be66369622976014e78bce2adfd3e44e5de88ce502f

public key   0x04 a6711e14234b1d4e69aeed2acf18b9c3bd0e97db317b509516bd3a87e5b73268
                  5ccaf855d9f8a955bc1f420b4ebf8f682c2e480d98a360e7fd0c08e6eef65607

keccak256    0x6c6830544b7769ef9fa2453d 769e8aa372c8309c834ea6749b88861ff73581ff
                                        └──────────── last 20 bytes ───────────┘

address      0x769E8AA372c8309c834EA6749B88861FF73581FF
```

### The Checksum (EIP-55)

Notice the mix of upper and lower case in the address above. That is the **EIP-55 checksum**: each letter is uppercased or not depending on the Keccak-256 hash of the lowercase address. If a user mistypes one character, the capitalization no longer matches and the error is caught before any funds move.

- An all-lowercase or all-uppercase address carries no checksum and is accepted as is.
- A mixed-case address must match the checksum exactly.

> **Simple example:** changing the first `E` in `0x769E8A...` to `e` gives a mixed-case address whose capitalization is wrong, so it is rejected, even though it points to the same 20 bytes.

## 4. Signatures

### What It Is

A signature proves that the owner of a private key approved a specific piece of data, without revealing the key. VeChainThor signs **32-byte hashes**: for transactions, the hash is computed with **BLAKE2b-256** (Module 04).

### Signature Layout

A VeChain signature is 65 bytes:

```text
r (32 bytes) | s (32 bytes) | v (1 byte: 0 or 1)
```

- `r` and `s` are the two numbers of a standard ECDSA signature.
- `v` is the **recovery byte**. Note that VeChain uses `0` or `1`, not the `27` or `28` common in Ethereum messages.

### Why the Recovery Byte Matters

From a hash and a signature, anyone can **recover the signer's public key**, and from it the address. That is why a VeChain transaction does not carry a "from" field: the node recovers the origin from the signature.

### The Low-S Rule

For every valid ECDSA signature `(r, s)`, the signature `(r, n - s)` is also valid. To avoid two valid encodings of the same approval (malleability), VeChainThor's transaction pool rejects signatures whose `s` is greater than `n / 2`. Signers must always produce the "low-S" form.

> **Simple example:** it is like a notary who only accepts dates written as `YYYY-MM-DD`. `2026-11-30` and `30/11/2026` mean the same day, but only one form is valid, so there is exactly one way to record each approval.

## 5. Mnemonics (BIP-39)

### What It Is

A mnemonic (also called a recovery or seed phrase) is a list of 12 to 24 common English words that encodes random data from which all of a wallet's keys are derived.

### Why It Matters

A 32-byte private key in hexadecimal is easy to mistype and hard to write down. Twelve words are much easier to back up on paper and to read back correctly. The official guidance is clear: keep the mnemonic safe, never share it, never store it online. **If you lose your mnemonic, you lose your funds.**

### How It Works

1. Generate random **entropy** (128 to 256 bits).
2. Append a **checksum**: the first bits of the entropy's SHA-256 hash.
3. Split the result into 11-bit groups. Each group is a number from 0 to 2047, used as an index into the official **2,048-word** English list.

| Entropy | Checksum | Words |
|---|---|---|
| 128 bits | 4 bits | 12 |
| 160 bits | 5 bits | 15 |
| 192 bits | 6 bits | 18 |
| 224 bits | 7 bits | 21 |
| 256 bits | 8 bits | 24 |

The official VeChain SDK supports these five lengths and generates 12 words by default.

### From Words to Seed

The words are turned into a 64-byte **seed** with PBKDF2-HMAC-SHA512, 2,048 iterations, using `"mnemonic"` plus an optional passphrase as the salt. The seed is the input to HD derivation (Section 6).

> **Simple example:** the checksum works like the last digit of a credit card number. If the user swaps two words or misspells one, the checksum almost always fails and the wallet says "invalid phrase" instead of silently opening a different, empty wallet.

### The Optional Passphrase

A passphrase (sometimes called the "25th word") changes the seed completely. The same 12 words with a different passphrase produce entirely different accounts. It adds protection if the words are stolen, but if the passphrase is forgotten, the funds are lost too.

## 6. HD Derivation (BIP-32 and BIP-44)

### What It Is

A **hierarchical deterministic (HD)** wallet derives a whole tree of keys from a single seed. Each node in the tree has a key and a **chain code** (32 extra bytes of entropy), and can derive children by index.

### Why It Matters

With HD derivation, one mnemonic backs up every account a user will ever create. Restoring the 12 words on a new phone regenerates exactly the same accounts, in the same order.

### Normal and Hardened Children

- **Normal** children (index `0` to `2^31 - 1`) can be derived from the parent's **public** key. This allows watch-only wallets.
- **Hardened** children (index `2^31` and above, written with `'`) need the parent's **private** key. They isolate branches from each other.

### The VeChain Derivation Path

```text
m / 44' / 818' / 0' / 0 / i
│   │     │      │    │   └── account index: 0, 1, 2...
│   │     │      │    └────── 0 = external (receiving) chain
│   │     │      └─────────── account 0
│   │     └────────────────── 818 = VeChain's registered coin type (SLIP-44)
│   └──────────────────────── 44 = BIP-44 purpose
└──────────────────────────── master node
```

The official VeChain SDK defines this path as `m/44'/818'/0'/0` and gets each account with `deriveChild(i)`.

| Account | Address (official test mnemonic) |
|---|---|
| 0 | `0x339Fb3C438606519E2C75bbf531fb43a0F449A70` |
| 1 | `0x5677099D06Bc72f9da1113aFA5e022feEc424c8E` |
| 2 | `0x86231b5CDCBfE751B9DdCD4Bd981fC0A48afe921` |

> **Simple example:** the same 12 words entered in a wallet that uses the Ethereum path (`m/44'/60'/0'/0`) produce **different** addresses, because coin type `60` and coin type `818` are different branches of the tree. The private keys and addresses are compatible in format, but the paths are not the same.

### Watch-Only Wallets

A node built from a public key and its chain code can derive the public keys and addresses of all its normal children, without any private key. A server can generate receiving addresses for users this way, while signing stays on the phone.

### Security Note on the Chain Code

The chain code is not a private key, but it is sensitive: a parent public key plus its chain code reveals every normal child's public key, and if one normal child's private key also leaks, the parent private key can be computed. Treat chain codes as secrets.

## 7. Keystores (Web3 Secret Storage)

### What It Is

A keystore is a JSON file that holds a private key **encrypted with a password**. VeChain uses Ethereum's standard format, the **Web3 Secret Storage Definition, version 3**.

### Why It Matters

A mnemonic is for backup; a keystore is for storage. An app needs to keep the key on the device between sessions, and storing it in plain text would expose it to anyone who reads the device's storage. A keystore lets the app store only ciphertext and ask for the password when it needs to sign.

### How It Works

1. **Stretch the password:** a key derivation function (KDF) turns the password and a random **salt** into a 32-byte derived key. The official VeChain SDK uses **scrypt** with `N = 131072` (2^17), `r = 8`, `p = 1`.
2. **Encrypt:** the first 16 bytes of the derived key are used as the key for **AES-128-CTR**, with a random 16-byte IV, to encrypt the private key.
3. **Authenticate:** the **MAC** is `keccak256(derivedKey[16..31] ++ ciphertext)`. On decryption, a MAC mismatch means the password is wrong (or the file was altered).

### Why Scrypt Is Slow on Purpose

Scrypt is designed to be expensive in both time and memory. With the official parameters it needs about `128 x N x r` bytes, that is **128 MiB** of memory per attempt. For the real user this is a short wait once; for an attacker trying millions of passwords, it is a huge cost.

### The Format

```json
{
  "version": 3,
  "id": "<random UUID v4>",
  "address": "<account address>",
  "crypto": {
    "cipher": "aes-128-ctr",
    "cipherparams": { "iv": "<16 random bytes, hex>" },
    "ciphertext": "<encrypted private key, hex>",
    "kdf": "scrypt",
    "kdfparams": {
      "dklen": 32,
      "n": 131072,
      "r": 8,
      "p": 1,
      "salt": "<32 random bytes, hex>"
    },
    "mac": "<keccak256 of derivedKey[16..31] and ciphertext, hex>"
  }
}
```

### Practical Notes

- **The password is normalized:** the official SDK notes that passwords are encoded as UTF-8 in **NFKC** form, so the same password typed on different keyboards gives the same bytes.
- **The address field is in clear text:** anyone who sees the file learns which account it holds, even without the password.
- **Salt, IV, and UUID must be random** for every new keystore. Encrypting the same key twice gives two different files.

> **Simple example:** a keystore is like a safe-deposit box. The bank (your app's storage) keeps the box, but only the password opens it, and the box is built so that trying combinations one by one takes far too long.

## 8. Putting It All Together

```text
               BIP-39                 BIP-32 / BIP-44
  entropy ───> 12 words ───> seed ───> m/44'/818'/0'/0/i ───> private key
                                                                  │
                                                       secp256k1  │
                                                                  ▼
                                address <── keccak256 <── public key

  private key + password ───> scrypt + AES-128-CTR ───> keystore JSON
  private key + hash ───> ECDSA (low-S) ───> 65-byte signature
```

A typical mobile wallet flow:

1. **Create:** generate 12 words and ask the user to write them down.
2. **Derive:** compute the seed and derive account 0 at `m/44'/818'/0'/0/0`.
3. **Store:** encrypt the private key into a keystore with the user's password.
4. **Use:** when signing, decrypt the keystore, sign, and discard the plain key.
5. **Restore:** on a new device, the same 12 words derive the same accounts.

## 9. What This Means for vechain_flutter_sdk

| Concept | SDK Class | Version |
|---|---|---|
| secp256k1 keys and addresses with EIP-55 | `VeChainKeyPair`, `VeChainAddress` | `0.0.4-dev` |
| Low-S signatures and recovery | `VeChainSignature` | `0.0.5-dev` |
| BIP-39 mnemonics and seeds | `VeChainMnemonic` | `0.0.6-dev` |
| BIP-32 derivation at `m/44'/818'/0'/0`, watch-only nodes | `VeChainHDKey` | `0.0.7-dev` |
| Password-encrypted keystores | Keystore support | `0.0.8-dev` |

The design decisions behind each class, with test vectors and sources, are in [docs-sdk/phase-1](../docs-sdk/README.md#phase-1---foundations).

## Summary

- Externally owned accounts are controlled by a **private key**; smart contracts have code instead.
- VeChainThor uses **secp256k1** keys and Ethereum-style addresses: the last 20 bytes of the **Keccak-256** hash of the public key, with the **EIP-55** checksum.
- Signatures are **65 bytes** (`r | s | v`), with `v` equal to `0` or `1`, and must be **low-S**.
- A **BIP-39 mnemonic** backs up the wallet; its checksum catches typos.
- **BIP-32** derives every account from one seed; VeChain uses `m/44'/818'/0'/0`, a different branch from Ethereum.
- A **keystore** stores the private key encrypted with a password, using scrypt and AES-128-CTR.

## Sources

- [VeChain Docs: SDK Accounts (mnemonics, HDKey, keystore)](https://docs.vechain.org/developer-resources/sdks-and-providers/sdk/accounts)
- [VeChain Docs: Read Accounts](https://docs.vechain.org/developer-resources/how-to-build-on-vechain/read-data/read-accounts)
- [VeChain Docs: Sync2 Wallet (mnemonic safety)](https://docs.vechain.org/core-concepts/wallets/sync/user-guide/wallet)
- [VeChain Academy: How to Read Accounts on VeChain](https://academy.vechain.org/guides/how-to-read-accounts-on-vechain)
- [vechain-sdk-js: Secp256k1.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/secp256k1/Secp256k1.ts)
- [vechain-sdk-js: Address.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/Address.ts)
- [vechain-sdk-js: Mnemonic.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/Mnemonic.ts)
- [vechain-sdk-js: HDKey.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/hdkey/HDKey.ts)
- [vechain-sdk-js: keystore (scrypt parameters)](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/keystore/cryptography/ethers/const/keystore.ts)
- [vechain-sdk-js: keystore types](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/keystore/types.d.ts)
- [vechain/thor: txpool/tx_pool.go (low-S enforcement)](https://github.com/vechain/thor/blob/master/txpool/tx_pool.go)
- [Ethereum: Web3 Secret Storage Definition](https://ethereum.org/en/developers/docs/data-structures-and-encoding/web3-secret-storage/)
- [EIP-55: Mixed-case checksum address encoding](https://eips.ethereum.org/EIPS/eip-55)
- [BIP-32 specification](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki)
- [BIP-39 specification](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)
- [BIP-44 specification](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki)
- [SLIP-44 registered coin types](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)
- [RFC 7914: The scrypt Password-Based Key Derivation Function](https://www.rfc-editor.org/rfc/rfc7914)

---

*Last updated: December 2026*  
*Maintained by: [Miguel Fagundez](https://github.com/miguelfagundez) & [Nemorix Group, LLC](https://github.com/nemorixgroup)*
