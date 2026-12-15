---
name: create-feature-map
description: Create a feature map for a project, a `features/` folder with one folder per domain and one Markdown file per feature, recording what each feature is, how users interact with it, and the assumptions that prove it works. Gives the developer and the agent a shared vocabulary and a basis for agent-driven QA. Use only when the user explicitly asks to create a feature map; do not invoke on your own initiative.
disable-model-invocation: true
---

# Create feature map

A feature map works like a flow chart of the product: every **feature** → how
**users interact** with it → the **assumptions** that prove it works. It gives
the developer and the agent one shared vocabulary, so "the checkout discount
code" means the same thing to both. Its assumptions are the checklist that
agent-driven QA verifies.

The map lives in a `features/` folder at the project root. The directory
structure *is* the map, so there is no separate index:

```
features/
  <domain>/
    <feature>.md
    <feature>.md
  <domain>/
    <feature>.md
```

If `features/` already exists, do not overwrite it. Tell the user and follow the
update-feature-map skill instead (read `update-feature-map/SKILL.md` next to
this skill's directory), unless they ask you to rebuild it from
scratch.

## 1. Discover the features

Learn the product from the user's side, not the code's. Read whichever of these
exist:

- README, docs, and any product or onboarding copy.
- Entry points users touch: routes, pages, screens, navigation menus, CLI
  commands and flags, public API endpoints, webhooks, scheduled jobs with
  user-visible effects, emails and notifications.
- End-to-end, integration, and UI tests, which often name features and state
  expected behavior.
- Models, state machines, permissions, and validation rules, for business
  states and constraints.

For a large codebase, survey widely before reading deeply: list the entry
points first, then read the code behind each one.

## 2. Group into domains and features

- **Domain**: a broad area of the product that users would recognize, such as
  `auth`, `billing`, `projects`, `notifications`. One folder each.
- **Feature**: something a user would name and do as a unit, such as
  `sign-up`, `password-reset`, `invite-teammate`. One file each.
- **Sub-feature**: a distinct variant, option, or step inside a feature, such
  as "sign up with Google" or "resend verification email". Listed in the
  feature file, not given its own file.

Map **functional features**: things a user does to reach an outcome, such as
creating, changing, finding, sharing, or paying for something. Do not give
these their own files:

- **UI surfaces** such as menus, toolbars, shortcut lists, and command
  palettes. Record each entry under the feature it triggers, as a way in.
- **Presentation details** such as colours, cursors, animations, spacing, and
  hint text. Include one only where a user relies on it to use a feature,
  for example a disabled button or an error message.

Name folders and files in kebab-case, using the words the product's UI and
users use, not internal class or module names. Keep the tree to one level of
domains; if a domain grows unwieldy, split it into two domains rather than
nesting. Admin or internal tooling is its own domain (for example `admin`) if
it is in scope.

If the project contains several separate apps (a monorepo), ask the user
whether to map them all and how, before writing anything.

## 3. Write each feature file

Every feature file follows exactly this template, with these four sections in
this order and no others:

```markdown
# feature-name
One line description of the feature

## Sub-features
- sub-feature 1: one line description
  ...

## How do users interact with this?
Paragraph describing the various steps that a user takes to use this feature

## Assumptions
- Assumptions of how the app should work (eg: ui behaviours, expected business states)
```

- **Title**: the file name without `.md`, followed directly by a one line
  description of what the feature lets the user do.
- **Sub-features**: one bullet each, `name: one line description`. A
  sub-feature is a variant, option, or step of what the feature does, not a
  way to start it. Buttons, shortcuts, and menu items belong in the
  interaction paragraph. If there are no sub-features, write `- None`.
- **How do users interact with this?**: one paragraph, in plain prose, that
  walks through the steps a user takes: where they start (page, button,
  command, email link), what they do, and the visible outcome. Use the real
  labels, routes, and commands, and name the other features it hands off to.
  Mention other entry points and how sub-features are reached in a sentence
  each. Keep it to what the user does and sees; rules about what must or must
  not happen ("double-clicking does nothing", "an invalid code shows an
  error") belong in Assumptions.
- **Assumptions**: the claims that prove the feature works, one bullet each.
  Each one must be specific and observable, so an agent could check it by
  using the app or reading its state. Cover UI behavior, business rules and
  states, state transitions, permissions, limits, and what the user sees on
  cancel, invalid input, and errors.
  - Good: `Submitting with an already-registered email shows "An account with
    this email already exists" and creates no user.`
  - Bad: `Sign-up works correctly.`

Write only what the code and docs support. Where the code looks wrong, or the
intended behavior is unclear, do not record a guess or encode the suspected bug
as an assumption: leave it out and list it as an open question for the user.

### Confirm major assumptions with the user

A **major assumption** is one that defines how the product should behave
rather than describing a small UI detail: business rules, pricing and limits,
permissions and who can see what, state transitions, and anything involving
money or deleting data. Before writing the map, ask the user to confirm the
major assumptions, grouped by feature in one message so they can answer in a
single pass. Minor assumptions, such as a button being disabled until a form
is valid, do not need confirmation.

The user can skip this: if they reply "skip" (or otherwise give permission to
go ahead), record the assumptions as drafted without further questions. If
they correct one, record their version.

## 4. Point agents to the map in AGENTS.md

Add this line to `AGENTS.md` at the project root, creating the file if it
does not exist. If an older version of this line is there, replace it.

```markdown
- Before working on a feature, read its file in `features/<domain>/<feature>.md`. After any change to a feature, update the feature map by following the update-feature-map skill (`~/.agents/skills/update-feature-map/SKILL.md`): short one-line entries, and ask the user to confirm any new major assumption (they can reply "skip" to accept it as drafted).
```

## Output

When done, report:

- The `features/` tree.
- The number of domains and features.
- Whether `AGENTS.md` was created or updated.
- Open questions: suspected bugs, ambiguous behavior, and anything you could
  not map, each with the feature it belongs to and a file reference.
