# SDLC standards

The organization's standards for code that the SDLC pipeline reviews, written as agent skills. The people who own each standard keep it here, apart from the pipeline's code: a change merged to `main` reaches the next pipeline run, with no release of the pipeline.

| Skill | What it holds | Who it is for | Owners |
| --- | --- | --- | --- |
| [`org-standards`](org-standards/SKILL.md) | Coding standards that hold in every repository: general, Java and Spring, Angular | the standards reviewer | architecture group |
| [`security-review`](security-review/SKILL.md) | Security rules, and how each shows up per stack | the security reviewer | security team |
| [`cf-dev-deploy`](cf-dev-deploy/SKILL.md) | How to deploy each kind of app to a Cloud Foundry dev space, and what its failures mean | the deployer | platform team |

Which skills each pipeline role gets is the pipeline's configuration (`sdlc.skills.roles`), not this repository's. The coder gets none of them: the reviewers hold its work to these standards, and their findings are how the coder learns them.

## What belongs here

A rule that holds in **every** repository the pipeline works on. A convention that only one repository follows belongs to that repository: in its build (formatter, linter, architecture tests), where it is enforced on every commit, and in its `AGENTS.md` for the coder.

## Rules

Every rule has an ID, a severity, and enough text for a reviewer to apply it and a coder to fix what it finds without having read it:

```markdown
### JAVA-LANG-001 · Records for data carriers · HIGH

**Rule.** What must hold.
**Why.** What goes wrong otherwise.
**Breaks it.** What a violation looks like.
**Instead.** What to write.
```

- **IDs** are `<AREA>-<TOPIC>-<NNN>`. A rule keeps its ID when its text changes. An ID is never reused: a rule that is withdrawn stays, marked *Withdrawn*, so old findings still resolve.
- **Severity** decides what happens to a change: `CRITICAL` and `HIGH` send it back to the coder; `MEDIUM`, `LOW` and `INFO` reach the approver without blocking. Use `HIGH` only for what must not be merged.
- Findings cite the rule's ID, and each review reports the commit of this repository it applied, so a finding can always be traced to the text it was judged against.

## Changing a standard

Open a pull request. The rule's owners review it. Once merged to `main`, the next pipeline run applies it; runs already under way keep the version they started with.
