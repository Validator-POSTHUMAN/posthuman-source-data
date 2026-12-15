# Clarke security

Keep RPC, ops and WebDriver private. Do not publish WebDriver port 4444 or mount the Docker socket. Restrict browser egress to approved public destinations, block host and private networks, and verify isolation before enabling it. Persist rules before service startup and verify recovery without weakening the guard.

Use a separate operator key and maintain encrypted off-host recovery. Never export raw keys, log provider credentials or pass them in URLs or command arguments. Keep only one live signer.
