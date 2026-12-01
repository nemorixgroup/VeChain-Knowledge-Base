# Keystore (Web3 Secret Storage)

**Phase:** 1 - Foundations  
**Status:** ✅ Done ([`0.0.8-dev`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#008-dev))  
**Files:** [`vechain_keystore.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/keystore/vechain_keystore.dart) | [`vechain_keystore_exception.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/exceptions/vechain_keystore_exception.dart)

## Summary

A keystore stores a private key encrypted with a password, so an app
can keep it on the device without ever writing the plain key.
`VeChainKeystore` reads and writes the format VeChain uses: Ethereum's
**Web3 Secret Storage Definition, version 3**.

With this release, every Phase 1 feature is in place: an account can be
created, backed up as a mnemonic, derived from an HD wallet, and stored
encrypted.

```dart
final keystore = await VeChainKeystore.encrypt(keyPair, 'my password');
final json = keystore.toJsonString(); // store this

final restored = VeChainKeystore.parse(json);
final unlocked = await restored.decrypt('my password'); // VeChainKeyPair
```

## How a Keystore Works

1. **Key derivation:** the password and a random salt go through a KDF
   (scrypt or PBKDF2) to produce a 32-byte derived key `DK`.
2. **Encryption:** `DK[0..15]` is the AES-128-CTR key, used with a
   random 16-byte IV to encrypt the private key.
3. **MAC:** `keccak256(DK[16..31] ++ ciphertext)`. On decryption, the
   MAC is checked **before** decrypting: if it does not match, the
   password is wrong or the file was changed.

```text
password + salt -- scrypt --> DK (32 bytes)
                             ├-- DK[0..15]  --AES-128-CTR + IV --> ciphertext
                             └-- DK[16..31] --keccak256(... ++ ciphertext) --> mac
```

**Source:** [Ethereum: Web3 Secret Storage Definition](https://ethereum.org/en/developers/docs/data-structures-and-encoding/web3-secret-storage/)

## The Official VeChain Parameters

| Field | Value |
|---|---|
| `version` | `3` |
| `cipher` | `aes-128-ctr`, 16-byte IV |
| `kdf` | `scrypt` |
| `kdfparams` | `n = 131072` (2^17), `r = 8`, `p = 1`, `dklen = 32`, 32-byte salt |
| `id` | Random UUID v4 |

These are the values of the official SDK (`SCRYPT_PARAMS` in both its
ethers-based and experimental implementations). With them, scrypt
needs about `128 x n x r` bytes, that is 128 MiB, per derivation.

**Sources:**
[vechain-sdk-js: keystore constants](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/keystore/cryptography/ethers/const/keystore.ts) |
[vechain-sdk-js: experimental keystore](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/keystore/cryptography/experimental/keystore.ts) |
[RFC 7914: scrypt](https://www.rfc-editor.org/rfc/rfc7914)

## Design Decision: Implemented with pointycastle

Scrypt (`Scrypt`), AES-128-CTR (`CTRStreamCipher` over `AESEngine`) and
PBKDF2 (`PBKDF2KeyDerivator` with `HMac(SHA256Digest(), 64)`) all come
from pointycastle, already a dependency. JSON uses `dart:convert`, and
the UUID v4 is built from `Random.secure()` bytes with the version and
variant bits set by hand.

**Why:** no new dependency, and the test vectors confirm that
pointycastle gives the same results as go-ethereum, OpenSSL and
pycryptodome. pointycastle's `Scrypt.init` throws an `ArgumentError`
on invalid parameters, so the SDK validates them first and never
catches an `Error`.

## Design Decision: Asynchronous, in a Separate Isolate

`encrypt` and `decrypt` return a `Future` and run the key derivation
with `Isolate.run`. The cheap steps (MAC, AES, address) stay on the
calling isolate.

**Why:** scrypt with the official parameters needs 128 MiB and real CPU
time. On the main isolate of a Flutter app it would freeze the UI for
the whole derivation. The official SDK is asynchronous too. On a Mac
mini, the full test suite, which now runs several derivations with
real parameters, still finished in about 24 seconds, the same as
before. Phones are slower, which is exactly why the work runs off the
UI isolate.

`dart:isolate` is not available on the web, which matches the platforms
the package declares today. Web support is evaluated at the Phase 1
closing audit (`0.1.0-dev`).

## Design Decision: Encrypt with Scrypt, Decrypt Scrypt and PBKDF2

Encryption always uses scrypt with the official parameters, and the
public API offers no way to change them. Decryption accepts scrypt and
PBKDF2 with `hmac-sha256`.

**Why:** the specification says PBKDF2 must be supported by every
minimally compliant implementation, and the official SDK's default
mode (ethers) and go-ethereum both read it. The official experimental
mode reads only scrypt. Fixed encryption parameters, like the official
default mode, keep apps from creating weak keystores by accident.

For tests only, `encryptWith` (marked `@visibleForTesting`) takes a
fixed salt, IV and id, and optional scrypt parameters. That allows a
byte-by-byte vector and keeps most tests fast.

## Design Decision: ASCII-Only Passwords

A password with any non-ASCII character is rejected, on encryption and
on decryption.

**Why:** the ecosystem disagrees on how to turn a password into bytes:

| Implementation | Password encoding |
|---|---|
| Official SDK, documentation and default mode (ethers) | UTF-8, NFKC |
| Official SDK, experimental mode (`Txt`) | UTF-8, NFC |
| go-ethereum | UTF-8, no normalization |

For ASCII, the three give exactly the same bytes. For other characters
(`ñ`, `á`) they can differ, and a keystore created in one wallet might
not open in another. Dart also has no Unicode normalization in its core
libraries. This is the same reasoning as the ASCII-only BIP-39
passphrase of `0.0.6-dev`.

**Sources:**
[VeChain Docs: SDK Accounts](https://docs.vechain.org/developer-resources/sdks-and-providers/sdk/accounts) |
[vechain-sdk-js: Txt.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/Txt.ts) |
[go-ethereum: passphrase.go](https://github.com/ethereum/go-ethereum/blob/master/accounts/keystore/passphrase.go)

## Design Decision: Safety Limits on KDF Parameters

The KDF parameters come from the file, so a malicious keystore could
ask for `n = 2^30` and 128 GiB of memory. Decryption rejects:

| Parameter | Limit | Reference |
|---|---|---|
| scrypt memory (`128 x n x r`) | 256 MiB | go-ethereum standard keystore (`n = 2^18`, `r = 8`) |
| scrypt `p` | 16 | - |
| PBKDF2 iterations `c` | 1,048,576 | 4 times the go-ethereum vector (262,144) |

**Why:** these limits accept every keystore that the official SDK and
go-ethereum create, while a hostile file fails fast with a clear
message instead of exhausting the device. They are the SDK's own
choice; neither the specification nor the official SDK sets limits.

## Design Decision: Strict Validation

- Only version `3`, the `aes-128-ctr` cipher and `dklen = 32` are
  accepted, as in the official experimental mode.
- The IV must be 16 bytes, the MAC 32 bytes and the ciphertext 32
  bytes. Every hex field must be valid hex.
- The MAC is compared in constant time.
- The decrypted bytes must be a valid secp256k1 private key.
- The `address` field is optional (the specification's own vectors do
  not have one). When present, it must match the decrypted key, as in
  the official experimental mode ("address/password mismatch").
- `Crypto` with a capital C is also read, as go-ethereum does: Go's
  JSON decoder matches field names without regard to case.

**Why:** a keystore that decrypts to an unexpected account is worse
than one that does not decrypt. Every check fails with a
`VeChainKeystoreException` that names the problem without showing any
secret.

## Design Decision: Reject Keys Shorter Than 32 Bytes

go-ethereum's vectors include two keystores whose secret is a 31-byte
and a 30-byte key. The SDK rejects them.

**Why:** go-ethereum's low-level decryption returns those bytes, but
its full loading path rejects them too: `crypto.ToECDSA` in strict mode
requires exactly 256 bits. `VeChainKeyPair` also requires 32 bytes, so
guessing the missing zeros is not worth the risk.

**Source:** [go-ethereum: plain_test.go](https://github.com/ethereum/go-ethereum/blob/master/accounts/keystore/plain_test.go)

## Design Decision: The go-ethereum Address Format

New keystores write the address in lowercase without `0x`
(`769e8aa3...`), as go-ethereum does. On reading, the address may come
with or without `0x`, in lowercase or with a valid EIP-55 checksum.

**Why:** the official SDK writes it in two different ways depending on
the mode (with `0x` and checksum in the experimental mode, ethers'
format in the default mode). The SDK follows the Ethereum reference
client, and accepts every form on reading.

## Design Decision: Best-Effort Wiping

The derived key, the password bytes and the plain private key are
overwritten with zeros right after use.

**Why:** the official SDK wipes the key and password after use. In
Dart this can only be best effort: the garbage collector may move or
copy memory, and the copies sent to the isolate are not under the
SDK's control. The dartdoc says so, so nobody relies on it as a
guarantee.

## Finding: The ethereum.org Scrypt Vector Is Inconsistent

The specification page publishes a scrypt vector with `n = 262144`,
`r = 8`, `p = 1` and the salt `25710c2c...1034`. With those parameters
and the password `testpassword`, the derived key does **not** match
the published `7446f59e...`, and neither does `r = 1`, `p = 8`. Two
independent scrypt implementations (OpenSSL and pycryptodome) agreed
on that.

go-ethereum keeps the original vector (`n = 262144`, `r = 1`, `p = 8`,
salt `ab0c7876...ba19`) in its test data, and that one verifies
completely: MAC, private key `7a28b5ba...fe9d` and address
`008aeeda...786b`. The SDK tests use the go-ethereum vectors. The
PBKDF2 vector is the same on both pages and verifies.

**Sources:**
[Ethereum: Web3 Secret Storage Definition](https://ethereum.org/en/developers/docs/data-structures-and-encoding/web3-secret-storage/) |
[go-ethereum: v3_test_vector.json](https://github.com/ethereum/go-ethereum/blob/master/accounts/keystore/testdata/v3_test_vector.json)

## Test Vectors

| Source | Data |
|---|---|
| go-ethereum | PBKDF2 vector (`c = 262144`): key `7a28b5ba...fe9d`, address `008aeeda...786b` |
| go-ethereum | Scrypt vector (`n = 262144`, `r = 1`, `p = 8`): same key and address |
| go-ethereum | 31-byte and 30-byte keys (`n = 2`): rejected |
| Own vector, official VeChain parameters | Official SDK test key `0x5434c159...502f`, official test password `password bla bla bla`, salt `00..1f`, IV `00..0f` |

The own vector was computed with two independent scrypt implementations
before writing any Dart code:

```text
derived key  0xdf6c5fcd7bedd8c99646b1463adbe76db9f2de6a2ece23d87fc35e328af12d7b
ciphertext   0x5e6a067d0456b82e144aca09b44bde7a731e3039ce005b937643ea6dddc39cd9
mac          0xf0493347b4fb97205fb7e51b866bff49e26338ff53e76a096af170036ac2d87c
address      0x769E8AA372c8309c834EA6749B88861FF73581FF
```

The official SDK tests use random keys, so they have no fixed vectors;
its fixed cases (the test password, version 4 rejected, a wrong
password rejected) are reproduced in the SDK tests. All vectors live in
`test/support/keystore_vectors.dart`.

## What 0.0.8-dev Tests Actually Check

**Official VeChain parameters**

1. `encryptWith` produces the expected keystore byte by byte.
2. `decrypt` recovers the official key and address.
3. `encrypt` uses the official format, two encryptions of the same key have a different id and salt, and the result decrypts.

**go-ethereum vectors**

4. The PBKDF2 vector decrypts to the expected key and address.
5. The scrypt vector decrypts to the expected key and address.
6. The 31-byte key vector is rejected.
7. The 30-byte key vector is rejected.

**Round trip**

8. `parse(toJsonString)` decrypts to the same key pair.
9. A keystore without an address still decrypts.
10. An address with `0x` and checksum is accepted.
11. `Crypto` with a capital C is accepted.
12. An empty password works.

**Decryption failures**

13. A wrong password throws (official case).
14. A modified ciphertext throws.
15. An address of another account throws.
16. A non-ASCII password throws.

**Encryption failures**

17. A non-ASCII password throws.
18. An empty salt throws.
19. An IV that is not 16 bytes throws.
20. Scrypt parameters above the limits throw.

**Parsing**

21. Text that is not JSON is rejected.
22. JSON that is not an object is rejected.
23. Version 4 is rejected (official case).
24. An id that is not a string is rejected.
25. A malformed address is rejected.
26. A missing `crypto` object is rejected.
27. Another cipher is rejected.
28. Another KDF is rejected.
29. A `dklen` other than 32 is rejected.
30. An IV that is not 16 bytes is rejected.
31. A MAC that is not 32 bytes is rejected.
32. A field that is not hex is rejected.
33. An empty salt is rejected.

**KDF parameters**

34. A scrypt `n` that is not a power of 2 is rejected.
35. A scrypt `r` of 0 is rejected.
36. A scrypt `p` above 16 is rejected.
37. Scrypt parameters that need more than 256 MiB are rejected.
38. The go-ethereum standard scrypt parameters are accepted.
39. A PBKDF2 PRF other than `hmac-sha256` is rejected.
40. More PBKDF2 iterations than the limit are rejected.

**`isValid`**

41. It is true for a supported keystore.
42. It is false for an invalid keystore (official case).

**Secret protection**

43. `toString` shows only the id and the address.
44. The JSON never contains the private key or the password.

**Exception**

45. `VeChainKeystoreException` exposes its message.
46. `VeChainKeystoreException.toString` includes the type name and message.
47. `VeChainKeystoreException` is an `Exception`.

See [`test/src/keystore/vechain_keystore_test.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/src/keystore/vechain_keystore_test.dart),
[`test/src/exceptions/vechain_keystore_exception_test.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/src/exceptions/vechain_keystore_exception_test.dart)
and the shared vectors in [`test/support/keystore_vectors.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/support/keystore_vectors.dart).

## Out of Scope for 0.0.8-dev

- **Non-ASCII passwords:** may be added if a reliable NFKC
  implementation becomes available for Dart.
- **Configurable encryption parameters:** the public API always uses
  the official values.
- **Older formats:** version 1 keystores and other ciphers (such as
  `aes-128-cbc`) are not read.
- **Web platform support:** to be evaluated at the Phase 1 closing
  audit (`0.1.0-dev`).

## Related

- Previous: [HD Wallet](https://github.com/nemorixgroup/VeChain-Knowledge-Base/blob/main/docs-sdk/phase-1/hd-wallet/README.md) (`0.0.7-dev`)
- Next: Phase 1 Closing Audit (`0.1.0-dev`)
- [CHANGELOG entry for 0.0.8-dev](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#008-dev)
- [Module 02: Accounts and Keys](https://github.com/nemorixgroup/VeChain-Knowledge-Base/blob/main/module-02-accounts-and-keys/README.md) - keystores explained from zero

## Sources

- [Ethereum: Web3 Secret Storage Definition](https://ethereum.org/en/developers/docs/data-structures-and-encoding/web3-secret-storage/)
- [RFC 7914: The scrypt Password-Based Key Derivation Function](https://www.rfc-editor.org/rfc/rfc7914)
- [VeChain Docs: SDK Accounts](https://docs.vechain.org/developer-resources/sdks-and-providers/sdk/accounts)
- [vechain-sdk-js: keystore.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/keystore/keystore.ts)
- [vechain-sdk-js: ethers keystore](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/keystore/cryptography/ethers/keystore.ts)
- [vechain-sdk-js: keystore constants](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/keystore/cryptography/ethers/const/keystore.ts)
- [vechain-sdk-js: experimental keystore](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/keystore/cryptography/experimental/keystore.ts)
- [vechain-sdk-js: keystore tests](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/tests/keystore/keystore.unit.test.ts)
- [vechain-sdk-js: Txt.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/Txt.ts)
- [go-ethereum: v3_test_vector.json](https://github.com/ethereum/go-ethereum/blob/master/accounts/keystore/testdata/v3_test_vector.json)
- [go-ethereum: passphrase.go](https://github.com/ethereum/go-ethereum/blob/master/accounts/keystore/passphrase.go)
- [go-ethereum: plain_test.go](https://github.com/ethereum/go-ethereum/blob/master/accounts/keystore/plain_test.go)
- [bcgit/pc-dart: scrypt.dart](https://github.com/bcgit/pc-dart/blob/master/lib/key_derivators/scrypt.dart)
- [bcgit/pc-dart: ctr.dart](https://github.com/bcgit/pc-dart/blob/master/lib/stream/ctr.dart)
- [bcgit/pc-dart: pbkdf2.dart](https://github.com/bcgit/pc-dart/blob/master/lib/key_derivators/pbkdf2.dart)
- [Dart API: Isolate.run](https://api.dart.dev/dart-isolate/Isolate/run.html)
