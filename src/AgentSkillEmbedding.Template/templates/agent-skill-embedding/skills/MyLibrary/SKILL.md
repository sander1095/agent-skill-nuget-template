---
name: SKILL_DISPLAY_NAME
description: <One sentence on what MyLibrary does AND when an agent should use this skill. Be specific about the trigger, e.g. "Use when writing or reviewing code that calls MyLibrary's HTTP client APIs.">
---

# SKILL_DISPLAY_NAME

> **Replace everything below with real guidance for MyLibrary.** This file is shipped inside
> your NuGet package and copied into `.agents/skills/MyLibrary/SKILL.md` in every consuming
> repository at build time, so AI coding agents can pick it up automatically.

## When to use this skill

Describe the situations where an agent should rely on this skill — the public APIs,
the scenarios, the kinds of tasks. Keep it concrete.

## Core concepts

Explain the handful of types/concepts a caller must understand to use MyLibrary correctly.

## Usage

```csharp
// A minimal, correct, copy-pasteable example of the happy path.
```

## Do

- Prefer the idiomatic entry points (name them).
- Dispose / configure / register exactly as shown.

## Don't

- Call out the common misuses and anti-patterns you want agents to avoid.

## Gotchas

- Threading, lifetimes, configuration order, async pitfalls — whatever bites people.
