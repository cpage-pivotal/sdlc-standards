# Security rules in Java and Spring code

| Rule | What it looks like | What to write instead |
| --- | --- | --- |
| SEC-INJ-001 | `"... WHERE name = '" + name + "'"`, `String.formatted`/`format` into SQL or JPQL, `createNativeQuery` with concatenated input, `JdbcTemplate` with concatenated SQL, sort columns taken from a request as is | Bind parameters (`?`, `:name`), Spring Data derived queries or `@Query` with parameters; map sort fields through an allowlist |
| SEC-INJ-002 | `Runtime.exec`, `ProcessBuilder` with input in the command or its arguments, `sh -c` with input | Avoid the process; or a fixed command with input validated against an allowlist, never through a shell |
| SEC-INJ-003 | `Path.of(base, request.getParameter(...))`, `new File(dir, name)` with a name from input, serving files by a requested path | `root.resolve(name).normalize()` then check `startsWith(root)`; better, look files up by an ID |
| SEC-DESER-001 | `ObjectInputStream.readObject` on received bytes; Jackson `enableDefaultTyping`/`activateDefaultTyping`, `@JsonTypeInfo(use = Id.CLASS)`; XStream or SnakeYAML `new Yaml().load` on input | Bind to a fixed record type; never let input choose the class |
| SEC-SSRF-001 | `RestClient`/`WebClient`/`URL.openStream` on a URL from a request parameter or body | Allowlist hosts; take an ID and look the URL up |
| SEC-AUTH-001 | A new `@RequestMapping` path under `permitAll()`; a `SecurityFilterChain` change that widens access; a method that loads a resource by an ID from the request without checking its owner | Leave the path under `authenticated()`; `@PreAuthorize` or a check that the resource belongs to the caller |
| SEC-AUTH-002 | `csrf(csrf -> csrf.disable())` or `.csrf().disable()` in an app with browser sessions or form login | Keep it on; disable only for stateless token-authenticated APIs, and say so |
| SEC-SECRET-001 | Literal passwords, API keys, private keys or tokens in `.java`, `application*.yaml/properties`, test resources, `docker-compose` files | `${ENV_VAR}` placeholders, bound services, a secrets store; test values clearly fake and not usable anywhere |
| SEC-DATA-001 | `log.info("... {}", request)` with a body holding card numbers or passwords; logging tokens, `Authorization` headers, full entities with personal data | Log IDs and outcomes, not contents; mask what must appear |
| SEC-DATA-002 | `server.error.include-stacktrace=always`, `include-message=always`; returning `e.getMessage()` or `e.toString()`; exposing build or library versions; returning entities | A `@ControllerAdvice` producing `ProblemDetail` with a safe message; response records |
| SEC-WEB-002 | `@CrossOrigin("*")`, `allowedOrigins("*")` with `allowCredentials(true)`, `allowedOriginPatterns("*")` | List the known origins from configuration |
| SEC-CRYPTO-001 | `MessageDigest.getInstance("MD5"/"SHA-1"/"SHA-256")` for passwords, `new Random()` or `Math.random()` for tokens or IDs | `PasswordEncoderFactories.createDelegatingPasswordEncoder()`, `SecureRandom` |
| SEC-TLS-001 | A `TrustManager` that accepts all certificates, `HostnameVerifier` returning `true`, `InsecureTrustManagerFactory` | The default trust store, or a configured one with the right CA |
| SEC-DEP-001 | A new dependency in `pom.xml`/`build.gradle` without a version (outside a BOM), on `SNAPSHOT` or `LATEST`, or abandoned | A released version, managed by the project's BOM where one exists |
