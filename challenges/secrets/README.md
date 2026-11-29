# Secrets — JWT Analysis

## 1. Overview

**Challenge:** Secrets

**Category:** Cryptography / JSON Web Tokens (JWT)

**Completion Date:** 14 September 2026

### Objective

Analyze a JSON Web Token (JWT), understand its structure and signing mechanism, identify the challenge flag and signing secret, and generate a modified token with the `admin` claim set to `false`.

The investigation includes JWT structure analysis, Base64URL-encoded header and payload inspection, and HMAC-SHA256 signature generation using OpenSSL.

## 2. Tools Used

| Tool | Purpose |
|---|---|
| `jwt.io` | Decode and inspect JWT header and payload |
| `Hashcat` | Perform a brute-force search against the JWT signature |
| `OpenSSL` | Generate and verify an HMAC-SHA256 signature |
| `base64` | Encode data using Base64 |
| `tr` | Convert standard Base64 output to Base64URL format |

## 3. JWT Structure

A JSON Web Token consists of three Base64URL-encoded components separated by dots:

```text
Header.Payload.Signature
```

### 3.1 Header

The header identifies the token type and signing algorithm.

### 3.2 Payload

The payload contains claims, such as the challenge flag, timestamp, nonce, and administrative status.

### 3.3 Signature

The signature provides integrity verification. For an HS256 token, it is generated using HMAC-SHA256 and a shared secret.

The signing input is:

```text
Base64URL(Header).Base64URL(Payload)
```

## 4. Investigation Methodology

### 4.1 Identify the Token Type

The challenge identified the token as a JSON Web Token.

**Finding:**

```text
JWT
```

### 4.2 Identify the JWT Components

The token structure was examined to identify its three components.

```text
Header.Payload.Signature
```

**Finding:** The token contains a header, payload, and signature.

### 4.3 Decode and Inspect the Payload

The token was inspected using JWT decoding functionality.

The full challenge flag identified in the payload was:

```text
BTL{_4_Eyes}
```

**Finding:** The challenge flag value is `_4_Eyes`.

### 4.4 Identify the Signing Secret

Hashcat was used in JWT mode to search for the signing secret.

Hashcat installation:

```bash
sudo apt install hashcat
```

The JWT attack mode used was `16500`, with a four-character mask:

```bash
hashcat -a 3 -m 16500 jwt.txt ?a?a?a?a
```

To display recovered results:

```bash
hashcat -m 16500 jwt.txt --show
```

**Finding:**

```text
bT!0
```

This value was subsequently used as the HMAC-SHA256 signing secret.

## 5. Generate a Modified JWT

### 5.1 Modify the Payload

The challenge required generating a new JWT and changing the payload claim:

```json
"admin": true
```

to:

```json
"admin": false
```

The modified payload used for the signature calculation was:

```json
{
  "flag": "BTL{_4_Eyes}",
  "iat": 90000000,
  "name": "GreatExp",
  "admin": false
}
```

The corresponding Base64URL-encoded payload was:

```text
eyJmbGFnIjoiQlRMe180X0V5ZXN9IiwiaWF0Ijo5MDAwMDAwMCwibmFtZSI6IkdyZWF0RXhwIiwiYWRtaW4iOmZhbHNlfQ
```

### 5.2 Prepare the Signing Input

The encoded header and payload were combined:

```bash
echo -n 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJmbGFnIjoiQlRMe180X0V5ZXN9IiwiaWF0Ijo5MDAwMDAwMCwibmFtZSI6IkdyZWF0RXhwIiwiYWRtaW4iOmZhbHNlfQ' > msg.txt
```

### 5.3 Generate the HMAC-SHA256 Signature

The signature was generated using the recovered secret:

```bash
openssl dgst -sha256 -hmac 'bT!0' -binary msg.txt | base64 -w0 | tr '+/' '-_' | tr -d '='
```

Result:

```text
nMXNFvttCvtDcpswOQA8u_LpURwv6ZrCJ-ftIXegtX4
```

### 5.4 Assemble the Modified JWT

The final token is assembled from the encoded header, modified payload, and generated signature:

```text
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJmbGFnIjoiQlRMe180X0V5ZXN9IiwiaWF0Ijo5MDAwMDAwMCwibmFtZSI6IkdyZWF0RXhwIiwiYWRtaW4iOmZhbHNlfQ.nMXNFvttCvtDcpswOQA8u_LpURwv6ZrCJ-ftIXegtX4
```

## 6. Important Evidence Validation — Q5

A separate recorded token contained the following value:

```text
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJmbGFnIjoiQlRMe180X0V5ZXN9IiwiaWF0IjoxNjAwMDQwMDM0LCJub25jZSI6IkdyZWF0X1h3IiwiYWRtaW4iOnRydWV9.nMXNFvttCvtDcpswOQA8u_LpURwv6ZrCJ-ftIXegtX4
```

Its payload decodes to:

```json
{
  "flag": "BTL{_4_Eyes}",
  "iat": 1600040034,
  "nonce": "Great_Xw",
  "admin": true
}
```

**Validation finding:** The signature in this recorded token does not match the payload shown above when using the recovered secret `bT!0`.

The recorded signature:

```text
nMXNFvttCvtDcpswOQA8u_LpURwv6ZrCJ-ftIXegtX4
```

matches the separately documented signing input containing:

```json
{
  "flag": "BTL{_4_Eyes}",
  "iat": 90000000,
  "name": "GreatExp",
  "admin": false
}
```

The HMAC-SHA256 calculation was independently checked using the recovered secret. It produced the same signature as the regenerated token.

For the separately recorded payload with `admin: true`, the calculated signature is:

```text
JLSrawAN_7TmBXmJZoG2YeuwQ8RRjwHmOdjF5LyMhek
```

Therefore, the recorded original token and regenerated token must not be treated as equivalent. The regenerated token is the one supported by the documented OpenSSL HMAC calculation.

## 7. Investigation Flow

```mermaid
flowchart TD
    A["Original JWT"] --> B["Decode Header and Payload"]
    B --> C["Identify JWT Structure"]
    C --> D["Extract Challenge Flag"]
    B --> E["Analyze Signature"]
    E --> F["Hashcat JWT Mode 16500"]
    F --> G["Recover Secret: bT!0"]
    G --> H["Modify admin Claim"]
    H --> I["Prepare Header.Payload"]
    I --> J["Generate HMAC-SHA256 with OpenSSL"]
    J --> K["Assemble Modified JWT"]
    K --> L["Validate Signature and Payload"]
```

## 8. Challenge Questions and Answers

| ID | Question / Finding | Answer |
|---|---|---|
| Q1 | What type of token is being analyzed? | `JWT` |
| Q2 | What are the three components of a JWT? | `Header.Payload.Signature` |
| Q3 | What is the challenge flag value? | `_4_Eyes` |
| Q4 | What is the recovered JWT signing secret? | `bT!0` |
| Q5 | Generate a new JWT with `admin` set to `false` | Use the regenerated token documented in Section 5.4 |

## 9. Complete Command Reference

```bash
# Install Hashcat
sudo apt install hashcat

# Run a four-character brute-force mask against a JWT
hashcat -a 3 -m 16500 jwt.txt ?a?a?a?a

# Display recovered results
hashcat -m 16500 jwt.txt --show

# Prepare the modified JWT signing input
echo -n 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJmbGFnIjoiQlRMe180X0V5ZXN9IiwiaWF0Ijo5MDAwMDAwMCwibmFtZSI6IkdyZWF0RXhwIiwiYWRtaW4iOmZhbHNlfQ' > msg.txt

# Generate the HMAC-SHA256 signature
openssl dgst -sha256 -hmac 'bT!0' -binary msg.txt | base64 -w0 | tr '+/' '-_' | tr -d '='
```

## 10. Conclusion

The investigation identified the token as a JWT and established its three-part structure: header, payload, and signature.

The payload contained the challenge flag `BTL{_4_Eyes}`. Hashcat was used in JWT mode to recover the signing secret `bT!0`, which was then used with OpenSSL to generate an HMAC-SHA256 signature for a modified payload containing `"admin": false`.

The Q5 evidence was also checked for consistency. The separately recorded token contains a payload and signature that do not match, while the documented OpenSSL calculation supports the regenerated token.

**Result:** The JWT structure, challenge flag, signing secret, and regenerated token were documented, with the signature discrepancy explicitly identified.