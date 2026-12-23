# code-skills

Engineering skills for Claude Code, packaged as separately installable plugins — documentation writing, .NET coding conventions, xUnit testing, OpenAPI client generation, and git commit practices.

## Skills

| Skill | Plugin | What it does |
|-------|--------|-------------|
| `csharp-scripting` | `csharp-scripting` | Runs one-off C# tasks as .NET 10 file-based apps (`dotnet run file.cs`) instead of scaffolding a project |
| `git-conventional-commits` | `git-conventional-commits` | Writes commit messages that explain *why* changes exist, following the Conventional Commits spec |
| `docs-mailchimp-voice` | `docs-mailchimp-voice` | Reviews and rewrites public-facing documentation (READMEs, guides, changelogs) to sound human and helpful |
| `durable-comments` | `durable-comments` | Keeps code comments few and free of session context (tickets, versions, dates, debugging story) that the code doesn't depend on |
| `documenting-csharp-code` | `dotnet-conventions` | Enforces concise C# XML doc comments — one-sentence summaries, proper `<see cref="">` tags, no boilerplate |
| `dotnet-coding-conventions` | `dotnet-conventions` | Applies idiomatic C# 12+ conventions: null guards, collection expressions, logging with `[LoggerMessage]`, and more |
| `dotnet-ilspy` | `dotnet-ilspy` | Decompiles .NET assemblies with ILSpy to inspect NuGet packages or framework internals |
| `dotnet-microbench` | `dotnet-microbench` | Runs quick BenchmarkDotNet comparisons from a single `.cs` file, no project scaffolding needed |
| `dotnet-nswag` | `dotnet-nswag` | Generates typed API clients from OpenAPI/Swagger specs using `dotnet dnx` or the `nswag` CLI |
| `dotnet-public-api-design` | `dotnet-conventions` | Designs stable public APIs for NuGet packages using extend-only principles, versioning, and wire format evolution |
| `pandoc-docker` | `pandoc-docker` | Converts documents between formats (docx, md, html, pdf, epub, etc.) via pandoc in Docker — no local install needed |
| `testing-xunit-effectively` | `dotnet-conventions` | Writes xUnit tests that verify public outcomes, not implementation details — with `[Theory]` for repeated patterns |

## Install

Each plugin installs on its own. Add the marketplace once, then pick what you need:

```
/plugin marketplace add shauns-semperis/code-skills
/plugin install git-conventional-commits@code-skills
/plugin install dotnet-conventions@code-skills
/reload-plugins
```

Plugins: `dotnet-conventions` (coding-conventions, documenting-csharp-code, testing-xunit-effectively, dotnet-public-api-design), `csharp-scripting`, `dotnet-ilspy`, `dotnet-microbench`, `dotnet-nswag`, `docs-mailchimp-voice`, `durable-comments`, `git-conventional-commits`, `pandoc-docker`.

### Local / development

```bash
git clone https://github.com/shauns-semperis/code-skills
claude --plugin-dir /path/to/code-skills/plugins/<plugin-name>
```

### Team auto-install

```json
{
  "extraKnownMarketplaces": {
    "code-skills": { "source": { "source": "github", "repo": "shauns-semperis/code-skills" } }
  },
  "enabledPlugins": {
    "git-conventional-commits@code-skills": true
  }
}
```

## Usage

Skills activate automatically when Claude recognises the context, or you can invoke them directly:

```
/git-conventional-commits:git-conventional-commits
/dotnet-conventions:dotnet-coding-conventions
/dotnet-conventions:testing-xunit-effectively
```

Run `/help` to see the skills from your installed plugins.
