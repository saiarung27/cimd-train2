# cimd-train2 — test fixture only

> **Status: test fixture, not a product.** This repository exists only to host two
> OAuth Client ID Metadata Document (CIMD) test documents at stable raw URLs, so a
> client can be identified by the URL of its metadata document during testing.

- `client-https.json` — test client whose redirect URI is on `example.com`.
- `client-loop.json` — test client whose redirect URI is on loopback (`127.0.0.1`).

The `client_id` in each file is the raw GitHub URL of that file, so the files must
stay at these exact paths for the fixture to keep working. Neither file contains a
client secret or any credential (`token_endpoint_auth_method` is `none`), and neither
client is for production use. Do not point a real application at these documents.

No license is granted for this repository; all rights are reserved unless a license
file is added later.
