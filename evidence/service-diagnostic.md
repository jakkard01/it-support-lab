# Local service diagnostic — evidence excerpts

Historical terminal output from 21–22 December 2026. Selected lines quoted; hostnames, process identifiers, paths and unique IDs excluded. Not a newly executed diagnostic on the reader's machine.

Initial WSL and Windows checks:

```text
CLIENTE: curl
version EXIT: 7
curl: (7) Failed to connect to 127.0.0.1 port 11434 after 0 ms: Couldn't connect to server

CLIENTE: curl.exe
version EXIT: 7
curl: (7) Failed to connect to 127.0.0.1:11434 after 0 ms: Could not connect to server
```

Subsequent Windows listener and API check:

```text
Instancia o listener existente. Sin duplicar.
{"version":"0.40.23"}

LocalAddress  : 127.0.0.1
LocalPort     : 11434

===== MODELOS DISPONIBLES =====
qwen3-embedding:0.6b 0.64 GB
qwen3.5:9b 6.59 GB
API: PASS
MODELO: PASS
```

Follow-up:

```text
ENDPOINT: version
VERSION: 0.40.25
ENDPOINT: tags
MODELOS: 3
ENDPOINT: ps
MODELOS: 0
===== DOCKER =====
Sistema=Docker Desktop Arquitectura=x86_64
```

The version difference is reported as observed; no claim is made about who initiated an update. These excerpts establish the local Windows service response and inventory check, not full cross-environment integration.
