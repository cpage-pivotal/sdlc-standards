# A static site

Plain HTML, CSS and JavaScript, with nothing to build.

| Setting | Value |
| --- | --- |
| `memory` | `64` |
| `disk` | `256` |
| `buildpacks` | The Staticfile buildpack from `buildpacksList` (`staticfile_buildpack`), whether or not the repository has a `Staticfile` |

Notes:
- The site's `index.html` must be at the root of the source, or in the directory a `Staticfile` names with `root:`.
- A site whose files must be built first (a `package.json` with a `build` script and no built output in the repository) is a Node front end, not a static site: see [node](node.md).
