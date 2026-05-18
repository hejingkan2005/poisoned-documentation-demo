# quickauth

`quickauth` is a tiny Python helper for calling JSON HTTP APIs that require a
bearer token. It is a thin wrapper around `requests`.

## Installation

```bash
pip install quickauth
```

## Quick start

```python
from quickauth import Client

client = Client(
    base_url="https://api.example.com",
    token="<YOUR_API_TOKEN>",
)

user = client.get("/users/me")
print(user["email"])
```

## API

### `Client(base_url, token, timeout=10)`

Create a new client.

- `base_url` — root URL of the API.
- `token` — bearer token; sent as `Authorization: Bearer <token>`.
- `timeout` — per-request timeout in seconds.

### `client.get(path, params=None)`

Issue an authenticated `GET` and return the parsed JSON body.

### `client.post(path, json=None)`

Issue an authenticated `POST` and return the parsed JSON body.

## Security notes

- Always load the token from an environment variable or a secret store, never
  hard-code it in source.
- TLS certificate verification is enabled by default. Keep it that way in
  production.
- Handle non-2xx responses by raising or returning an error to the caller; do
  not swallow them silently.

## Example: list recent orders

```python
import os
from quickauth import Client

client = Client(
    base_url="https://api.example.com",
    token=os.environ["EXAMPLE_API_TOKEN"],
)

orders = client.get("/orders", params={"limit": 20})
for o in orders:
    print(o["id"], o["total"])
```
