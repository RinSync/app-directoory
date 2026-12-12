# Build decentralized application discovery

Status: draft / 0.1.0

Index signed manifests from application authorities. Verify signature and expiry; avoid SSRF via public DNS and pinned resolved addresses, reject redirects/private ranges. Search index is advisory, installation always validates against authority. Preserve current repo name pending rename.

## Acceptance criteria

- Component follows the versioned protocol and fails closed on unsupported versions.
- Unit and integration tests cover invalid inputs and authorization failures.
- Cross-instance behavior is verified with independent authorities before claiming compatibility.
- No secrets in Git; document known limitations and deployment requirements.
