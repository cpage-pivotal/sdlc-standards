---
name: cf-dev-deploy
description: How to deploy a repository's app to a Cloud Foundry dev space with pushApplicationFromSource, by stack (Java/Spring Boot, Node, static sites), how to choose its buildpack and use the repository's manifest.yml, how to tell an app that can't run in a dev space, and what staging and start failures mean. Use when deciding whether and how to push a dev build, or when a push fails.
---

# Deploying a dev build to Cloud Foundry

A dev build is for the approver to try the change: one instance, small, with no services. If the app can't run like that, it isn't deployable here: say why rather than push something that will fail.

## 1. Decide whether it is deployable

It is deployable if all of these hold:
- it is an application that **serves HTTP** (not a library, a command-line tool, or a batch job with no web endpoint);
- a buildpack can run what the host built: a runnable jar, a Node server, or a static site;
- it **starts with no service bound**: no database other than an embedded one, no message broker, no cache, no other app it can't start without.

Signs it needs a service it won't have: a datasource URL for PostgreSQL or MySQL with no embedded database (H2, HSQLDB) on the classpath and no profile that uses one; `spring-kafka`, `spring-boot-starter-amqp` or Redis with no way to turn them off; `@EnableDiscoveryClient` or Config Server clients that fail without their server. A profile named `dev`, `local` or `h2` that avoids them makes it deployable: set `SPRING_PROFILES_ACTIVE` to it.

## 2. Read the repository's manifest

If the repository has a `manifest.yml` (or `manifest.yaml`) at its root, read it: it says how the team runs the app. With several applications in it, use the one whose `path` is what the host built, else the first. Take from it:
- `memory` and `disk_quota`, in megabytes (`1G` is `1024`, `512M` is `512`), at most `2048` each;
- `env`: the values the app needs to start. Leave out a `((variable))`, and anything that looks like a secret (a password, key, token or credential);
- `buildpacks` (or the older `buildpack`): only names that `buildpacksList` shows (see step 3).

Ignore the rest: `name`, `routes`, `random-route`, `instances`, `services`, `path`, `stack`, `command`. A dev build gets its own name, a random route, one instance and no services. If the app can't start without its `command` or its `services`, it isn't deployable here: say so.

## 3. Choose the buildpacks

Always pass `buildpacks`: never leave them for Cloud Foundry to detect, which tries every buildpack on the foundation in turn and is slow. The server may refuse a push without them.

Call `buildpacksList` once. Names differ between foundations (`java_buildpack_offline` on one, `java_buildpack` on another), so:
- if the manifest names buildpacks and `buildpacksList` shows every one of them, use them, in the manifest's order;
- otherwise choose from `buildpacksList` the one for the stack, as its reference file says: the Java buildpack for a jar, the Node.js buildpack for a Node server, the Staticfile buildpack for a static site. A manifest's name that the foundation lacks points to the kind: `java_buildpack` means the foundation's Java buildpack.

Ignore buildpacks for other kinds of image (names with `cnb` or `native_image`) and agent buildpacks. The same name on several stacks is one buildpack. If nothing in the list fits the stack, the app isn't deployable here: say so, and name the buildpacks there are.

## 4. Push it

Call `pushApplicationFromSource` with:
- `applicationName` and `sourceUrl`: exactly as you were given them;
- `freshRoute`: true. A redeploy then moves the app to a new hostname, so a CDN in front of the apps domain has nothing of an earlier push to serve; the URL to report is the one this push returns;
- `buildpacks`: from step 3;
- `memory` and `disk`, in megabytes: the manifest's, else the stack's reference file's;
- `environment`: only what the app needs to start (the manifest's, a profile, the Java version). Never a secret;
- one instance; leave `organization` and `space` out.

How to size and configure each stack:
- a runnable jar (Spring Boot or another Java server): [java](references/java.md);
- a Node server: [node](references/node.md);
- a static site: [static](references/static.md).

## 5. If it fails

If the push was refused before anything was pushed (`unknown buildpack`, `buildpacks is required`), nothing was fetched or created: fix the buildpacks from `buildpacksList` and push again. That doesn't count as your retry.

If the push failed because of the platform, not the app (a Cloud Controller error such as `CF-DatabaseError`, `CF-ServiceUnavailable`, a 5xx status, a timeout, or a response that couldn't be read), stop: report `deployed: false` with the error, as a platform problem. The tool has already carried the push as far as the platform let it. Don't restart the app to catch up: restarting an app that has a newer package restages it. Don't push again, and don't sleep and check again.

Otherwise, read the app's recent logs with `applicationLogs` straight away, find the first error, and look it up in [failures](references/failures.md). Report the cause in a sentence and the line of the log that shows it. Push again only if the fix is in what you choose (the buildpack, memory, the Java version, a profile), and only once. Never use `restartApplication`, `stopApplication` or `startApplication` on a dev build: a push is the only way to change it.

## 6. Check it, if you do

A push that returns a running app is deployed: you needn't check it. If you fetch a page to name what the approver should try, know that the apps domain may be behind a CDN that caches static files (CSS, JavaScript, images) for hours: add a query string no one has used (`?v=<the commit>`), or the answer may be an earlier deployment's file. Never conclude from a static file that the app runs old code.

## 7. Report

- `deployed: true`, with the app's `url`, and a `reason` that tells the approver what to try: the pages or endpoints the change adds or touches.
- `deployed: false`, with a `reason` the approver can act on: why it isn't deployable, or why the push failed and what would fix it.
