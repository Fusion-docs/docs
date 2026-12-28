---
node_id: "jwt"
title: "JWT node"
description: "The JWT node creates, verifies, decodes, encrypts and decrypts JSON Web Tokens."
category: "Security & Networking"
subcategory: "APIs & Protocols"
language: "en"
---

# JWT node

Fusion Automation | Technical documentation and tested examples

## 1. Overview

The JWT node creates, verifies, decodes, encrypts and decrypts JSON Web Tokens. It supports JSON Web Signature (JWS) for integrity and authenticity and JSON Web Encryption (JWE) for confidentiality and integrity.

| Operation | Purpose |
|---|---|
| Sign | Generate a signed JWT. |
| Verify | Validate a signed JWT and retrieve its payload. |
| Decode | Extract header, payload and signature without verification. |
| Encrypt | Generate an encrypted JWT. |
| Decrypt | Recover the payload of an encrypted JWT. |

### Inputs and outputs

| Port | Description |
|---|---|
| Input | Receives data from a preceding node. |
| Success | Returns the successful operation result. |
| Error | Returns structured error information. |

Configuration fields depend on the selected operation. Expression mode enables dynamic references where supported.

### Demonstration workflow

```fusion-workflow
src: example.workflow.json
```

Manual Trigger → JWT-Sign-Token → JWT-verify-token → JWT-Decode  
Manual Trigger → JWT-Encrypt → JWT-Decrypt

The above is the recommended connected configuration for the positive examples.

![Workflow canvas](workflow-canvas.png)

Figure 1. Workflow canvas captured during testing (isolated Verify branch).

## 2. Sign

Generate a digitally signed JWT. Signing does not encrypt the payload.

| Parameter | Required | Description |
|---|---|---|
| Operation | Yes | Select sign. |
| Algorithm | Yes | Signing algorithm. |
| Secret | Yes | Signing secret or appropriate key. |
| Payload | No | JSON data to sign. |
| Header | No | Additional protected header properties. |

### Available algorithms

HMAC: HS256, HS384, HS512  
RSA: RS256, RS384, RS512  
RSA-PSS: PS256, PS384, PS512  
Elliptic curve: ES256, ES256K, ES384, ES512  
Edwards-curve: EdDSA

### Example configuration

| Parameter | Value |
|---|---|
| Label | JWT-Sign-Token |
| Operation / Algorithm | sign / HS256 |
| Secret | Your signing secret |
| Payload | Leave empty |
| Header | {"typ":"JWT"} |

Connect Manual Trigger to JWT-Sign-Token, save and execute.

### Observed Success output

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0aWNrIjoxLCJ0aW1lc3RhbXAiOjE3OTgyMDQxNTU4MjR9.do34LiPaXj9BHeCTnUyAKZ5slAIrHOUJnWXiD0EDWEI",
  "header": {
    "typ": "JWT",
    "alg": "HS256"
  },
  "payload": {
    "tick": 1,
    "timestamp": 1798204155824
  }
}
```

Output: token (signed JWT), header (metadata), payload (signed data). Compact JWS structure: header.payload.signature.

## 3. Verify

Validate the signature using the appropriate secret or verification key.

| Parameter | Required | Description |
|---|---|---|
| Operation | Yes | Select verify. |
| Algorithm | Yes | Signing algorithm. |
| Secret | Yes | Verification secret or key. |
| Token | No | Signed token to verify. |
| algorithms | No | List of permitted signing algorithms. |
| expectedIssuer | No | Expected iss claim. |
| expectedAudience | No | Expected aud claim. |
| expectedSubject | No | Expected sub claim. |
| maxTokenAge | No | Maximum permitted token age. |
| clockTolerance | No | Tolerance for time-based checks. |
| requiredClaims | No | List of claims that must exist. |
| typ | No | Expected protected header type. |
| currentDate | No | Reference date for time-based checks. |

### Example configuration

| Parameter | Value |
|---|---|
| Label | JWT-verify-token |
| Operation / Algorithm | verify / HS256 |
| Secret | Same signing secret |
| Token (expression) | outputs.JWT-Sign-Token.success.token |
| algorithms / typ | HS256 / JWT |
| Other parameters | Leave empty |

Connect JWT-Sign-Token to JWT-verify-token. Enable expression mode for Token, select the Success token and execute.

### Observed Success output

```json
{
  "valid": true,
  "payload": {
    "tick": 1,
    "timestamp": 1798101220564
  },
  "protectedHeader": {
    "typ": "JWT",
    "alg": "HS256"
  }
}
```

Output: valid (verification result), payload (verified data), protectedHeader (token metadata).

## 4. Verify errors and Decode

### Verify: negative scenarios

An incorrect verification secret and a modified payload with the original signature both produced the following error. For the modified-token test, connect Manual Trigger directly to Verify and supply the modified token as a literal with the correct secret.

```json
{
  "name": "JWSSignatureVerificationFailed",
  "message": "signature verification failed",
  "code": "ERR_JWS_SIGNATURE_VERIFICATION_FAILED"
}
```

### Decode

Extract the header, payload and signature without validating the signature. No secret is required.

| Parameter | Required | Description |
|---|---|---|
| Operation | Yes | Select decode. |
| Token | No | Signed JWT to decode. |

### Example configuration

| Parameter | Value |
|---|---|
| Label | JWT-Decode |
| Operation | decode |
| Token (expression) | outputs.JWT-Sign-Token.success.token |

Enable expression mode for Token, select the signed token and execute.

### Observed Success output

```json
{
  "header": {
    "typ": "JWT",
    "alg": "HS256"
  },
  "payload": {
    "tick": 1,
    "timestamp": 1798202635771
  },
  "signature": "5ye-H6XuzEuUyLqPJysqSSKhkPfFfuhS37sfj8oyx2w"
}
```

Output: header (decoded metadata), payload (decoded data), signature (encoded signature).

| Feature | Verify | Decode |
|---|---|---|
| Extract header and payload | Yes | Yes |
| Validate signature | Yes | No |
| Requires key | Yes | No |

Never trust a token solely because it was decoded successfully.

## 5. Encrypt

Generate an encrypted JWT using JWE to protect payload confidentiality.

| Parameter | Required | Description |
|---|---|---|
| Operation | Yes | Select encrypt. |
| keyManagementAlg | Yes | Key management algorithm. |
| contentEncryptionAlg | Yes | Payload encryption algorithm. |
| Secret | Yes | Appropriate encryption secret or key. |
| Payload | No | JSON data to encrypt. |
| Header | No | Additional protected header properties. |

### Available key management algorithms

| Family | Algorithms |
|---|---|
| Direct | dir |
| AES Key Wrap | A128KW, A192KW, A256KW |
| AES-GCM Key Wrap | A128GCMKW, A192GCMKW, A256GCMKW |
| RSA-OAEP | RSA-OAEP, RSA-OAEP-256, RSA-OAEP-384, RSA-OAEP-512 |
| Elliptic curve | ECDH-ES, ECDH-ES+A128KW, ECDH-ES+A192KW, ECDH-ES+A256KW |
| Password-based | PBES2-HS256+A128KW, PBES2-HS384+A192KW, PBES2-HS512+A256KW |

### Available content encryption algorithms

A128CBC-HS256, A192CBC-HS384, A256CBC-HS512, A128GCM, A192GCM, A256GCM.

### Example configuration

| Parameter | Value |
|---|---|
| Label | JWT-Encrypt |
| Operation | encrypt |
| keyManagementAlg / contentEncryptionAlg | dir / A256GCM |
| Secret (test only) | 0123456789abcdef0123456789abcdef |
| Payload | Leave empty |
| Header | {"typ":"JWT"} |

Connect Manual Trigger to JWT-Encrypt and execute. Direct A256GCM encryption requires a 32-byte key.

## 6. Encrypt outputs and errors

### Observed Success output

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIn0..PE9vJIw_Bs9njrRj.ALJVXhOxirNkqpwzwnP7IBaFuyke_q4d0Dq89F6r1imkFiDc.wAW3IfjOnuX9VkviPAJdMA",
  "header": {
    "typ": "JWT",
    "alg": "dir",
    "enc": "A256GCM"
  },
  "payload": {
    "tick": 1,
    "timestamp": 1798203121005
  }
}
```

Output: token (encrypted JWE), header (encryption metadata), payload (original plaintext data).

### Compact JWE structure

| Segment | Description |
|---|---|
| 1. Protected header | Algorithm metadata. |
| 2. Encrypted key | Empty for direct encryption (dir). |
| 3. Initialization vector | Value used during encryption. |
| 4. Ciphertext | Encrypted payload. |
| 5. Authentication tag | Integrity verification data. |

### Invalid key length

A 44-byte secret was rejected because direct A256GCM requires 256 bits (32 bytes). In this test, Base64 text was treated as text bytes rather than automatically decoded.

```json
{
  "name": "JWEInvalid",
  "message": "Invalid Content Encryption Key length. Expected 256 bits, got 352 bits",
  "code": "ERR_JWE_INVALID"
}
```

Security note: the Success output also contains plaintext payload data. Protect execution logs accordingly.

## 7. Decrypt

Decrypt a JWE token and recover its original payload.

| Parameter | Required | Description |
|---|---|---|
| Operation | Yes | Select decrypt. |
| keyManagementAlg | Yes | Key management algorithm. |
| contentEncryptionAlg | Yes | Content encryption algorithm. |
| Secret | Yes | Decryption secret or key. |
| Token | No | Encrypted token to decrypt. |
| expectedIssuer | No | Expected iss claim. |
| expectedAudience | No | Expected aud claim. |
| expectedSubject | No | Expected sub claim. |
| maxTokenAge | No | Maximum permitted token age. |
| clockTolerance | No | Tolerance for time-based checks. |
| requiredClaims | No | List of claims that must exist. |
| typ | No | Expected protected header type. |
| currentDate | No | Reference date for time-based checks. |

### Example configuration

| Parameter | Value |
|---|---|
| Label | JWT-Decrypt |
| Operation | decrypt |
| keyManagementAlg / contentEncryptionAlg | dir / A256GCM |
| Secret | Same key as JWT-Encrypt |
| Token (expression) | outputs.JWT-Encrypt.success.token |
| typ | JWT |
| Other parameters | Leave empty |

Connect JWT-Encrypt to JWT-Decrypt, enable expression mode for Token and select the encrypted token.

### Observed Success output

```json
{
  "payload": {
    "tick": 1,
    "timestamp": 1798203300541
  },
  "protectedHeader": {
    "typ": "JWT",
    "alg": "dir",
    "enc": "A256GCM"
  }
}
```

Output: payload (decrypted data), protectedHeader (encryption metadata). Examples are from separate executions.

### Incorrect decryption secret

```json
{
  "name": "JWEDecryptionFailed",
  "message": "decryption operation failed",
  "code": "ERR_JWE_DECRYPTION_FAILED"
}
```

## 8. Reference and test results

### JWS vs. JWE

| Feature | JWS | JWE |
|---|---|---|
| Purpose | Signing | Encryption |
| Payload readable without key | Yes | No |
| Integrity protection | Yes | Yes |
| Confidentiality | No | Yes |
| Compact segments | 3 | 5 |
| Operations | Sign / Verify | Encrypt / Decrypt |

### Observed test results

| Scenario | Result |
|---|---|
| Sign using HS256 | Passed |
| Verify with correct secret | Passed |
| Decode signed JWT | Passed |
| Encrypt using dir + A256GCM | Passed |
| Decrypt with correct secret | Passed |
| Reject incorrect verification secret | Passed |
| Reject modified signed token | Passed |
| Reject invalid encryption key length | Passed |
| Reject incorrect decryption secret | Passed |

### Error output reference

name: error classification; message: human-readable description; code: identifier for workflow error handling.

### Use cases and security

Use Sign and Verify for API authentication and token integrity, Decode for inspection, and Encrypt and Decrypt for confidential data exchange. Use securely generated keys, explicit algorithm allowlists, protected secret storage, appropriate token expiration, and error handling. Never use demonstration keys in production.

Scope: all five operations were demonstrated. Algorithm lists describe available UI options, not individually tested combinations. Output examples are from actual test executions.
