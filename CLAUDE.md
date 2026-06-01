# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

**Generative AI for Beginners .NET** is a hands-on educational course for .NET developers building Generative AI applications. The repo contains lesson documentation (markdown) and runnable code samples, structured around five numbered lesson folders and a centralized `samples/` directory.

## Repository Structure

```
├── 01-IntroductionToGenerativeAI/     # Setup guides (Azure OpenAI, Ollama, Codespaces)
├── 02-GenerativeAITechniques/         # Text completions, streaming, function calling, middleware
├── 03-AIPatternsAndApplications/      # Embeddings, RAG, vision, combining patterns
├── 04-AgentsWithMAF/                  # Microsoft Agent Framework + MCP
├── 05-ResponsibleAI/                  # Content safety, bias, ethics
├── samples/
│   ├── CoreSamples/                   # CoreGenerativeAITechniques.sln — 30+ individual projects
│   ├── MAF/                           # MAF-Demos.slnx — 28 Microsoft Agent Framework projects
│   ├── AppsWithGenAI/
│   │   ├── SpaceAINet/                # SpaceAINet.sln — AI-powered Space Battle game
│   │   └── HFMCP.GenImage/            # HFMCP.GenImage.sln — Image generation Aspire app
│   └── PracticalSamples/              # Aspire.MCP.Sample.sln — Aspire + MCP integration
├── infra/                             # Azure Bicep for automated resource provisioning
└── translations/                      # Localized docs in 8 languages
```

## Build Commands

There are no unit tests — CI validates only that projects build cleanly. The five validated solutions are:

```bash
# Restore dependencies
dotnet restore samples/CoreSamples/CoreGenerativeAITechniques.sln
dotnet restore samples/MAF/MAF-Demos.slnx
dotnet restore samples/PracticalSamples/Aspire.MCP.Sample.sln
dotnet restore samples/AppsWithGenAI/SpaceAINet/SpaceAINet.sln
dotnet restore samples/AppsWithGenAI/HFMCP.GenImage/HFMCP.GenImage.sln

# Build (Release mode, matches CI)
dotnet build samples/CoreSamples/CoreGenerativeAITechniques.sln --no-restore --configuration Release --verbosity minimal

# Format (required before every commit)
dotnet format
dotnet format --verify-no-changes  # to check without changing
```

## Running Samples

Two patterns exist for samples:

**File-based (.cs only, .NET 10 feature):**
```bash
dotnet run samples/CoreSamples/BasicChat-01MEAI/app.cs
```

**Full project:**
```bash
cd samples/CoreSamples/<ProjectName>
dotnet run

# SpaceAINet game
cd samples/AppsWithGenAI/SpaceAINet/SpaceAINet.Console
dotnet run

# Aspire MCP (launches full Aspire AppHost)
cd samples/PracticalSamples/src
dotnet run --project McpSample.AppHost/McpSample.AppHost.csproj
```

## AI Provider Setup

All projects use a **shared User Secrets ID** — set credentials once for all samples:

```bash
dotnet user-secrets set --id genai-beginners-dotnet "AzureOpenAI:Endpoint" "https://<region>.openai.azure.com/"
dotnet user-secrets set --id genai-beginners-dotnet "AzureOpenAI:Deployment" "gpt-5-mini"
dotnet user-secrets set --id genai-beginners-dotnet "AzureOpenAI:EmbeddingDeployment" "text-embedding-3-small"
```

Azure samples authenticate via `AzureCliCredential` — run `az login` before running them.

For Ollama (local models):
```bash
ollama pull phi4-mini        # chat samples
ollama pull all-minilm       # RAG/embedding samples
```

The automated setup script `./setup.ps1` deploys Azure resources and configures all secrets automatically.

## Architecture Patterns

**AI provider abstraction:** All samples use `IChatClient` from `Microsoft.Extensions.AI` as the provider-agnostic interface. Never call Azure OpenAI or Ollama SDKs directly in application logic — always go through `IChatClient`.

**Configuration loading pattern** used by every project:
```csharp
var config = new ConfigurationBuilder()
    .AddUserSecrets(userSecretsId: "genai-beginners-dotnet")
    .AddEnvironmentVariables()
    .Build();
string deployment = config["AzureOpenAI:Deployment"] ?? "gpt-5-mini";
```

**Microsoft Agent Framework (MAF v1.0 GA):** The `samples/MAF/` folder contains 28 agent samples. Key namespace: `Microsoft.Agents.AI`. The package `Microsoft.Agents.AI.AzureAI` was renamed to `Microsoft.Agents.AI.Foundry` in v1.0 GA — use the Foundry package for any new agent work.

**SpaceAINet runtime provider toggle:** Game serializes state to JSON → sends to AI → parses JSON action response. Key bindings: `A` = Azure OpenAI, `O` = Ollama, `F` = FPS counter, `S` = screenshot.

**Aspire MCP sample:** Multi-project Aspire solution with Blazor chat UI that integrates external MCP servers. The AppHost orchestrates all services.

## C# Conventions

- Target `net10.0`; use top-level statements, file-scoped namespaces, nullable reference types enabled
- All `.csproj` files must include `<UserSecretsId>genai-beginners-dotnet</UserSecretsId>`
- Default models: chat = `gpt-5-mini`, embeddings = `text-embedding-3-small` (never hardcode — read from config with these as fallbacks)
- Use `AzureCliCredential` for Azure auth, not API key auth in code

## Documentation Conventions

- All Microsoft/GitHub URLs must include tracking IDs: `?wt.mc_id=` or `&wt.mc_id=`
- No country-specific locales in URLs (no `/en-us/`)
- Relative links must start with `./` (current dir) or `../` (parent dir)
- Images go in `./images/` within the relevant lesson folder; use English characters, numbers, and dashes in filenames

## Contribution Requirements

- Open a GitHub issue before making changes; all PRs must reference an issue number
- One change per PR (separate bug fixes, features, and docs)
- Run `dotnet format` before committing
- Translations must be complete (all files for a language in one PR); no machine translation
- Commit message format: `<type>: <brief description>` (e.g., `feat: Add RAG sample`, `fix: Null reference in chat service`, `docs: Update Ollama setup`)
