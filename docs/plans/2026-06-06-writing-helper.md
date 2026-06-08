# Writing Helper Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a reusable Codex skill named `writing-helper` that turns inspiration fragments into WeChat official account essays matching the user's reflective writing style.

**Architecture:** Create the skill in the default Codex skill directory with one main `SKILL.md` and three reference files. Encode the workflow around fragment classification, emotional extraction, structure building, and article drafting rather than adding scripts or assets.

**Tech Stack:** Markdown skill files, `init_skill.py`, `quick_validate.py`

---

### Task 1: Scaffold The Skill Folder

**Files:**
- Create: `C:\Users\Administrator\.codex\skills\writing-helper\SKILL.md`
- Create: `C:\Users\Administrator\.codex\skills\writing-helper\agents\openai.yaml`
- Create: `C:\Users\Administrator\.codex\skills\writing-helper\references\`

**Step 1: Prepare interface values**

Set these values for initialization:

- `display_name=Writing helper`
- `short_description=Turns inspiration fragments into reflective公众号文章 with a gentle, emotionally resonant voice.`
- `default_prompt=Use $writing-helper to turn this inspiration fragment into a公众号 article draft in my style.`

**Step 2: Run initialization**

Run:

```bash
python C:\Users\Administrator\.codex\skills\.system\skill-creator\scripts\init_skill.py writing-helper --path C:\Users\Administrator\.codex\skills --resources references --interface display_name="Writing helper" --interface short_description="Turns inspiration fragments into reflective公众号文章 with a gentle, emotionally resonant voice." --interface default_prompt="Use $writing-helper to turn this inspiration fragment into a公众号 article draft in my style."
```

Expected:

- skill folder created
- `SKILL.md` template created
- `agents/openai.yaml` generated
- `references` directory created

### Task 2: Write The Core Skill

**Files:**
- Modify: `C:\Users\Administrator\.codex\skills\writing-helper\SKILL.md`

**Step 1: Replace template frontmatter**

Set:

- `name: writing-helper`
- a trigger-focused description covering fragment-to-essay writing,公众号 context, and the user's content niche

**Step 2: Write the workflow**

Document:

- accepted input shapes
- article type routing
- internal reasoning order
- default output format
- lighter output modes
- style guardrails
- when to read each reference file

**Step 3: Keep it lean**

Ensure the main file stays procedural and concise, while longer voice guidance lives in references.

### Task 3: Add Style References

**Files:**
- Create: `C:\Users\Administrator\.codex\skills\writing-helper\references\style-signals.md`
- Create: `C:\Users\Administrator\.codex\skills\writing-helper\references\article-patterns.md`
- Create: `C:\Users\Administrator\.codex\skills\writing-helper\references\input-examples.md`

**Step 1: Write style markers**

Capture:

- opening habits
- sentence rhythm
- preferred emotional arc
- recurring imagery
- tone boundaries

**Step 2: Write article routes**

Define:

- `物象映照型`
- `情绪照见型`
- `觉醒提醒型`

For each, include:

- when it applies
- how to structure the opening
- how the middle develops
- how the ending lands

**Step 3: Write input examples**

Include transformations for:

- a one-sentence inspiration
- a scene-based reflection
- a title/outline-only request

### Task 4: Validate The Skill

**Files:**
- Check: `C:\Users\Administrator\.codex\skills\writing-helper\`

**Step 1: Run validator**

Run:

```bash
python C:\Users\Administrator\.codex\skills\.system\skill-creator\scripts\quick_validate.py C:\Users\Administrator\.codex\skills\writing-helper
```

Expected:

- validation succeeds with no frontmatter or naming errors

**Step 2: Inspect generated files**

Check that:

- `agents/openai.yaml` matches the visible skill identity
- all planned reference files exist
- the skill instructions reflect the user's writing niche and priorities

### Task 5: Report Back

**Files:**
- Reference: `C:\Users\Administrator\Documents\New project\docs\plans\2026-06-06-writing-helper-design.md`
- Reference: `C:\Users\Administrator\Documents\New project\docs\plans\2026-06-06-writing-helper.md`

**Step 1: Summarize what was built**

Report:

- where the skill was installed
- what inputs it handles
- what outputs it can generate

**Step 2: Note next iteration path**

Recommend future refinement through:

- adding more sample articles
- tightening title style
- adding alternative opening patterns
