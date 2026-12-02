---
name: scalar-dart-sdk
description: "Dart SDK for Scalar API. Use when writing Dart code that calls Scalar API with the scalar_dart package: installing it, constructing and authenticating the client, and calling API operations."
---

# Scalar Dart SDK

Generated Dart client for Scalar API, published as `scalar_dart`. Use the generated client instead of hand-writing HTTP requests.

## Install

```sh
dart pub add scalar_dart
flutter pub add scalar_dart
```

## Client setup and authentication

```dart
import 'package:scalar_dart/scalar_dart.dart';

final client = ScalarClient.fromEnvironment();
```

Pass credentials to the `ScalarClient` constructor, or let `ScalarClient.fromEnvironment()` read them from the environment variables below:

- `bearerAuth` — The token sent as `Authorization: Bearer`. `fromEnvironment()` reads `BEARER_AUTH`.
- `oAuth2` — The token sent as `Authorization: Bearer`. `fromEnvironment()` reads `SCALAR_OAUTH_TOKEN`.

## Calling operations

```dart
import 'package:scalar_dart/scalar_dart.dart';

Future<void> main() async {
  final client = ScalarClient.fromEnvironment();

  final response = await client.registry.listAllApiDocuments();
  print(response);

  client.close();
}
```

Method names, parameter shapes, and response types are generated from the API description — do not guess them. Look up the exact call signature in [api.md](../../../api.md) before writing a call.

## Error handling

Every exception the SDK throws extends `ScalarException`. A response outside the 2xx range throws an `ApiException` subclass for its status — `BadRequestException` (400), `AuthenticationException` (401), `PermissionDeniedException` (403), `NotFoundException` (404), `ConflictException` (409), `UnprocessableEntityException` (422), `RateLimitException` (429), `InternalServerException` (5xx) or `UnexpectedStatusException` — carrying the status code, the headers, the body and the request ID. A request that got no response throws `ApiConnectionException`, or `ApiTimeoutException` when an attempt timed out, once its retries are spent. A response body that does not match the documented shape throws `ApiResponseValidationException`, carrying the body and, when a response body does not decode, the response's status code, headers and request ID. A response that omits a required field still decodes: reading that field's getter throws `ApiResponseValidationException`, carrying the model's JSON as its body. A request the configured credentials do not cover throws `MissingCredentialsException` before anything is sent. A later release may add an exception, so a `switch` over `ScalarException` or `ApiException` needs a default case. `ScalarClient.fromEnvironment()` throws a `StateError` when a required value is neither passed nor set in the environment: a configuration error, not a failed request.

```dart
try {
  final response = await client.registry.listAllApiDocuments();
  print(response);
} on NotFoundException {
  print('Not found');
} on ApiException catch (error) {
  print('${error.statusCode} (request ${error.requestId}): ${error.body}');
} on ApiConnectionException catch (error) {
  print('No response: ${error.message}');
}
```

## Requirements

- Dart 3.8 or later, or Flutter 3.32 or later.
- Runs on the Dart VM, in Flutter apps (Android, iOS, macOS, Windows, Linux) and on the web. On the web, integers above 2^53 lose precision, and `fromEnvironment()` reads no environment.
- If a model name clashes with a Flutter, `dart:io` or other package's type, import this package with a prefix (`import 'package:scalar_dart/scalar_dart.dart' as scalar_dart;`) or `hide` the other name.

## Reference files

- [README.md](../../../README.md) — full feature tour: client options, request options, retries and timeouts, logging.
- [api.md](../../../api.md) — complete catalogue of every operation with request and response types.
