# VaRioVN API integration status

Configured API URLs supplied by the owner:

- Key verification: https://gbao.infinityfreeapp.com/ipa/jerry/verify.php
- Patch catalog: https://gbao.infinityfreeapp.com/ipa/jerry/list.php?v=1

The PHP endpoints could not be reached from the build environment (DNS/network unavailable), and their request/response schema and patch download fields are not present in the source archive. Therefore no unverified POST field names, JSON model, or download URL has been guessed or wired into the app.

The existing source currently uses a separate Cloudflare Worker `/v2/...` protocol for license challenges, device registration/verification, patch authorization, and patch download. The PHP endpoints are not protocol-compatible by assumption.

To complete real key verification and remote patch retrieval, the PHP endpoint contract is required: HTTP method, required request parameters, successful and failed response examples, and the exact field containing each patch download URL (or whether the list endpoint returns the package bytes).
