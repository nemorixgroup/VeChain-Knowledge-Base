# HTTP Client (Thor REST Client Base)

**Phase:** 2 - Thor REST Client  
**Status:** ✅ Done ([`0.1.1-dev`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#011-dev))  
**Files:** [`vechain_thor_client.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/client/vechain_thor_client.dart) | [`vechain_thor_exception.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/lib/src/exceptions/vechain_thor_exception.dart)

## Summary

Phase 1 made the SDK able to create and protect accounts offline. Phase
2 connects it to the network. `VeChainThorClient` is the base for every
read from the chain and, from Phase 3 on, for every transaction sent: it
owns the node URL, JSON encoding and decoding, the timeout, and a single
error model.

```dart
final client = VeChainThorClient(VeChainNetwork.testnet); // 10 s timeout
try {
  await client.verifyNetwork(); // is this node really on testnet?
  final best = await client.get('/blocks/best'); // decoded JSON
} on VeChainThorException catch (e) {
  print('${e.type.name}: ${e.message}');
} finally {
  client.close();
}
```

This release also upgraded the development tooling
(`very_good_analysis` 11.1.0) before any network code was written.

## The Thor REST API

Every VeChainThor node exposes a REST API, documented in the node's own
OpenAPI specification (`api/doc/thor.yaml`, "Thorest API", version
2.5.1 at the time of writing). Phase 2 wraps the read-only part:

| Version | Feature | Official endpoints |
|---|---|---|
| `0.1.1-dev` | Base client (this release) | - |
| `0.1.2-dev` | Accounts | `GET /accounts/{address}`, `/code`, `/storage/{key}` |
| `0.1.3-dev` | Blocks | `GET /blocks/{revision}` |
| `0.1.4-dev` | Transactions and receipts | `GET /transactions/{id}`, `/receipt` |
| `0.1.5-dev` | Fees | `GET /fees/history`, `GET /fees/priority` |
| `0.1.6-dev` | Simulation | `POST /accounts/*` |

Two facts from the specification shape the client:

- A block or transaction that does not exist is answered with `null`
  and HTTP 200, not with an error.
- Errors are plain text with an HTTP status. The node writes them with
  Go's `http.Error`, for example `400` for invalid input and `503` with
  `request timed out`.

**Sources:**
[vechain/thor: thor.yaml](https://github.com/vechain/thor/blob/master/api/doc/thor.yaml) |
[vechain/thor: restutil/http.go](https://github.com/vechain/thor/blob/master/api/restutil/http.go)

## Design Decision: `package:http` Over `dio`

| Criterion | `package:http` | `dio` |
|---|---|---|
| Maintainer | Dart team (`dart-lang/http`) | Community (`cfug/dio`) |
| Version evaluated | 1.6.0 | 5.11.1 |
| Dependencies | 4 (`async`, `http_parser`, `meta`, `web`) | 7 (adds `collection`, `mime`, `path`, `dio_web_adapter`) |
| Web | Yes (`BrowserClient`, on the Fetch API since 1.3.0) | Yes (`dio_web_adapter`) |
| Tests without network | `MockClient` included (`package:http/testing.dart`) | No mock of its own |
| Timeouts | `Future.timeout`; abortable requests since 1.5.0 | Built in (`connectTimeout`, `receiveTimeout`) |
| Native clients | `cupertino_http`, `cronet_http`, `ok_http`, swappable through `Client` | Own adapters |
| Extras | None | Interceptors, `FormData`, cancel tokens, transformers |

**Why:** the official VeChain SDK uses nothing more than the native
`fetch` with an `AbortController` and a 10 second default timeout
(`SimpleHttpClient`), and exposes a small `HttpClient` interface with
`get`, `post` and `http`. A JSON API needs GET, POST and a timeout.
`package:http` gives exactly that, with fewer dependencies (each
transitive dependency of an SDK can conflict with an app's versions), a
mock for tests, and native clients maintained in the same repository.

**Sources:**
[dart-lang/http](https://github.com/dart-lang/http/tree/master/pkgs/http) |
[cfug/dio](https://github.com/cfug/dio) |
[vechain-sdk-js: SimpleHttpClient.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/network/src/http/SimpleHttpClient.ts) |
[vechain-sdk-js: HttpClient.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/network/src/http/HttpClient.ts)

## Design Decision: An Injectable `http.Client`

The constructor accepts an optional `http.Client`. Without one, the SDK
creates `http.Client()` and closes it in `close`. With one, the app owns
it, and `close` leaves it open.

**Why:** a Flutter app can pass `cupertino_http` (iOS and macOS) or
`cronet_http` (Android), which use the system's network stack, so
proxies and VPNs configured on the device are respected. The SDK gets
that benefit without depending on any of them. Closing a client the app
still uses would break the app's other requests, so ownership decides
who closes it.

## Design Decision: A Timeout That Works With Any Client

Every request has a timeout, 10 seconds by default, as in the official
SDK. It is applied with `Future.timeout` over the whole exchange
(sending the request and reading the body), and when it fires, the
request's `abortTrigger` (`AbortableRequest`, `package:http` 1.5.0 and
later) is also completed.

**Why:** reading the `package:http` source showed that `MockClient`
ignores `abortTrigger`, and an injected client may too. `Future.timeout`
guarantees that the call always ends on time; the abort trigger lets
clients that support it also close the connection, like the official
`AbortController`.

## Design Decision: One Exception With a Type

Every failure is a `VeChainThorException` with:

| Field | Meaning |
|---|---|
| `message` | What went wrong, with the method and path, and the node's own error text when it answered |
| `type` | `network`, `timeout`, `http`, `invalidResponse` or `wrongNetwork` |
| `statusCode` | The HTTP status, or null when the node did not answer |

**Why:** an app must react differently to "no connection" and "the
node rejected the request". A `switch` on `type` does that without
parsing messages, and it follows the Phase 1 convention of one
exception per area. The node's error text is shortened to 200
characters, and HTML pages (from proxies or gateways) are left out of
the message, as the official SDK does.

## Design Decision: No `dart:io`

Connection failures are caught as `http.ClientException`. The
`package:http` I/O client already converts socket errors into that
type, so the client never imports `dart:io`.

**Why:** the Phase 1 closing audit showed that everything in the SDK
except the keystore already works on the web. Avoiding `dart:io` keeps
the REST client in the same situation.

## Design Decision: Low-Level `get` and `post`

`get(path, {query})` and `post(path, {body, query})` are public and
return the decoded JSON (`Object?`, `null` when the node answers
`null`). A path must start with `/`; a path prefix in the node URL (for
example a gateway at `https://host/thor`) is kept.

**Why:** they mirror the official SDK's public `HttpClient` interface.
The typed methods for each endpoint arrive in the next versions, and
these stay as an escape hatch for any endpoint without one. A path
without `/` and a timeout that is not positive throw an
`ArgumentError`: they are programming mistakes, not network failures.

## Design Decision: `verifyNetwork`

`verifyNetwork()` reads block 0 and compares its ID with the
configured `VeChainNetwork.genesisId`. A different ID throws a
`VeChainThorException` of type `wrongNetwork`.

**Why:** the network a transaction is signed for comes from the chain
tag, the last byte of the genesis ID. A custom network with a mistyped
URL (for example, the testnet node labeled as mainnet) would otherwise
go unnoticed until a transaction failed. The check is the SDK's own
design choice.

## Design Decision: Integration Tests, Locally Only

The project's first integration tests live in `test/integration/` and
run against the public testnet node (`https://testnet.vechain.org`).
`pre_commit` runs them with `--concurrency=1`; CI keeps running only
the unit tests in `test/src`.

**Why:** unit tests prove the client's logic without network, using
`MockClient`. Integration tests prove that the real node answers the
way the specification says. Keeping them out of CI means an outage of
a public node can never break the build. Two of them confirmed the
specification against the real node: a missing block answers `null`,
and an invalid revision answers HTTP 400.

## Supporting Change: Tooling and SDK Constraints

| Change | Reason |
|---|---|
| `very_good_analysis` 10.3.0 to 11.1.0 | Planned at the Phase 1 audit; it requires Dart 3.14 for development, so Flutter was upgraded to 3.50.2 (Dart 3.14.2), the same stable version CI uses |
| `meta` unchanged | The constraint `^1.15.0` already allows 1.19; the resolved version is pinned by the Flutter SDK through `flutter_test` |
| Minimum SDK: Dart 3.4, Flutter 3.22 | `http` 1.6.0 declares `sdk: ^3.4.0`; Dart 3.4 shipped with Flutter 3.22 |

The package needed no changes under the new lint rules, and the
formatter changed no file. The new formatter style and the lints for
newer language features apply from language version 3.7, and the
package uses 3.4.

## What 0.1.1-dev Tests Actually Check

**Constructor**

1. The network is kept and the default timeout is 10 seconds.
2. A timeout that is not greater than zero is rejected.
3. `toString` shows the network, node URL and timeout.

**`get`**

4. It sends a JSON GET to the node URL and decodes the body.
5. Query parameters are added to the URL.
6. A path prefix of the node URL is kept.
7. A node answer of `null` returns `null`.
8. A path that does not start with `/` is rejected.

**`post`**

9. The body is sent as JSON with its content type, and the answer is decoded.

**Errors**

10. An HTTP error includes the status and the node's text.
11. An HTML error page is left out of the message.
12. A long error text is shortened to 200 characters.
13. A body that is not JSON is an invalid response.
14. A connection failure is a network error without a status code.
15. A node slower than the timeout is a timeout error.

**`verifyNetwork`**

16. It passes when the genesis ID matches, in any letter case, and reads `/blocks/0`.
17. A different genesis ID throws `wrongNetwork`.
18. A node without a genesis block throws `invalidResponse`.

**`close`**

19. An injected HTTP client is left open.
20. Requests after closing the SDK's own client fail as network errors.

**Exception**

21. `VeChainThorException` exposes its message, type and status code.
22. It has no status code when the node did not answer.
23. `toString` includes the type name and message.
24. It is an `Exception`.

**Integration (public testnet node)**

25. `verifyNetwork` passes on the official testnet node.
26. Block 0 is the testnet genesis block.
27. The best block has a number and an id.
28. A block that does not exist yet is `null`.
29. An invalid revision is an HTTP 400 from the node.
30. A network mislabeled as mainnet is detected as `wrongNetwork`.

See [`test/src/client/vechain_thor_client_test.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/src/client/vechain_thor_client_test.dart),
[`test/src/exceptions/vechain_thor_exception_test.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/src/exceptions/vechain_thor_exception_test.dart)
and [`test/integration/client/vechain_thor_client_integration_test.dart`](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/test/integration/client/vechain_thor_client_integration_test.dart).

## Out of Scope for 0.1.1-dev

- **Typed endpoint methods:** accounts, blocks, transactions, fees and
  simulation arrive in `0.1.2-dev` to `0.1.6-dev`.
- **Sending transactions** (`POST /transactions`): Phase 3.
- **Event and transfer logs** (`/logs/event`, `/logs/transfer`): Phase
  5, together with ABI decoding.
- **WebSocket subscriptions, txpool, peers and `/debug` endpoints:**
  not needed for the grant scope; to be added if a later phase needs
  them.
- **Retries:** the client reports failures and lets the app decide
  whether and when to retry.

## Related

- Previous: [Phase 1 Closing Audit](https://github.com/nemorixgroup/VeChain-Knowledge-Base/blob/main/docs-sdk/phase-1/closing-audit/README.md) (`0.1.0-dev`)
- Next: Accounts (`0.1.2-dev`)
- [CHANGELOG entry for 0.1.1-dev](https://github.com/nemorixgroup/vechain-flutter-sdk/blob/main/CHANGELOG.md#011-dev)

## Sources

- [vechain/thor: thor.yaml (Thorest API)](https://github.com/vechain/thor/blob/master/api/doc/thor.yaml)
- [vechain/thor: restutil/http.go](https://github.com/vechain/thor/blob/master/api/restutil/http.go)
- [vechain-sdk-js: SimpleHttpClient.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/network/src/http/SimpleHttpClient.ts)
- [vechain-sdk-js: HttpClient.ts](https://github.com/vechain/vechain-sdk-js/blob/main/packages/network/src/http/HttpClient.ts)
- [dart-lang/http: package:http](https://github.com/dart-lang/http/tree/master/pkgs/http)
- [dart-lang/http: CHANGELOG](https://github.com/dart-lang/http/blob/master/pkgs/http/CHANGELOG.md)
- [cfug/dio](https://github.com/cfug/dio)
- [VeryGoodOpenSource/very_good_analysis: CHANGELOG](https://github.com/VeryGoodOpenSource/very_good_analysis/blob/main/CHANGELOG.md)
- [Dart: What's new (3.14 release)](https://dart.dev/guides/whats-new)
