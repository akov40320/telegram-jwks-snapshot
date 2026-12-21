# Telegram Login public keys

Scheduled fetch from https://oauth.telegram.org/.well-known/jwks.json with the response date. Each snapshot contains base64 JSON and a base64 Ed25519 signature separated by a dot. The signature is from this publisher, not Telegram. Prefer the original HTTPS endpoint. Independently pin the verification key and enforce expiry before use.
