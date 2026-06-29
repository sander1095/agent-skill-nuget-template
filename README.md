# AgentSkillEmbedding.Templates

A [`dotnet new`](https://learn.microsoft.com/dotnet/core/tools/dotnet-new) template that lets
**any NuGet library ship an AI agent skill that installs itself**. When a consumer builds a
project that references your library, the skill is copied into `.agents/skills/<YourLibrary>/`
so AI coding agents (Claude Code, etc.) discover it automatically — no setup required by the
consumer.

Based on Sander ten Brinke's
[Ship an agent skill that installs itself](https://stenbrinke.nl/blog/ship-an-agent-skill-that-installs-itself/),
and structured following Dennis Doomen's
[dotnet-library-starter-kit](https://github.com/dennisdoomen/dotnet-library-starter-kit) conventions.

## Install

```bash
dotnet new install AgentSkillEmbedding.Templates
```

## Use

From the directory that contains your library's `.csproj`:

```bash
dotnet new agent-skill-embedding -n YourLibrary
```

Optionally set the display name shown in the skill's front matter:

```bash
dotnet new agent-skill-embedding -n YourLibrary --skillName "Your Library"
```

This scaffolds:

```
YourLibrary.targets               # runs in the consumer build, copies the skill in
AgentSkill.props                  # packs the skill into your .nupkg (import this)
skill.gitignore                   # packed as .gitignore beside the skill
skills/YourLibrary/SKILL.md       # the skill itself — fill this in
AGENT-SKILL-EMBEDDING.md          # walkthrough (safe to delete once wired up)
```

Then add one line to your library `.csproj`:

```xml
<Import Project="AgentSkill.props" />
```

Fill in `skills/YourLibrary/SKILL.md`, `dotnet pack`, and publish. See the generated
`AGENT-SKILL-EMBEDDING.md` for the full walkthrough.

> **Naming:** NuGet auto-imports `buildTransitive/<PackageId>.targets`, so name the `.targets`
> file after your `PackageId`. If `-n` differs from your PackageId, rename `YourLibrary.targets`
> to `<PackageId>.targets`.

## What the consumer gets

On their next build the skill appears at `.agents/skills/YourLibrary/SKILL.md` in their repo
root, kept out of source control by the bundled `.gitignore`. Consumers can opt out with
`<EnableEmbeddedAgentSkills>false</EnableEmbeddedAgentSkills>`.

## Repository layout

```
src/AgentSkillEmbedding.Template/      # the template package (PackageType=Template)
  templates/agent-skill-embedding/     # template content emitted by `dotnet new`
    .template.config/template.json     # template manifest
.github/workflows/ci.yml               # build, pack, smoke-test, publish-on-tag
Directory.Build.props                  # shared MSBuild properties
```

## Releasing

Versioning is tag-driven via [MinVer](https://github.com/adamralph/minver). Push a `v*` tag to
publish to NuGet.org:

```bash
git tag v1.0.0
git push origin v1.0.0
```

CI packs the template and runs `dotnet nuget push` using the `NUGET_API_KEY` secret (configured
on the `nuget` GitHub environment). Every push and PR builds, packs, and smoke-tests the template
end to end.

## License

[MIT](LICENSE)
