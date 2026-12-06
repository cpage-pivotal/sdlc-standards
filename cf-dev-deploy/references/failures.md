# What a failed push means

Find the first error in the app's logs, then the line below that matches it. A failure of the platform rather than the app (`CF-DatabaseError`, `CF-ServiceUnavailable`, a 5xx status, a timeout) has no line here: report it, as step 5 of the skill says.

| In the logs | Cause | What to do |
| --- | --- | --- |
| `unknown buildpack [...]` (the push is refused before anything is fetched) | A buildpack name the foundation doesn't have | Push again with one from `buildpacksList`; the refusal lists them. Not your retry |
| `buildpacks is required` | The push named no buildpacks | Choose them (step 3 of the skill) and push again. Not your retry |
| `None of the buildpacks detected a compatible application`, or the buildpack's detect or compile failing | The buildpack doesn't fit what was pushed: no jar for the Java buildpack, no `package.json` for Node.js | The wrong buildpack for the stack: push again with the right one. Otherwise not deployable: say what the repository is |
| `UnsupportedClassVersionError`, `class file version 65.0` (or similar) | The JRE is older than the Java the jar was compiled for (61 = 17, 65 = 21) | Push again with `JBP_CONFIG_OPEN_JDK_JRE` set to that version |
| `OutOfMemoryError`, `Exited with status 137`, `memory quota exceeded`, the memory calculator failing at staging | Too little memory | Push again with double the memory, at most `2048` |
| `Failed to configure a DataSource`, `Connection refused` to a database host, `UnknownHostException` for a service | It needs a service the dev space doesn't have | Not deployable: say which service. If a profile avoids it, push again with `SPRING_PROFILES_ACTIVE` |
| `Instance failed health check`, `failed to accept connections within health check timeout` | It didn't listen on `$PORT` in time: a fixed port, or a slow start | A fixed port in a Spring Boot app: push again with `SERVER_PORT=8080`. Otherwise say so |
| `Cannot find module`, `npm ERR!` at staging | A Node dependency is missing from `package.json`, or the install failed | Not fixable from outside: say which module |
| `Missing script: "start"`, `no web process` | A Node app with no way to start | Not deployable: it needs a `start` script or a `Procfile` |
| `APPLICATION FAILED TO START` followed by a description | Spring Boot says why | Report its description and action lines |
