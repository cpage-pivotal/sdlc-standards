# Security rules in Angular code

| Rule | What it looks like | What to write instead |
| --- | --- | --- |
| SEC-WEB-001 | `DomSanitizer.bypassSecurityTrustHtml`/`Script`/`Style`/`Url`/`ResourceUrl` on content that isn't a constant; `[innerHTML]` bound to content from a user or a server that stores user input; `ElementRef.nativeElement.innerHTML = ...`; `document.write`; building a `javascript:` URL | Text interpolation (`{{ }}`), which Angular escapes; let Angular sanitize `[innerHTML]` and don't bypass it; a vetted Markdown or HTML sanitizer |
| SEC-SECRET-001 | API keys, client secrets or tokens in `environment*.ts`, source, or `assets/` | The browser is public: anything shipped to it is not a secret. Keep secrets on the server; the browser gets short-lived tokens through the sign-in flow |
| SEC-DATA-001 | `console.log` of tokens, user records or form contents with passwords; tokens in `localStorage` | No logging of personal data; tokens in memory or in `HttpOnly` cookies set by the server |
| SEC-AUTH-001 | A route guarded only in the client, with the server not checking (a client guard is convenience, not security) | Check access on the server for every call; client guards only shape the UI |
| SEC-SSRF-001 / SEC-WEB-001 | Navigating to or loading a URL taken from a query parameter (`window.location = params.next`) | Allow only relative paths or known hosts (open redirect) |
| SEC-DEP-001 | A new `package.json` dependency with a range that allows major versions, from an unknown publisher, or with a known critical advisory | A caret range on a released version of a maintained package; check `npm audit` |
