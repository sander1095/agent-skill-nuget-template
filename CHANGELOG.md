# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `dotnet new agent-skill-embedding` template that scaffolds a self-installing agent skill
  for NuGet libraries: `<Library>.targets`, `AgentSkill.props`, `skill.gitignore`, a sample
  `skills/<Library>/SKILL.md`, and an `AGENT-SKILL-EMBEDDING.md` walkthrough.
- GitHub Actions CI/CD: build, pack, template smoke-test, and tag-driven publish to NuGet.org.
