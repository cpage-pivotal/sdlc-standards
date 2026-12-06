# Node: a server from source

The host zipped the source tree without `node_modules`. The Node.js buildpack installs the dependencies and starts the app.

| Setting | Value |
| --- | --- |
| `buildpacks` | The Node.js buildpack from `buildpacksList` (`nodejs_buildpack`) |
| `memory` | `512`; `256` for a small Express server; `1024` if it builds at staging (see below) |
| `disk` | `1024` |
| Node version | The buildpack reads `engines.node` in `package.json`. If it is missing, the buildpack's default is used; note it in your reason only if the app fails |

Deployable when:
- `package.json` has a `start` script, or the repository has a `Procfile` with a `web:` line;
- the server listens on `process.env.PORT`. A fixed port (`app.listen(3000)`) won't be reachable: say so, it can't be fixed from outside.

Not deployable from source:
- a front end that must be built first (Angular, React, Vue) with no server that serves its build: the buildpack doesn't run `ng build`. Say that it needs a server or a build step in the repository.
- an app whose `start` script runs a development server (`ng serve`, `vite`, `webpack serve`): it needs far more memory than a dev build gets and isn't meant to be served. Say so.
