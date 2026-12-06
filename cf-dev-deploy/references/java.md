# Java: a runnable jar

The host built the jar with the repository's own Maven or Gradle wrapper. The Java buildpack runs it.

| Setting | Value |
| --- | --- |
| `buildpacks` | The Java buildpack from `buildpacksList`: `java_buildpack_offline` or `java_buildpack`, whichever the foundation has (not a `java_native_image` one) |
| `memory` | `1024` for a Spring Boot web app; `768` for a small one with few dependencies; `2048` if it failed with out-of-memory at `1024` |
| `disk` | `1024` |
| Java version | Set `JBP_CONFIG_OPEN_JDK_JRE` to the version the project compiles for, e.g. `{ jre: { version: 21.+ } }`. Find it in `pom.xml` (`java.version`, `maven.compiler.release`, `<release>`) or `build.gradle*` (`toolchain.languageVersion`, `sourceCompatibility`). Without it the buildpack's default may be older, and the app fails with `UnsupportedClassVersionError` |
| Profile | `SPRING_PROFILES_ACTIVE` only if a profile is needed to start without services (see the skill) |

Notes:
- Spring Boot listens on the port Cloud Foundry gives it. If the app sets `server.port` to a fixed value in `application.yaml`/`properties` other than `${PORT:...}`, it won't be reachable: set `SERVER_PORT` to `8080` in `environment`.
- A jar that isn't runnable (a plain library jar, `jar` packaging without the Spring Boot plugin and no `Main-Class`) is not deployable.
- The host pushes only the jar, so a `manifest.yml` in the repository isn't in it: read it from your working directory.
- An app that bundles an Angular front end in its jar (a `frontend-maven-plugin` build) is a Java app: push the jar.
