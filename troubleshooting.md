# Local service availability — N1 diagnostic checklist

Scope: Windows with Ubuntu WSL, Docker Desktop and an existing Ollama installation. Read-only checks; use only in your own or authorized environment.

## 1. Confirm the symptom

Run separately in WSL. Record each exit code and response; do not assume both clients share the same network context.

```bash
curl --noproxy '*' -fsS --max-time 5 http://127.0.0.1:11434/api/version
printf 'Linux curl exit: %s\n' "$?"
curl.exe --noproxy '*' -fsS --max-time 5 http://127.0.0.1:11434/api/version
printf 'Windows curl exit: %s\n' "$?"
```

## 2. Check the Windows listener

In PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 11434 -State Listen -ErrorAction SilentlyContinue |
    Select-Object LocalAddress, LocalPort, OwningProcess
Get-Process -Name 'ollama*' -ErrorAction SilentlyContinue |
    Select-Object ProcessName, Id
```

Do not publish process IDs or host-specific information. If the service is already listening, do not start a duplicate instance.

## 3. Check models and Docker separately

```bash
curl.exe --noproxy '*' -fsS --max-time 5 http://127.0.0.1:11434/api/tags
docker info --format 'System={{.OperatingSystem}} Architecture={{.Architecture}}'
nvidia-smi --query-gpu=memory.used,memory.free,utilization.gpu --format=csv
```

These checks do not prove container reachability or successful inference.

## 4. Close or escalate

- Both API checks fail: confirm service state and escalate service startup or repair under authorized change control.
- Windows succeeds, native WSL fails: isolate the WSL networking boundary. Do not expose a listener or alter firewall rules as an automatic workaround.
- Docker check fails: record the daemon error independently; do not broaden permissions blindly.
- Record timestamps, expected/observed behavior, checks made, impact, unresolved scope and next action.

Before posting diagnostic output, remove machine names, user paths, IPs beyond local loopback, process IDs, secrets, access tokens and unique session identifiers.
