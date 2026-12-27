# IT Support Lab | Gerardo Fuentes

Hands-on Windows and Linux/WSL troubleshooting in a personal lab. A real technical diagnostic exercise, not a corporate helpdesk job.

## Case: local service unreachable

**Symptom:** requests to a local inference service on port 11434 initially failed from Ubuntu WSL and via Windows curl. The goal was to identify the failing layer without exposing the service, changing firewall rules or reinstalling software.

### Investigation

1. Check installed tools, WSL environment, Docker client/server and GPU availability.
2. Test the service endpoint from the Linux and Windows contexts separately.
3. Inspect the Windows listener and existing process before considering a restart.
4. Query service version and model inventory using the Windows client from WSL.
5. Check Docker and GPU separately to avoid mistaking service reachability for a broader infrastructure failure.

### Observed result

| Check | Historical result |
|---|---|
| Initial Linux curl request | Connection failed, exit 7 |
| Initial Windows curl request | Connection failed, exit 7 |
| Later Windows listener inspection | Bound to 127.0.0.1:11434 |
| Later Windows curl version query | Responded, Ollama 0.40.23 |
| Model inventory query | PASS |
| Subsequent status check | Ollama 0.40.25; 3 registered models, 0 loaded |
| Docker Desktop | Operative, x86_64 |

The later check established Windows-local service availability; it did not establish direct native WSL or container connectivity. A healthy Docker daemon does not itself establish that an application inside it can reach the service. No unresolved layer is silently marked PASS.

- [Redacted diagnostic output](evidence/service-diagnostic.md)
- [Read-only troubleshooting checklist](troubleshooting.md)

## My role

I ran the supervised lab checks, reviewed the terminal output and used AI assistance to investigate and document the results. This case demonstrates methodical fault isolation, safe change control and evidence-based escalation. It does not claim experience administering enterprise Active Directory, Microsoft 365 or ServiceNow.

[Portfolio](https://www.gerardobuilds.com) · [LinkedIn](https://www.linkedin.com/in/gerardo-fuentes-tech/)
