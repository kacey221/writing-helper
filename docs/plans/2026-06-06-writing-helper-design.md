# Writing Helper Design

**Date:** 2026-06-06

## Goal

Create a reusable Codex skill that helps transform fragmentary inspiration into WeChat official account essays aligned with the user's voice and niche:

- life observation
- women's growth
- spiritual awakening

The skill should be strongest at turning a short prompt, one-sentence idea, or scene-based reflection into a usable article draft.

## User Profile

The target writer produces reflective公众号文章 with these stable traits:

- start from a tiny object, image, or life detail
- move from scene to feeling, then from feeling to understanding
- use short, line-broken sentences suited to mobile reading
- sound gentle, calm, non-preachy, and emotionally containing
- close with a soft but strengthening landing point

Representative examples supplied by the user:

- "原来人和笔一样，也有‘最佳角度’"
- "《人民日报》：允许自己感受所有的情绪"

## Core Problem

The user does not mainly need generic long-form writing help.

The real need is this:

Turn a vague but emotionally charged fragment into a structured公众号文章 that still feels like the user's own writing.

Typical inputs:

- one sentence of inspiration
- a life scene and its insight
- a few scattered keywords
- a half-formed emotional realization

## Recommended Product Shape

Use a hybrid of:

1. skeleton-first generation
2. article-type routing

This avoids flat template writing while keeping the output controllable and close to the user's style.

## Skill Responsibilities

When triggered, the skill should:

1. identify the fragment's emotional center
2. extract the article's true message
3. choose the best entry path
4. build a lightweight structure
5. expand into a公众号-style draft in the user's tone

The writing path should be:

`fragment -> emotion -> insight -> structure -> draft`

## Article Types

The skill should classify inspiration into one of three main patterns:

1. `物象映照型`
   Start from an object, image, movement, or scene, then mirror it back to human experience.

2. `情绪照见型`
   Start from an emotional state, then help the reader understand and hold that feeling.

3. `觉醒提醒型`
   Start from a realization or reminder, then guide the reader into a small inner shift.

These are not rigid templates. They are routing paths.

## Default Output

The default output should contain:

1. core message
2. emotional tone
3. 3 to 5 title options
4. article skeleton
5. full article draft

## Supported Modes

The skill should also support lighter modes:

- draft only
- titles plus outline only
- three opening options

## Style Guardrails

The skill must preserve the user's voice through clear instructions:

- start from small, concrete observations whenever possible
- prefer image first, then feeling, then insight
- use short sentences and readable line breaks
- avoid hard preaching, command tone, and success-coach phrasing
- avoid generic inspiration clichés without sensory grounding
- end with acceptance, gentle redirection, self-understanding, or quiet strength

## Resource Structure

The skill should include:

- `SKILL.md`
  Core trigger logic, workflow, and output contract
- `references/style-signals.md`
  The user's voice markers, sentence habits, and tone boundaries
- `references/article-patterns.md`
  The three article routes and how to apply them
- `references/input-examples.md`
  Example inputs and how they should be transformed

## Naming

Visible skill name requested by the user:

- `Writing helper`

Normalized folder/skill id:

- `writing-helper`

## Installation Target

Default installation target should be the auto-discovered Codex skill directory:

- `C:\Users\Administrator\.codex\skills\writing-helper`

This requires out-of-workspace write approval.
