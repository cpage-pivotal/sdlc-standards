---
name: security-review
description: The organization's security rules for code changes, with IDs and severities, and how each shows up in Java/Spring and Angular code. Use when reviewing a change for security problems.
---

# Security review

## How to apply the rules

1. Read the rules below.
2. For each technology the change touches, read how the rules show up there:
   - Java or Spring: [java-spring](references/java-spring.md);
   - Angular or other browser code: [angular](references/angular.md).
3. Follow data the change adds from where it enters (a request, a message, a file, another service) to where it is used (a query, a command, a path, a response, a log).
4. Report each problem the change introduces or makes worse with the rule's `rule` ID and its severity. A real vulnerability no rule covers is still a finding, without a `rule`, rated by its impact.

Report only what you can point to in the change. A weakness that depends on code you haven't seen is a `LOW` note that says what to check, not a `HIGH`.

## Rules

| ID | Rule | Severity |
| --- | --- | --- |
| SEC-INJ-001 | Queries are parameterized, never built from input by concatenation or formatting | CRITICAL |
| SEC-INJ-002 | No operating-system command is built from input | CRITICAL |
| SEC-INJ-003 | A file path from input is resolved under a fixed root and checked to stay there | HIGH |
| SEC-DESER-001 | No deserialization of untrusted data into arbitrary types | CRITICAL |
| SEC-SSRF-001 | The server fetches only URLs on an allowlist, never one taken from input as is | HIGH |
| SEC-AUTH-001 | Every new endpoint requires authentication, and checks that the caller may act on the resource it names | HIGH |
| SEC-AUTH-002 | CSRF protection stays on for endpoints a browser session can call | HIGH |
| SEC-SECRET-001 | No secret (password, key, token, connection string with credentials) in code, configuration, tests or fixtures | CRITICAL |
| SEC-DATA-001 | No sensitive data (credentials, tokens, card numbers, personal data) in logs | HIGH |
| SEC-DATA-002 | Responses and errors expose no internals: stack traces, exception messages, versions, entities with fields the caller shouldn't see | MEDIUM |
| SEC-WEB-001 | Untrusted content is never inserted into a page as HTML, script or URL without the framework's sanitizing | HIGH |
| SEC-WEB-002 | CORS allows only known origins, and never any origin together with credentials | HIGH |
| SEC-CRYPTO-001 | Passwords are hashed with an adaptive algorithm (bcrypt, scrypt, Argon2, PBKDF2); tokens come from a secure random source; no home-made cryptography | HIGH |
| SEC-TLS-001 | TLS certificate and hostname verification are never disabled | HIGH |
| SEC-DEP-001 | A new dependency is maintained, pinned to a version, and has no known critical vulnerability | MEDIUM |
