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

If `features/` already exists, do not overwrite it. Tell the user and use the
update-feature-map skill instead, unless they ask you to rebuild it from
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

Use exactly this template:

```markdown
# feature-name
One line description of the feature

## Sub-features
- sub-feature 1: one line description
  ...

## How do users interact with this?
1. Where the user starts and what they do first
2. What happens next
3. The visible outcome

### Other ways in
- way in: how it differs from the main steps

### When it fails
- failure case: what the user sees

## Assumptions
- Assumptions of how the app should work (eg: ui behaviours, expected business states)
```

- **Title**: the file name without `.md`.
- **Sub-features**: one bullet each, `name: one line description`. A
  sub-feature is a variant of what the feature does, not a way to start it.
  Buttons, shortcuts, and menu items go under "How do users interact with
  this?". If there are no sub-features, write `- None`.
- **How do users interact with this?**: numbered steps for the main path,
  from where the user starts (page, button, command, email link) to the
  visible outcome. Write one action or response per step, in one short line.
  Aim for 3 to 6 steps. Use the real labels, routes, and commands, and name
  the other features it hands off to.
  - **Other ways in**: other entry points or variants, one bullet each.
    State only what differs from the main steps.
  - **When it fails**: cancel, invalid input, and error paths, one bullet
    each.
  - Leave out a subsection that would be empty. If a sub-feature has its own
    path, give it a bullet under "Other ways in", or a `### sub-feature-name`
    subsection with its own numbered steps if it takes more than one line.
  - Rules about what does or does not happen ("double-clicking does nothing")
    belong in Assumptions, not here.
- **Assumptions**: the claims that prove the feature works. Each one must be
  specific and observable, so an agent could check it by using the app or
  reading its state. Cover UI behavior, business rules, state transitions,
  permissions, limits, and error handling.
  - Good: `Submitting with an already-registered email shows "An account with
    this email already exists" and creates no user.`
  - Bad: `Sign-up works correctly.`

Write only what the code and docs support. Where the code looks wrong, or the
intended behavior is unclear, do not record a guess or encode the suspected bug
as an assumption: leave it out and list it as an open question for the user.

## Output

When done, report:

- The `features/` tree.
- The number of domains and features.
- Open questions: suspected bugs, ambiguous behavior, and anything you could
  not map, each with the feature it belongs to and a file reference.
