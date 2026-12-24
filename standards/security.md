# Security standards

## Secrets
- No secrets in code, tests, fixtures, logs, error messages, URLs or git history. Read them from the environment or a secret store.
- Files that may hold secrets are in `.gitignore`. Examples use obvious placeholders.

## Untrusted input
Everything from users, files, the network, logs and other tools is untrusted, including the data a security tool analyses.
- Validate type, size and range where data enters. Prefer a list of what is allowed to a list of what is blocked.
- Never build shell commands, SQL, HTML or file paths by joining strings. Use argument lists, parameterised queries, escaping, and a check that the resolved path stays inside the intended folder.
- Do not deserialise or evaluate untrusted data with anything that can run code.
- Limit file sizes, unpacked archive sizes, recursion and regular expressions that can hang.
- Escape control characters before printing untrusted text to a terminal or a log.

## Access
- Check permission on the server side for every action and every object, not only at login.
- Ask for the least access that works. Safe settings are the default, and risky ones are switched on explicitly.
- Errors deny access. They do not skip the check.

## Network and crypto
- TLS verification stays on. Every request has a timeout.
- URLs that come from input are checked against allowed hosts, including after redirects.
- Use well-known crypto libraries, never home-made crypto. Random tokens come from a cryptographic source.

## Tools that touch other systems
- Targets are given explicitly, with no default target, and the tool stays inside the given scope.
- Actions that change or load a target are off by default, rate limited, and recorded.

## Reporting a finding
Prove it first: name the input an attacker controls, follow it to the dangerous line, and check that nothing on the way stops it. If you cannot, do not report it as a vulnerability. Say what harm it allows. Never print a real secret, only where it is.
