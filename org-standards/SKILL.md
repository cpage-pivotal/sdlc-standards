---
name: org-standards
description: The organization's coding standards, which hold in every repository, as rules with IDs and severities (general, Java and Spring, Angular). Use when reviewing a change against the organization's standards, or when asked which organization rule applies to some code.
---

# Organization standards

These rules hold in every repository, whatever its own habits. A repository's own conventions are not here and are not yours to enforce.

## How to apply them

1. Work out which technologies the change touches, from the files in its diff.
2. Read the rules that apply. Always read [general](references/general.md). Then:
   - Java or Spring (`*.java`, `pom.xml`, `build.gradle*`, `application*.yaml|properties`): [java-spring](references/java-spring.md);
   - Angular (`*.ts`, `*.html`, `*.scss` in an Angular project, `angular.json`): [angular](references/angular.md).
3. Check the lines the change adds or modifies against each rule.
4. Report a finding for each rule the change breaks:
   - `rule`: the rule's ID, exactly as written;
   - `severity`: the rule's severity. Do not raise or lower it;
   - `file` and `line`: where it breaks it;
   - `title`: what is wrong, in a line;
   - `detail`: what to write instead, concretely enough for a coder who has never read the rule.
5. One finding per rule per place. A rule broken the same way in many places is one finding that lists them.

## What not to report

- Code the change doesn't touch, even if it breaks a rule. A new file, or new code in an existing file, must follow the rules; old code is not asked to move.
- Anything no rule here covers: style preferences, naming you would choose differently, the repository's own patterns.
- Formatting. The repository's build formats its code.
