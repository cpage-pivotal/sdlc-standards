---
name: cf-dev-deploy
description: How to deploy a repository's app to a Cloud Foundry dev space with pushApplicationFromSource, by stack (Java/Spring Boot, Node, static sites), how to tell an app that can't run in a dev space, and what staging and start failures mean. Use when deciding whether and how to push a dev build, or when a push fails.
---

# Deploying a dev build to Cloud Foundry

A dev build is for the approver to try the change: one instance, small, with no services. If the app can't run like that, it isn't deployable here: say why rather than push something that will fail.

## 1. Decide whether it is deployable

It is deployable if all of these hold:
- it is an application that **serves HTTP** (not a library, a command-line tool, or a batch job with no web endpoint);
- a buildpack can run what the host built: a runnable jar, a Node server, or a static site;
- it **starts with no service bound**: no database other than an embedded one, no message broker, no cache, no other app it can't start without.

Signs it needs a service it won't have: a datasource URL for PostgreSQL or MySQL with no embedded database (H2, HSQLDB) on the classpath and no profile that uses one; `spring-kafka`, `spring-boot-starter-amqp` or Redis with no way to turn them off; `@EnableDiscoveryClient` or Config Server clients that fail without their server. A profile named `dev`, `local` or `h2` that avoids them makes it deployable: set `SPRING_PROFILES_ACTIVE` to it.

## 2. Push it

Call `pushApplicationFromSource` with:
- `applicationName` and `sourceUrl`: exactly as you were given them;
- `memory` and `disk`, in megabytes, from the stack's reference file;
- `environment`: only what the app needs to start (a profile, the Java version). Never a secret;
- one instance; leave `buildpacks`, `organization` and `space` out unless the stack's reference file says otherwise.

How to size and configure each stack:
- a runnable jar (Spring Boot or another Java server): [java](references/java.md);
- a Node server: [node](references/node.md);
- a static site: [static](references/static.md).

## 3. If it fails

Read the app's recent logs with `applicationLogs` straight away, find the first error, and look it up in [failures](references/failures.md). Report the cause in a sentence and the line of the log that shows it. Push again only if the fix is in what you choose (memory, the Java version, a profile), and only once.

## 4. Report

- `deployed: true`, with the app's `url`, and a `reason` that tells the approver what to try: the pages or endpoints the change adds or touches.
- `deployed: false`, with a `reason` the approver can act on: why it isn't deployable, or why the push failed and what would fix it.
