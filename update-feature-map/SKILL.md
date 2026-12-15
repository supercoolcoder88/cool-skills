---
name: update-feature-map
description: Keep a project's feature map (the `features/` folder of domain folders and feature files made by create-feature-map) in sync with the product. Use whenever a project has a `features/` feature map and you have added, changed, renamed, or removed user-facing behavior, or the user has stated a new rule for how a feature should behave, before reporting the work as done. Also use when the user asks to update, sync, or audit the feature map. Skip it for changes with no user-visible effect, such as refactors, internal tooling, and test-only edits, and for purely visual changes such as colours, spacing, or animations.
disable-model-invocation: true
---

# Update feature map

The feature map in `features/` is the shared vocabulary between the developer
and the agent, and the checklist for agent-driven QA. A map that has drifted
from the product is worse than none, so update it as part of the change, not
afterwards.

The format is defined in the create-feature-map skill, the `create-feature-map`
directory next to this skill: read its `SKILL.md` for the template and the
rules for what counts as a functional feature, domains, sub-features, and
assumptions. If it cannot be found, match the structure of the existing
feature files exactly.

## 1. Find what changed

- **After your own work**: the user-facing behavior this task added, changed,
  or removed, from the diff and the conversation.
- **When asked to update or sync**: the changes since the map was last touched
  (`git log -1 --format=%H -- features/` as the base, compared with the
  working tree), unless the user names a range. If `features/` has never been
  committed, there is no base: ask the user for a range or offer an audit.
- **When asked to audit**: the whole product, discovered as in
  create-feature-map, compared against every file in the map. Also flag files
  that are not functional features, such as menus or shortcut lists, and
  files still in an older format.

Also count rules the user stated in conversation ("guests should never see the
price") as changes, even if no code changed yet.

## 2. Map changes to feature files

Read the current `features/` tree and each affected file in full. Every
feature file keeps exactly the template's sections: title and one line
description, Sub-features, How do users interact with this?, and
Assumptions. For each change:

- **Changed behavior**: update the sub-features, the interaction paragraph,
  and the assumptions so they describe the new behavior. Replace outdated
  assumptions; do not leave contradictory ones side by side.
- **New way to start a feature** (a button, shortcut, or menu item): add it
  to that feature's interaction paragraph. It is not a new feature.
- **New feature**: add a file under the right domain, or a new domain folder if
  none fits. If it is really a variant of an existing feature, add a
  sub-feature instead.
- **Removed feature**: delete its file, and the domain folder if it is now
  empty. Remove references to it from other files: sub-features, interaction
  paragraphs, and assumptions.
- **Renamed feature or domain**: rename the file or folder with `git mv`,
  update its title, and update references in other files.

Keep edits to what the change affected. Do not reword or reorganize unrelated
files; if you notice other drift, list it in the report instead of fixing it,
unless you are auditing.

If a file you are editing does not match the current template, such as
numbered interaction steps, "Other ways in" or "When it fails" subsections,
or extra sections, convert that file to the template while you are in it:
fold the steps and entry points into the interaction paragraph, and move
failure behavior into Assumptions. List other old-format files in the report
instead of converting them.

Keep every edit a short one-liner: a sub-feature bullet, a sentence in the
interaction paragraph, or an assumption bullet. Do not add new sections.

Assumptions must stay specific and observable. Write only what the code and
the user support; list suspected bugs and unclear behavior as open questions
rather than recording them as assumptions.

## 3. Confirm major assumptions

Before writing a new or changed **major assumption** (a business rule,
pricing or limit, permission, state transition, or anything involving money
or deleting data), ask the user to confirm it. Group them in one question.
Minor UI details do not need confirmation, and neither do rules the user
stated themselves.

The user can skip this: if they reply "skip" (or otherwise give permission to
go ahead), record the assumptions as drafted.

## 4. Check AGENTS.md

Make sure `AGENTS.md` at the project root tells agents to read and update the
feature map. If the file or the line is missing, or the line is an older version, add
the line given in the create-feature-map skill (section 4).

## Output

Report in a few lines: the feature files added, changed, renamed, or removed
(with the reason for each), any major assumptions the user confirmed or
skipped, and any open questions or unrelated drift you
noticed. If the change needed no map update, say so in one sentence.
