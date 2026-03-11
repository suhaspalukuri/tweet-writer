# WARP.md: Maintenance Guide for tweet-writer

This file is for maintainers. It tells you which file to edit, when, and how to keep everything in sync.

## File Roles

| File | Purpose |
| --- | --- |
| `SKILL.md` | The actual skill. Claude reads this at runtime. It is the source of truth for all behavior. |
| `README.md` | For humans. Installation steps, usage examples, a summary of what the skill does. |
| `WARP.md` | This file. Tells maintainers how to update things without breaking them. |

**When behavior changes, always update SKILL.md first. Then update README.md to match.**

Never update README.md with new behavior that is not already in SKILL.md. The two must stay consistent.

---

## Decision Tree: What Do I Edit?

```
Want to change how Claude writes tweets?
  -> Edit SKILL.md

Want to add a new tweet type or formula?
  -> Edit SKILL.md (add to Tweet Types section)
  -> Update README.md (add to "What It Writes" table)

Want to change a writing rule (no em dashes, hashtag limit, etc)?
  -> Edit SKILL.md (Rules to Always Follow section)
  -> Update README.md (Writing Rules table)

Want to change installation instructions?
  -> Edit README.md only

Want to update the before/after example?
  -> Edit README.md only (examples are illustrative, not behavioral)

Want to change the tone (casual, inspirational)?
  -> Edit SKILL.md (Tone Guide section)
  -> Mention the change in README.md if it affects how users invoke the skill

Want to bump the version?
  -> Update the version in SKILL.md frontmatter (if version field exists)
  -> Add a line to the Version History section in README.md
  -> Commit both files together
```

---

## Sync Rules

1. **SKILL.md is the source of truth.** If README.md says something different, README.md is wrong.
2. **Commit both files together** when a change affects both. Do not leave them out of sync between commits.
3. **WARP.md rarely changes.** Only update it if the maintenance process itself changes.

---

## What Lives Where

### In SKILL.md only
- The exact wording Claude uses (prompts, questions, output formats)
- The "always ask tweet or thread" first-step logic
- Character count format (📊 X/280)
- Rules Claude must follow every time
- Tone definitions (Casual and Witty, Inspirational)
- Thread structure and formatting
- Style labels list

### In README.md only
- Installation commands
- Git clone instructions
- Before/after examples (illustrative only)
- Version history

### In both (must stay consistent)
- Tweet types and their goals
- Writing rules summary
- What the skill does and when to use it

---

## Adding a New Tweet Type

1. Add it to the **Tweet Types** section in `SKILL.md` with a goal, formulas, and an example.
2. Add a row or section to the **What It Writes** part of `README.md`.
3. Commit both.

---

## Adding or Changing a Rule

1. Update the **Rules to Always Follow** list in `SKILL.md`.
2. Update the **Writing Rules** table in `README.md`.
3. Commit both.

---

## Changing the "Ask Tweet or Thread" Step

This behavior lives in two places in `SKILL.md`:
- The **First Step: Always Ask** section at the top
- **Step 1** of the Workflow section

Update both when changing this behavior. README.md mentions this behavior briefly but does not need deep updates unless the user-facing behavior changes significantly.

---

## Version Numbering

Use semantic versioning: `MAJOR.MINOR.PATCH`

| Change type | Example | Version bump |
| --- | --- | --- |
| New tweet type added | Added "Rant style" tweet type | MINOR (1.1.0 to 1.2.0) |
| Rule change | Changed hashtag limit from 2 to 1 | MINOR |
| Bug fix or wording tweak | Fixed a typo in an example | PATCH (1.1.0 to 1.1.1) |
| Complete rewrite or new behavior model | Total restructure | MAJOR (1.x.x to 2.0.0) |

---

## Straight Quotes Policy

Use straight quotes `"like this"` everywhere in both files.
Do not use curly quotes `"like this"`.
This applies to SKILL.md, README.md, and WARP.md.
