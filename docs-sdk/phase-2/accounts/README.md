# Accounts

**Phase:** 2 - Thor REST Client  
**Status:** ✅ Done ([`0.1.2-dev`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#012-dev))  
**Files:** [`vechain_accounts_module.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/client/accounts/vechain_accounts_module.dart) | [`vechain_account.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/client/accounts/vechain_account.dart) | [`vechain_revision.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/client/vechain_revision.dart) | [`vechain_units.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/units/vechain_units.dart)

## Summary

`0.1.2-dev` adds the first typed reads of the SDK: an account's VET
balance, VTHO balance, contract bytecode and contract storage, now or
at any past block. Two building blocks arrive with it and will be
reused by the rest of Phase 2: `VeChainRevision`, to say which block a
query refers to, and `VeChainUnits`, to show amounts in wei as text.

```dart
final account = await client.accounts.getAccount(address);
print(VeChainUnits.format(account.balance)); // VET, e.g. "12.5"
print(VeChainUnits.format(account.energy)); // VTHO

final atGenesis = await client.accounts.getAccount(
  address,
  revision: VeChainRevision.number(0),
);
final code = await client.accounts.getCode(address); // empty: not a contract
```

## The Official Endpoints

| Endpoint | Answer | SDK method |
|---|---|---|
| `GET /accounts/{address}` | `{balance, energy, hasCode}` | `getAccount` |
| `GET /accounts/{address}/code` | `{code}`, `"0x"` if not a contract | `getCode` |
| `GET /accounts/{address}/storage/{key}` | `{value}`, 32 bytes | `getStorage` |

What the node's own code shows (`api/accounts/accounts.go`):

- `balance` (VET) and `energy` (VTHO) are in wei, serialized with
  `math.HexOrDecimal256`. The node writes them in hexadecimal
  (`"0x47ff1f90327aa0f8e"`), and the type also accepts decimal.
- The VTHO balance is computed with
  `builtin.Energy.Native(state, header.Timestamp())`, at the time of
  the block queried, so it can change between blocks without any
  transaction.
- A revision that does not exist is answered with HTTP 400, unlike
  `/blocks`, which answers `null`.

`/storage/raw/{key}` is left out: the specification says it is not a
general purpose API.

**Sources:**
[vechain/thor: thor.yaml](https://github.com/vechain/thor/blob/master/api/doc/thor.yaml) |
[vechain/thor: accounts.go](https://github.com/vechain/thor/blob/master/api/accounts/accounts.go)

## Design Decision: Endpoints Grouped in Modules

The methods live in `VeChainAccountsModule`, reached as
`client.accounts`, created once on first use (`late final`).

**Why:** the official SDK groups them the same way
(`thorClient.accounts.getAccount`). Phase 2 adds blocks, transactions,
fees and simulation; with modules, `VeChainThorClient` does not grow
with every endpoint, and each module is documented and tested on its
own.

The module's constructor stays public, because the analyzer does not
allow `@internal` on an element of the public API. Its dartdoc says to
use `client.accounts` instead.

**Source:** [vechain-sdk-js: AccountsModule.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/network/src/thor-client/accounts/AccountsModule.ts)

## Design Decision: A Typed `VeChainRevision`

| Revision | Meaning | Value sent |
|---|---|---|
| `VeChainRevision.best` | Latest block (the node's default) | `best` |
| `VeChainRevision.justified` | Latest justified block | `justified` |
| `VeChainRevision.finalized` | Latest finalized block | `finalized` |
| `VeChainRevision.next` | Block after `best`, simulation only | `next` |
| `VeChainRevision.number(n)` | Block number, `0` to `2^32 - 1` | decimal |
| `VeChainRevision.id(id)` | Block ID, 32 bytes | lowercase hex |

**Why:** the node's `ParseRevision` accepts exactly these forms and
rejects a block number above `math.MaxUint32`. Validating them when the
revision is created turns a later HTTP 400 into an immediate,
explicit error. The same type will be reused by blocks (`0.1.3-dev`)
and simulation (`0.1.6-dev`).

**Sources:**
[vechain/thor: restutil/revisions.go](https://github.com/vechain/thor/blob/master/api/restutil/revisions.go) |
[vechain-sdk-js: Revision.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/Revision.ts)

## Design Decision: `next` Is Rejected Before the Request

Account reads throw an `ArgumentError` for `VeChainRevision.next`,
without sending anything.

**Why:** the node calls `ParseRevision(..., false)` for the three
account reads, and answers `invalid revision: next is not allowed`.
Only simulation passes `true`. Passing `next` to an account read is a
programming mistake, so it is an `Error`, not an exception: apps should
fix the call, not catch it. The analyzer agreed: the first version of
the example caught that `ArgumentError`, `avoid_catching_errors`
flagged it, and the example now explains the rule in a comment instead.

## Design Decision: Balances as `BigInt` in Wei

`VeChainAccount.balance` and `VeChainAccount.energy` are exact `BigInt`
values in wei, read from hexadecimal or decimal.

**Why:** VET and VTHO have 18 decimals, and a `double` cannot hold that
many digits exactly. The official SDK uses dedicated `VET` and `VTHO`
classes over a fixed-point number; they are not needed yet, and can be
added on top of `BigInt` later (for example for tokens in Phase 5)
without breaking anything.

**Source:** [vechain-sdk-js: AccountDetail.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/network/src/thor-client/accounts/AccountDetail.ts)

## Design Decision: `VeChainUnits`

`VeChainUnits.format(wei)` and `VeChainUnits.parse(text)` convert
between wei and decimal text, with 18 decimals by default and a
`decimals` argument for other tokens.

| Input | `format` | Input | `parse` |
|---|---|---|---|
| `10^18` | `"1.0"` | `"1.5"` | `1500000000000000000` |
| `1.5 x 10^18` | `"1.5"` | `"0.000000000000000001"` | `1` |
| `1` | `"0.000000000000000001"` | `"0.0000000000000000001"` | `FormatException` |

**Why:**

- A whole amount ends in `.0`, as in the official
  `Units.formatUnits` (`` `${fpn}.0` ``) and ethers.
- `parse` rejects more fractional digits than the decimals, instead
  of rounding silently, and accepts only plain decimal text (no `1e18`,
  no `,`, no `+`).
- An invalid amount throws `FormatException`, like Dart's own
  `BigInt.parse`, so an app can validate a text field with
  `on FormatException`. A negative `decimals` is an `ArgumentError`.
- Negative amounts are allowed in both, so the helper also works for
  differences between balances.

**Source:** [vechain-sdk-js: Units.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/currency/Units.ts)

## Design Decision: Strict Answers, Typed Arguments

- The address is a `VeChainAddress`, already validated, and is sent in
  lowercase.
- A storage key must be exactly 32 bytes (`ArgumentError` otherwise,
  before the request), and the value must be 32 bytes.
- A missing field, a non-boolean `hasCode`, a malformed amount or a
  value that is not hex is a `VeChainThorException` of type
  `invalidResponse`.

**Why:** the same rule as in Phase 1: validate at the edges, so the
rest of an app works only with values it can trust.

## Test Vectors

| Source | Data |
|---|---|
| `thor.yaml` example answer | `balance` `0x47ff1f90327aa0f8e` = 83006399998987997070 wei = `83.00639999898799707` VET; `energy` `0xcf624158d591398` = 933973647710294936 wei = `0.933973647710294936` VTHO |
| Built-in VTHO (Energy) contract | `0x0000000000000000000000000000456e65726779`, the same address in vechain-sdk-js and `thor.yaml` |
| vechain-sdk-js test address | `0x769E8AA372c8309c834EA6749B88861FF73581FF`, a plain wallet |

The decimal and VET values of the `thor.yaml` example were computed
independently in Python before writing the tests. On testnet, the VTHO
contract returned 3904 bytes of bytecode, and it already had code at
block 0.

## What 0.1.2-dev Tests Actually Check

**`VeChainRevision`**

1. The named revisions have the values the node expects.
2. Only `next` is `next`.
3. Block numbers `0` and `2^32 - 1` are accepted.
4. A negative block number is rejected.
5. A block number above `2^32 - 1` is rejected.
6. A block ID is stored in lowercase, without surrounding spaces.
7. An ID without `0x`, of the wrong length or not hex is rejected.
8. Revisions are equal by value.
9. A named revision differs from a number.
10. `toString` shows the value.

**`VeChainUnits`**

11. A whole amount ends in `.0`, as in the official SDK.
12. A fractional amount shows only the digits it needs.
13. One wei is formatted as the smallest amount.
14. The balances of the `thor.yaml` example are formatted exactly.
15. A negative amount keeps its sign.
16. `format` supports other decimals.
17. `format` rejects negative decimals.
18. `parse` reads whole and fractional amounts into wei.
19. `parse` reads a negative amount.
20. `parse` supports other decimals.
21. More fractional digits than the decimals are rejected.
22. Text that is not a plain decimal number is rejected.
23. `parse` rejects negative decimals.
24. `parse(format(wei))` gives back the same wei.

**`VeChainAccount`**

25. It reads the `thor.yaml` example.
26. It also accepts decimal amounts.
27. A missing or non-boolean `hasCode` is rejected.
28. Malformed amounts are rejected.
29. Accounts are equal by value.
30. `toString` shows both balances in VET and VTHO.

**`client.accounts`**

31. The module is created once.
32. `getAccount` reads at `best`, with the address in lowercase.
33. The revision is sent in the query.
34. `next` is rejected without sending a request.
35. An answer that is not an object is an invalid response.
36. A node error keeps its type and status.
37. `getCode` decodes the bytecode.
38. `getCode` returns empty bytes for an account that is not a contract.
39. A code that is not hex is an invalid response.
40. `getStorage` reads the 32-byte value at a key, with a revision.
41. A key that is not 32 bytes is rejected without sending a request.
42. A value that is not 32 bytes is an invalid response.

**Integration (public testnet node)**

43. The VTHO contract is a contract with bytecode.
44. A wallet has no bytecode.
45. The VTHO contract already exists at the genesis block.
46. The finalized state can be read.
47. A storage slot is 32 bytes.
48. A block that does not exist yet is an HTTP 400.

See the tests in [`test/src/client/`](https://github.com/nemorixgroup/vechain-flutter-sdk/tree/main/test/src/client),
[`test/src/units/`](https://github.com/nemorixgroup/vechain-flutter-sdk/tree/main/test/src/units)
and [`test/integration/client/accounts/`](https://github.com/nemorixgroup/vechain-flutter-sdk/tree/main/test/integration/client/accounts).

## Out of Scope for 0.1.2-dev

- **Raw storage** (`/storage/raw/{key}`): not a general purpose API.
- **VET and VTHO value types:** `BigInt` and `VeChainUnits` cover the
  current needs.
- **Token balances (ERC-20, including B3TR):** Phase 5, with ABI
  support.
- **Calling contract functions:** simulation, in `0.1.6-dev`.

## Related

- Previous: [HTTP Client](https://github.com/nemorixgroup/VeChain-Knowledge-Base/blob/main/docs-sdk/phase-2/http-client/README.md) (`0.1.1-dev`)
- Next: Blocks (`0.1.3-dev`)
- [CHANGELOG entry for 0.1.2-dev](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#012-dev)
- [Module 02: Accounts and Keys](https://github.com/nemorixgroup/VeChain-Knowledge-Base/blob/main/module-02-accounts-and-keys/README.md)

## Sources

- [vechain/thor: thor.yaml (Thorest API)](https://github.com/vechain/thor/blob/master/api/doc/thor.yaml)
- [vechain/thor: accounts.go](https://github.com/vechain/thor/blob/master/api/accounts/accounts.go)
- [vechain/thor: restutil/revisions.go](https://github.com/vechain/thor/blob/master/api/restutil/revisions.go)
- [vechain-sdk-js: AccountsModule.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/network/src/thor-client/accounts/AccountsModule.ts)
- [vechain-sdk-js: AccountDetail.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/network/src/thor-client/accounts/AccountDetail.ts)
- [vechain-sdk-js: Revision.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/Revision.ts)
- [vechain-sdk-js: Units.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/core/src/vcdm/currency/Units.ts)
- [Dart lint: avoid_catching_errors](https://dart.dev/tools/linter-rules/avoid_catching_errors)
