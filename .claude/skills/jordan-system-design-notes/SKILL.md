---
name: jordan-system-design-notes
description: Use when the user pastes a transcript of a Jordan has no life system design video to summarize into their bappi2/System-Design-Notes GitHub repo.
---

# Jordan system design notes

Turn a pasted transcript of a "Jordan has no life" video into a short review note, commit it to `bappi2/System-Design-Notes`, and push.

**Goal of every note:** the user can review it later and quickly recall everything they learned. Short beats complete.

## Workflow

1. Attach and clone the repo (`bappi2/System-Design-Notes`, push access) if it isn't already in the session.
2. **One file per concept, several episodes per file.** Append each new episode to the latest file in `notes/`. Start a new file only when the user says so (new concept).
   - New file: `notes/Jordan-<NN>-<Topic-In-Title-Case>.md` (NN = next file number, zero-padded), plus a row in the README index table.
3. Inside a file, each episode is an `## Ep. N — <topic>` section with its own core message, TL;DR, sections (`###`), and quiz. Keep the episode table at the top of the file updated with anchor links.
4. Update the README index row's episode range (e.g. `Ep. 1–3`).
5. Commit (`Add notes for Jordan Ep. N: <Topic>`) and push to `main`.
6. Keep the repo copy of this skill (`.claude/skills/jordan-system-design-notes/SKILL.md`) in sync when the skill changes.
7. Reply in 1–2 lines: the file name and anything notable.

## Content rules

- **Stick to what Jordan says.** No added interview tips, no outside concepts, no swapped terminology (if he says "hard drive", don't write "disk"; if he says "backups", don't add "replication").
- **Concise.** Short bullets, no filler. Skip jokes and channel chatter.
- **Drawings: only the key one(s).** Recreate at most 1–2 of Jordan's drawings per note — the ones that capture the main idea. Use a Mermaid flowchart for boxes/arrows or a small table for comparisons. Don't recreate every drawing he makes.

## Structure (pyramid principle: answer first)

```markdown
# NN — <Concept>

**Source:** Jordan has no life — Systems Design Interview series (refactored)

| Ep. | Topic |
|---|---|
| [N](#anchor) | <topic> |

---

## Ep. N — <Topic>

> **Core message:** <the one-sentence takeaway of the video>

### TL;DR
- 3–5 bullets, the whole video in 30 seconds

### 1. <Heading stated as a conclusion, e.g. "Store data on the hard drive, not RAM">
- 2–4 short bullets supporting it

### 2. <Next conclusion>
...

### Ep. N quick-review questions
1. ...

<details>
<summary>Answers</summary>

1. ...

</details>
```

Pyramid checks:
- Core message first; the TL;DR alone should be enough to recall the video.
- Section headings are **conclusions**, not topics ("Put data in a separate database", not "Which computer stores the data?").
- Sections follow Jordan's order of explanation.
- 4–8 quiz questions; answers hidden in the `<details>` block.
