# Start Backend - OAuth2 Login Guide

This project uses Spring Security OAuth2 with **Client Credentials** flow.

## Default OAuth2 Client

- Client ID: `client-app`
- Client Secret: `client-secret`
- Grant Type: `client_credentials`
- Token Endpoint: `http://localhost:8080/oauth2/token`

## 1) Get Access Token (Login)

Use client id and secret when requesting token.

### Option A: Basic Auth

```bash
curl -X POST "http://localhost:8080/oauth2/token" \
  -u client-app:client-secret \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&scope=api.read"
```

### Option B: Send in request body

```bash
curl -X POST "http://localhost:8080/oauth2/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&client_id=client-app&client_secret=client-secret&scope=api.read"
```

If `client_id` or `client_secret` is missing/invalid, token request is rejected.

## 2) Call Protected API

Use returned `access_token` as Bearer token.

```bash
curl "http://localhost:8080/hello" \
  -H "Authorization: Bearer <access_token>"
```

## Notes

- `/oauth2/token` is public to allow token issuance.
- Other endpoints require a valid access token.
- CORS is enabled globally in the application.
