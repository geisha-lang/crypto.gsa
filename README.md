# crypto.gsa (`geisha-lang/crypto.gsa`)

Pure-Geisha cryptographic primitives and binary/text encodings, portable across `native` (Linux / macOS / Windows), `wasm32`, and `js` with zero C FFI dependencies.

## Features

- **SHA-256** (FIPS 180-4): `sha256Hex`, `sha256Bytes`
- **HMAC-SHA256** (RFC 2104): `hmacSha256Hex`, `hmacSha256Bytes`
- **Constant-time equality**: `constantTimeEq`
- **Hex** (RFC 4648 Section 8): `hexEncode`, `hexEncodeUpper`, `hexDecode`
- **Base64 / Base64URL** (RFC 4648 Sections 4 & 5): `base64Encode`, `base64Decode`, `base64UrlEncode`, `base64UrlEncodeNoPad`, `base64UrlDecode`

## Usage

Add to your `geisha.toml`:

```toml
[deps]
crypto = { git = "github.com/geisha-lang/crypto.gsa", version = "0.1.0" }
```

```geisha
use crypto.{sha256Hex, hmacSha256Hex, base64Encode, base64UrlEncodeNoPad, hexEncode}

def main(): Void = {
    printLn(sha256Hex("abc"));
    printLn(hmacSha256Hex("key", "The quick brown fox jumps over the lazy dog"));
    printLn(base64Encode("Hello, Geisha!"))
}
```

## Development

```sh
geisha check
geisha doc crypto
geisha test
```
