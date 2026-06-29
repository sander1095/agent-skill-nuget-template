# Embedding a self-installing agent skill in MyLibrary

This folder was scaffolded by `dotnet new agent-skill-embedding`. It gives MyLibrary the
ability to ship an AI agent skill that **installs itself** into any repository that consumes
the package — no action required from the consumer. Based on
[Ship an agent skill that installs itself](https://stenbrinke.nl/blog/ship-an-agent-skill-that-installs-itself/).

## What was created

| File | Purpose |
| --- | --- |
| `skills/MyLibrary/SKILL.md` | The agent skill. **Fill this in** with real usage guidance. |
| `skill.gitignore` | Packed as `.gitignore` next to the skill; keeps the generated copy out of consumers' source control. |
| `MyLibrary.targets` | Runs in the **consumer's** build and copies the skill into `.agents/skills/MyLibrary/`. |
| `AgentSkill.props` | Packs the three files above into your `.nupkg`. |

## How it ends up in the package

```
MyLibrary.nupkg
├─ lib/...
├─ buildTransitive/MyLibrary.targets        ← imported automatically by consumers
└─ skills/MyLibrary/
   ├─ SKILL.md
   └─ .gitignore
```

NuGet automatically imports `buildTransitive/<PackageId>.targets` into every consuming project,
which is why **the `.targets` file must be named after your `PackageId`**. If your PackageId is
not `MyLibrary`, rename `MyLibrary.targets` to `<PackageId>.targets` (the `PackagePath` in
`AgentSkill.props` already uses `$(PackageId)`).

## Wire it up (one line)

Add this to your library `.csproj`:

```xml
<Import Project="AgentSkill.props" />
```

Then `dotnet pack` and inspect the `.nupkg` (it is a zip) to confirm the `skills/` and
`buildTransitive/` folders are present.

## What consumers get

On their next build, the skill appears at `.agents/skills/MyLibrary/SKILL.md` in their repo
root. The `.gitignore` keeps it out of their source control so package updates don't create
noisy diffs.

Consumers can opt out with:

```xml
<PropertyGroup>
  <EnableEmbeddedAgentSkills>false</EnableEmbeddedAgentSkills>
</PropertyGroup>
```

You can stop packing the skill yourself with `<EmbedAgentSkillInPackage>false</EmbedAgentSkillInPackage>`.

> You can delete this guide once everything is wired up.
