---
name: security-review
description: Security review of code or a change based on OWASP Top 10 - authentication, authorization, input validation, injection, secrets, dependencies and data exposure. Use when reviewing code that handles user input, auth, payments, personal data, file uploads or external integrations, or when the user asks for a security check.
---

# Security Review

## Scope

Focus on the diff or the area the user points to, plus the code paths it touches. Start by identifying entry points (HTTP handlers, message consumers, CLI args, file parsers) and trust boundaries.

## Checklist

### Access control
- [ ] Every endpoint/action checks authentication
- [ ] Authorization checks that the user owns or may access **this specific** resource (no IDOR)
- [ ] Admin/privileged actions are protected server-side, not only hidden in UI
- [ ] Default deny; no debug or test routes exposed

### Injection and input
- [ ] SQL uses parameterized queries / ORM bindings, never string concatenation
- [ ] No user input in shell commands, `eval`, template engines, file paths or regexes without strict validation
- [ ] Inputs validated by allowlist (type, length, range, format) at the boundary
- [ ] Output encoded for its context (HTML, JS, URL) to prevent XSS
- [ ] File uploads: type and size checked, stored outside web root, renamed
- [ ] Server-side requests to user-supplied URLs are restricted (SSRF)
- [ ] Deserialization of untrusted data is avoided or safe

### Authentication and sessions
- [ ] Passwords hashed with bcrypt/argon2/scrypt
- [ ] Tokens have expiry; JWT signature and algorithm verified
- [ ] Rate limiting on login, signup, password reset and OTP
- [ ] Cookies `HttpOnly`, `Secure`, `SameSite`; CSRF protection on state-changing requests

### Secrets and data
- [ ] No secrets, keys or credentials in code, config committed to git, or logs
- [ ] Sensitive data (passwords, tokens, documents, card data) never logged
- [ ] Errors do not leak stack traces, SQL or internal paths to clients
- [ ] Sensitive data encrypted in transit (TLS) and at rest where required
- [ ] Responses do not include fields the client should not see

### Dependencies and config
- [ ] Run the ecosystem audit (`npm audit`, `pip-audit`, `govulncheck`, `mvn dependency-check`, etc.)
- [ ] Security headers set (CSP, HSTS, X-Content-Type-Options)
- [ ] CORS not set to `*` with credentials
- [ ] Containers do not run as root; least-privilege IAM

## Output

```markdown
## Security findings
### [Critical] <title>
- Location: `path/file.ext:line`
- Issue: what is wrong
- Exploit scenario: how an attacker would abuse it
- Fix: concrete change (code if short)

### [High] / [Medium] / [Low] ...

## Checked and OK
- Short list of what was verified and found fine
```

## Rules

- Each finding needs a realistic exploit scenario; skip theoretical noise.
- Rank by real impact on this system, not by generic severity.
- If something cannot be verified from the code (infra, WAF, secrets manager), list it as "to verify" rather than assuming.
