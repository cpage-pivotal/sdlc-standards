# A static site

Plain HTML, CSS and JavaScript, with nothing to build.

| Setting | Value |
| --- | --- |
| `memory` | `64` |
| `disk` | `256` |
| `buildpacks` | `["staticfile_buildpack"]` if the repository has no `Staticfile` (without one, the buildpack isn't detected) |

Notes:
- The site's `index.html` must be at the root of the source, or in the directory a `Staticfile` names with `root:`.
- A site whose files must be built first (a `package.json` with a `build` script and no built output in the repository) is a Node front end, not a static site: see [node](node.md).
