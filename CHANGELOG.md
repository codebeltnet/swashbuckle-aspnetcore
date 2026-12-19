# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For more details, please refer to `PackageReleaseNotes.txt` on a per assembly basis in the `.nuget` folder.

> [!NOTE]
> Changelog entries prior to version 8.4.0 was migrated from previous versions of Codebelt.Extensions.Swashbuckle.AspNetCore.

## [11.0.1] - 2026-12-19

This is a service update that updates package dependencies, moves the documentation image build to the shared DocFX builder, makes every API example runnable, and replaces the CI pipeline with separate verification, release, and deployment workflows. The public API is unchanged.

### Added

- Native and Docker run actions for all 25 API examples, with the generator, manifest, and checks in `.docfx`,
- Documentation views for .NET 11 and .NET 10, checked by `.docfx/TestDocfxImage.ps1`,
- GitHub Actions workflows for shared verification (`verify.yml`), pull requests (`pr.yml`), prereleases (`prerelease.yml`), releases (`release.yml`), deployment (`deploy.yml`), and release assurance (`assurance.yml`), with NuGet Trusted Publishing from `vX.Y.Z` tags.

### Changed

- Updated `Codebelt.Bootstrapper.Web` from 5.2.3 to 6.0.0, `Codebelt.Coverlet.MTP` from 11.0.0 to 11.1.0, `Codebelt.Extensions.Asp.Versioning` from 11.0.0 to 11.0.1, `Codebelt.Extensions.Xunit.App` from 13.0.0 to 13.0.1, `Cuemon.Extensions.AspNetCore.Mvc.Formatters.Text.Json` from 11.0.0 to 11.0.1, `Microsoft.NET.Test.Sdk` from 18.12.0 to 18.13.0, `ModelContextProtocol.AspNetCore` from 2.4.0 to 2.5.0, `xunit.v3` from 4.0.3 to 4.0.4, `xunit.v3.runner.console` from 4.0.3 to 4.0.4, `xunit.runner.visualstudio` from 4.0.1 to 4.0.2, `SonarAnalyzer.CSharp` from 10.36.0.15337 to 10.38.0.16364, `Microsoft.AspNetCore.OpenApi` from 10.0.15 to 10.0.16, and `Microsoft.AspNetCore.OpenApi` from 11.0.0 to 11.0.1,
- Moved the documentation image build to the shared `codebeltnet/docfx:2` builder,
- Updated `service-update.yml`, `trigger-downstream.yml`, and `scorecard.yml` to the shared versions, with an assurance check before downstream dispatch,
- Updated `.github/scripts/bump-nuget.py` to reject versions other than stable MAJOR.MINOR.PATCH,
- SonarCloud analysis inherits the shared scanner defaults from `jobs-sonarcloud` and uses normalized coverage,
- Updated `.github/CONTRIBUTING.md`, `AGENTS.md`, and the `README.md` badges for the new workflows, and added a Greptile badge.

### Removed

- The `.github/workflows/ci-pipeline.yml` workflow, replaced by the separate verification and release workflows,
- `.docfx/Dockerfile.docfx` and `.docfx/nginx.conf`, replaced by the shared builder.

### Fixed

- API examples that failed at runtime because they called `AddRestfulSwagger` without `AddRestfulApiVersioning`, or set properties on an unassigned `Contact` or `License`,
- Ten API examples that never appeared in the documentation because their identifiers did not match a member.

## [11.0.0] - 2026-11-12

This is a major release that replaces .NET 9 with .NET 11 while retaining .NET 10, and updates dependencies and repository tooling.

### Added

- .NET 11 targets for both packages and their tests,
- `SonarAnalyzer.CSharp` 10.36.0.15337 as a private build dependency for non-test projects.

### Changed

- Updated `Codebelt.Bootstrapper.Web` from 5.2.2 to 5.2.3, `Codebelt.Coverlet.MTP` from 10.1.0 to 11.0.0, `Codebelt.Extensions.Asp.Versioning` from 10.2.5 to 11.0.0, and `Codebelt.Extensions.Xunit.App` from 12.0.2 to 13.0.0,
- Updated `Cuemon.Extensions.AspNetCore.Mvc.Formatters.Text.Json` from 10.8.1 to 11.0.0, `ModelContextProtocol.AspNetCore` from 2.2.0 to 2.4.0, `Microsoft.NET.Test.Sdk` from 18.11.0 to 18.12.0, `Microsoft.Testing.Extensions.HangDump` from 2.5.1 to 2.5.3, and `xunit.v3` and `xunit.v3.runner.console` from 4.0.2 to 4.0.3,
- Updated central version declarations for `Swashbuckle.AspNetCore` from 10.3.0 to 10.3.1 for .NET 10 and 11.0.1 for .NET 11, and for `Microsoft.AspNetCore.OpenApi` from 10.0.13 to 10.0.15 for .NET 10 and 11.0.0 for .NET 11,
- Required file-scoped namespaces and normalized tracked text to LF and UTF-8 without BOM,
- Split Docker test environments into .NET 10 and .NET 11 runners and updated functional-test expectations for ASP.NET Core 11 ProblemDetails wording,
- Updated framework guidance and package metadata, the S3267 documentation link, and Scorecard action pins,
- Updated service-update automation to retain planned releases and validate release dates,
- Configured fingerprinted documentation assets to cache successful and revalidated responses, avoid caching errors, and serve full responses instead of ranges.

### Removed

- .NET 9 targets; consumers must target .NET 10 or later,
- The repository's benchmark prompt.

## [10.3.0] - 2026-10-18

This release includes minor API additions for selecting MCP documentation revisions and configuring individual OpenAPI documents, together with dependency and repository maintenance.

### Added

- `McpDocumentOptions.Version` for selecting MCP revisions 2026-07-28, 2025-11-25, 2025-06-18, 2025-03-26, and 2024-11-05, with revision-specific transports, protocol headers, metadata, request schemas, and examples,
- `McpDocumentOptions.ValidateOptions` and `IValidatableParameterObject` support to reject missing or unsupported protocol revisions,
- `SwaggerGenOptionsExtensions.AddMcpServer` overload accepting a document name and configuration action, allowing each OpenAPI document to use its own MCP revision and session mode,
- `Codebelt.Coverlet.MTP` 10.1.0 and `Microsoft.Testing.Extensions.HangDump` 2.5.1 as shared test dependencies,
- Nginx configuration that listens on port 8080, caches fingerprinted DocFX assets, and disables caching for stable page URLs.

### Changed

- Upgraded `Codebelt.Bootstrapper.Web` from 5.2.1 to 5.2.2, `Codebelt.Extensions.Asp.Versioning` from 10.2.4 to 10.2.5, `Codebelt.Extensions.Xunit.App` from 12.0.1 to 12.0.2, and `Cuemon.Extensions.AspNetCore.Mvc.Formatters.Text.Json` from 10.7.1 to 10.8.1,
- Upgraded `Microsoft.AspNetCore.OpenApi` from 10.0.11 to 10.0.13, `Microsoft.NET.Test.Sdk` from 18.10.0 to 18.11.0, and `Swashbuckle.AspNetCore` from 10.2.3 to 10.3.0,
- Upgraded `xunit.v3` and `xunit.v3.runner.console` from 4.0.1 to 4.0.2 and `xunit.runner.visualstudio` from 4.0.0 to 4.0.1,
- Consolidated unit-test, benchmark, and XML documentation guidance into `AGENTS.md`, preserving examples and explicit file scopes,
- Updated DocFX hosting to DHI nginx and the `codebeltnet/docfx:2` image; configured separate member pages, the shared style template, and sitemap metadata,
- Updated contributor test commands for the Microsoft.Testing.Platform runner,
- Updated service-update automation to resolve the next patch from stable Git tags, reuse pending changelog entries, and preserve their content.

### Removed

- Direct test dependency on `Microsoft.Testing.Extensions.CodeCoverage`,
- Deprecated `.github/copilot-instructions.md`; its guidance is maintained in `AGENTS.md`.

## [10.2.6] - 2026-09-14

This is a patch release focused on Model Context Protocol (MCP) transport modernization, test infrastructure updates, and dependency maintenance. The MCP Streamable HTTP transport now supports modern protocol features including session-aware initialization with stateful, stateless, and hybrid modes; test infrastructure has been modernized to use Microsoft.Testing.Extensions.CodeCoverage and Microsoft.Testing.Platform; and all Codebelt, Microsoft, and xunit dependencies have been updated to their latest compatible versions.

### Added

- `global.json` configuration to standardize the test runner to `Microsoft.Testing.Platform` across all environments,
- `ModelContextProtocol.AspNetCore` package introduced to replace `ModelContextProtocol`, providing ASP.NET Core specific enhancements for MCP transport,
- `Microsoft.Testing.Extensions.CodeCoverage` package for modern code coverage reporting in test projects,
- MCP `HttpServerSessionMode` property on `McpDocumentOptions` to control Streamable HTTP session initialization behavior (stateless, stateful, hybrid),
- MCP modern protocol support with required HTTP headers (`MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`) for Streamable HTTP,
- MCP example request bodies now include protocol version (2026-07-28) and client capabilities metadata in `params._meta`,
- `CreateSessionGetOperation()` and `CreateSessionDeleteOperation()` methods in `McpDocumentFilter` to expose session lifecycle endpoints for stateful and hybrid modes,
- Validation to prevent incompatible configuration combinations (legacy SSE requires non-stateless session mode).

### Changed

- `Codebelt.Bootstrapper.Web` dependency upgraded from 5.2.0 to 5.2.1,
- `Codebelt.Extensions.Asp.Versioning` dependency upgraded from 10.2.3 to 10.2.4,
- `Codebelt.Extensions.Xunit.App` dependency upgraded from 11.2.1 to 12.0.1,
- `Cuemon.Extensions.AspNetCore.Mvc.Formatters.Text.Json` dependency upgraded from 10.7.0 to 10.7.1,
- `Microsoft.NET.Test.Sdk` dependency upgraded from 18.9.0 to 18.10.0,
- `MinVer` dependency upgraded from 7.0.0 to 8.0.0,
- `xunit.v3` dependency upgraded from 3.2.2 to 4.0.1,
- `xunit.v3.runner.console` dependency upgraded from 3.2.2 to 4.0.1,
- `xunit.runner.visualstudio` dependency upgraded from 3.1.5 to 4.0.0,
- `McpDocumentFilter` refactored to implement modern MCP Streamable HTTP specification (2026-07-28) with session modes, protocol version and capability negotiation, and required HTTP request headers,
- `McpDocumentFilter` Streamable HTTP documentation updated to describe modern protocol requirements and session mode behavior,
- CONTRIBUTING.md restructured with clear guidance on local development workflow, build process, test matrix, integration environments, and pull request requirements.

### Removed

- `ModelContextProtocol` package (replaced by `ModelContextProtocol.AspNetCore`),
- `coverlet.msbuild` package (replaced by `Microsoft.Testing.Extensions.CodeCoverage`),
- `coverlet.collector` package (replaced by `Microsoft.Testing.Extensions.CodeCoverage`).

### Fixed

- `McpDocumentFilter` now validates that legacy SSE mode is only used with stateful or hybrid session modes, preventing invalid configuration where stateless mode cannot sustain server-initiated notifications.

## [10.2.5] - 2026-08-17

This is a patch release focused on dependency upgrades, test infrastructure simplification, and repository configuration standards. All Codebelt and Microsoft dependencies have been updated to their latest compatible versions, the test matrix has been consolidated to a multi-version Docker runner, and new repository configuration files establish code style and line-ending standards across the team.

### Added

- `.editorconfig` configuration to enforce consistent code style across the team using EditorConfig standards,
- `.gitattributes` configuration to normalize line endings across platforms and ensure consistent git behavior for cross-platform development.

### Changed

- `Codebelt.Bootstrapper.Web` dependency upgraded from 5.1.2 to 5.2.0,
- `Codebelt.Extensions.Asp.Versioning` dependency upgraded from 10.2.2 to 10.2.3,
- `Codebelt.Extensions.Xunit.App` dependency upgraded from 11.1.2 to 11.2.1,
- `Cuemon.Extensions.AspNetCore.Mvc.Formatters.Text.Json` dependency upgraded from 10.5.5 to 10.7.0,
- `Microsoft.AspNetCore.OpenApi` dependency upgraded from 10.0.10 to 10.0.11,
- `Microsoft.NET.Test.Sdk` dependency upgraded from 18.8.1 to 18.9.0,
- `ModelContextProtocol` dependency upgraded from 1.4.1 to 2.2.0,
- Test environments consolidated from separate Docker runners for each .NET version to a single multi-version image (`codebeltnet/ubuntu-testrunner:8-9-10-11`), reducing configuration complexity while improving test coverage.

## [10.2.4] - 2026-07-26

This is a patch release focused on dependency upgrades, security hardening, and code quality improvements. All Codebelt and Microsoft dependencies have been upgraded to their latest compatible versions, build infrastructure enhancements include latest .NET analyzers and code style enforcement, and critical security improvements mitigate XXE vulnerability vectors in XML document processing.

### Changed

- `Codebelt.Bootstrapper.Web` dependency upgraded from 5.1.1 to 5.1.2,
- `Codebelt.Extensions.Asp.Versioning` dependency upgraded from 10.0.9 to 10.2.2,
- `Codebelt.Extensions.Xunit.App` dependency upgraded from 11.1.1 to 11.1.2,
- `Cuemon.Extensions.AspNetCore.Mvc.Formatters.Text.Json` dependency upgraded from 10.5.4 to 10.5.5,
- `Microsoft.AspNetCore.OpenApi` dependency upgraded from 10.0.9 to 10.0.10,
- `Microsoft.NET.Test.Sdk` dependency upgraded from 18.7.0 to 18.8.1,
- `ModelContextProtocol` dependency upgraded from 1.4.0 to 1.4.1,
- Build configuration enhanced with latest .NET code analyzers (`EnableNETAnalyzers`), analysis level set to `latest`, and code style enforcement enabled in build process,
- `XPathDocumentExtensions` refactored with security-hardened `XmlReaderSettings` to prohibit DTD processing and remove XML resolver, mitigating XXE (XML External Entity) attack vectors,
- `McpDocumentFilter` refactored to use static helper methods (`DiscoverTools`, `BuildExampleBody`, `BuildStreamableHttpDescription`) for improved code organization and memory efficiency,
- `McpDocumentFilter` string comparison operations updated to use `StringComparison.Ordinal` for deterministic and culture-invariant behavior,
- NGINX base image in DocFX Dockerfile simplified for improved stability.

### Removed

- `GlobalSuppressions.cs` in the `Codebelt.Extensions.Swashbuckle.AspNetCore` namespace removed as code quality improvements eliminated the need for diagnostic suppressions.

## [10.2.3] - 2026-07-01

This is a patch release focused on API documentation standards, dependency upgrades, and CI/CD reliability improvements. The release establishes formal DocFX documentation requirements for all public APIs with namespace overview pages and per-type usage examples, upgrades infrastructure dependencies, and fixes CI pipeline handling of optional matrix jobs.

### Added

- Complete DocFX API documentation for both `Codebelt.Extensions.Swashbuckle.AspNetCore` and `Codebelt.Extensions.Swashbuckle.AspNetCore.ModelContextProtocol` namespaces with namespace overview pages and per-type overwrite files,
- Usage examples and extension-member tables for all public API types,
- Comprehensive DocFX documentation maintenance guidance in `AGENTS.md` specifying public API documentation requirements, validation rules, and documentation verification procedures.

### Changed

- `Codebelt.Bootstrapper.Web` dependency upgraded from 5.1.0 to 5.1.1,
- `Codebelt.Extensions.Asp.Versioning` dependency upgraded from 10.0.8 to 10.0.9,
- `Codebelt.Extensions.Xunit.App` dependency upgraded from 11.1.0 to 11.1.1,
- `Cuemon.Extensions.AspNetCore.Mvc.Formatters.Text.Json` dependency upgraded from 10.5.3 to 10.5.4,
- `Microsoft.AspNetCore.OpenApi` dependency upgraded from 10.0.8 to 10.0.9,
- `Microsoft.NET.Test.Sdk` dependency upgraded from 18.6.0 to 18.7.0,
- `Swashbuckle.AspNetCore` dependency upgraded from 10.2.1 to 10.2.3,
- `DocFX` configuration updated to support namespace and type overwrite files in separate subdirectories,
- NGINX base image in DocFX Dockerfile upgraded from 1.31.0-alpine to 1.31.2-alpine.

### Fixed

- CI pipeline deploy job condition now correctly handles optional jobs by using `always()` and explicit success checks instead of simple dependency tracking, preventing skipped optional matrix jobs from suppressing deployment.

## [10.2.2] - 2026-06-06

This is a service update that focuses on package dependencies.

## [10.2.1] - 2026-05-26

This is a patch release that focuses on package dependencies, CI infrastructure improvements, test coverage expansion, and code guidance refinements.

### Changed

- `Microsoft.AspNetCore.OpenApi` dependency upgraded from 10.0.6 to 10.0.8,
- `Microsoft.NET.Test.Sdk` dependency upgraded from 18.4.0 to 18.6.0,
- `ModelContextProtocol` dependency upgraded from 1.2.0 to 1.3.0,
- `coverlet.collector` dependency upgraded from 10.0.0 to 10.0.1,
- `coverlet.msbuild` dependency upgraded from 10.0.0 to 10.0.1,
- Nginx base image in DocFX Dockerfile upgraded to version 1.31.0,
- Refactored `McpDocumentFilter` tool discovery logic to separate assembly filtering from attribute filtering for improved clarity and maintainability.

### Added

- MacOS test matrix to CI pipeline supporting both ARM64 and X64 architectures,
- Comprehensive unit tests for the `McpDocumentFilter` class,
- Additional test coverage for the `XPathDocumentExtensions` class,
- Guidance in copilot-instructions.md prohibiting use of `ExcludeFromCodeCoverage` attribute in code.

## [10.2.0] - 2026-04-18

This is a minor release focused on Model Context Protocol (MCP) support and integration into the Swagger/OpenAPI generation pipeline.

### Added

- `Codebelt.Extensions.Swashbuckle.AspNetCore.ModelContextProtocol` as a new extension package for documenting MCP endpoints in generated OpenAPI documents,
- `McpDocumentFilter` class in the Codebelt.Extensions.Swashbuckle.AspNetCore.ModelContextProtocol namespace that injects the MCP Streamable HTTP transport endpoint (and optionally legacy SSE endpoints) into the generated OpenAPI document,
- `McpDocumentOptions` class in the Codebelt.Extensions.Swashbuckle.AspNetCore.ModelContextProtocol namespace that defines configuration options for the `McpDocumentFilter` class,
- `SwaggerGenOptionsExtensions` class in the Codebelt.Extensions.Swashbuckle.AspNetCore.ModelContextProtocol namespace with extension method `AddMcpServer` for streamlined MCP configuration,
- unit tests and functional tests for MCP document filtering and configuration.

### Changed

- `ModelContextProtocol` package dependency added (version 1.2.0),
- example application updated to demonstrate MCP integration with the new extension.

## [10.1.1] - 2026-03-29

This is a patch release focused on dependency upgrades across all supported target frameworks, a build-system simplification for package release notes, and minor CI pipeline and tooling improvements.

### Changed

- `Swashbuckle.AspNetCore` dependency upgraded from 10.1.4 to 10.1.7,
- `Microsoft.AspNetCore.OpenApi` dependency upgraded from 10.0.3 to 10.0.5,
- `Codebelt.Bootstrapper.Web` dependency upgraded from 5.0.4 to 5.0.5,
- `Codebelt.Extensions.Asp.Versioning` dependency upgraded from 10.0.4 to 10.0.5,
- `Codebelt.Extensions.Xunit.App` dependency upgraded from 11.0.7 to 11.0.8,
- `Cuemon.Extensions.AspNetCore.Mvc.Formatters.Text.Json` dependency upgraded from 10.4.0 to 10.5.0,
- `coverlet.collector` and `coverlet.msbuild` dependencies upgraded from 8.0.0 to 8.0.1,
- `Directory.Build.targets` simplified `PackageReleaseNotes` injection to use `File.ReadAllText` instead of line-by-line reading,
- test environments updated to use versioned Docker image tags (`ubuntu-testrunner:9` and `ubuntu-testrunner:10`) with explicit net9/net10 environment names,
- service-update workflow corrected blank-line formatting in the release-notes entry template,
- `bump-nuget.py` script extended with the `carter` repository-to-package mapping.

## [10.1.0] - 2026-03-01

This is a minor release that focuses on XML documentation loading reliability and package dependencies.

### Added

- `XPathDocumentExtensions` class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace with several new extension methods for the `IList<XPathDocument>` class: `AddByType<T>`, `AddFromBaseDirectory`, `AddFromBaseDirectory<T>`, `AddFromReferencePacks` and `AddFromReferencePacks<T>`

## [10.0.3] - 2026-02-21

This is a service update that focuses on package dependencies.

### Fixed

- `AddRestfulSwagger` extension method on the `ServiceCollectionExtensions` class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace was fixed to only be invoked once on bootstrapping


## [10.0.2] - 2026-02-15

This is a service update that focuses on package dependencies.

## [10.0.1] - 2026-01-23

This is a service update that focuses on package dependencies.

## [10.0.0] - 2025-11-13

This is a major release that focuses on adapting the latest `.NET 10` release (LTS) in exchange for current `.NET 8` (LTS).

> To ensure access to current features, improvements, and security updates, and to keep the codebase clean and easy to maintain, we target only the latest long-term (LTS), short-term (STS) and (where applicable) cross-platform .NET versions.

## [9.0.8] - 2025-10-20

This is a service update that focuses on package dependencies.

## [9.0.7] - 2025-09-15

This is a service update that focuses on package dependencies.

## [9.0.6] - 2025-08-20

This is a service update that focuses on package dependencies.

## [9.0.5] - 2025-07-11

This is a service update that focuses on package dependencies.

## [9.0.4] - 2025-06-16

This is a service update that focuses on package dependencies.

## [9.0.3] - 2025-05-25

This is a service update that focuses on package dependencies.

## [9.0.2] - 2025-04-16

This is a service update that focuses on package dependencies.

## [9.0.1] - 2025-01-30

This is a service update that primarily focuses on package dependencies and minor improvements.

## [9.0.0] - 2024-11-13

This major release is first and foremost focused on ironing out any wrinkles that have been introduced with .NET 9 preview releases so the final release is production ready together with the official launch from Microsoft.

## [8.4.0] - 2024-09-22

### Dependencies

- Codebelt.Extensions.Swashbuckle.AspNetCore updated to latest and greatest with respect to TFMs

## [8.3.2] - 2024-08-04

### Dependencies

- Codebelt.Extensions.Swashbuckle.AspNetCore updated to latest and greatest with respect to TFMs


## [8.3.1] - 2024-06-01

### Dependencies

- Codebelt.Extensions.Swashbuckle.AspNetCore updated to latest and greatest with respect to TFMs


## [8.2.0] - 2024-03-03

### Added

- SwaggerGenOptionsExtensions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace was extended with one new extension method for the SwaggerGenOptions class: AddBasicAuthenticationSecurity

### Changed

- RestfulSwaggerOptions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace to include a function delegate property named JsonSerializerOptionsFactory that will resolve a JsonSerializerOptions instance in a more flexible way than provided by the Swagger team
- ServiceCollectionExtensions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace to support JsonSerializerOptionsFactory in the AddRestfulSwagger extension method


## [7.0.0] 2022-11-09

### Added

- ConfigureSwaggerGenOptions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that represents something that configures the SwaggerGenOptions type
- ConfigureSwaggerUIOptions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that represents something that configures the SwaggerUIOptions type
- DocumentFilter class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that represents the base class of an IDocumentFilter implementation
- OpenApiInfoOptions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that represents a proxy for configuring an Open API Info Object that provides metadata about an Open API endpoint
- OperationFilter class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that represents the base class of an IOperationFilter implementation
- RestfulSwaggerOptions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that provides programmatic configuration for the ServiceCollectionExtensions.AddRestfulSwagger method
- ServiceCollectionExtensions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that consist of extension methods for the IServiceCollection interface: AddRestfulSwagger
- SwaggerGenOptionsExtensions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that consist of extension methods for the SwaggerGenOptions class: AddUserAgent, AddXApiKeySecurity, AddJwtBearerSecurity
- UserAgentDocumentFilter class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that provides a User-Agent field to the generated OpenApiDocument
- UserAgentDocumentOptions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that provides programmatic configuration for the UserAgentDocumentFilter class
- XPathDocumentExtensions class in the Codebelt.Extensions.Swashbuckle.AspNetCore namespace that consist of extension methods for the XPathDocument class: AddByType, AddByAssembly, AddByFilename

[11.0.1]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v11.0.0...v11.0.1
[11.0.0]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.3.0...v11.0.0
[10.3.0]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.2.6...v10.3.0
[10.2.6]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.2.5...v10.2.6
[10.2.5]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.2.4...v10.2.5
[10.2.4]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.2.3...v10.2.4
[10.2.3]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.2.2...v10.2.3
[10.2.2]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.2.1...v10.2.2
[10.2.1]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.2.0...v10.2.1
[10.2.0]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.1.1...v10.2.0
[10.1.1]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.1.0...v10.1.1
[10.1.0]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.0.3...v10.1.0
[10.0.3]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.0.2...v10.0.3
[10.0.2]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.0.1...v10.0.2
[10.0.1]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v10.0.0...v10.0.1
[10.0.0]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v9.0.8...v10.0.0
[9.0.8]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v9.0.7...v9.0.8
[9.0.7]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v9.0.6...v9.0.7
[9.0.6]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v9.0.5...v9.0.6
[9.0.5]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v9.0.4...v9.0.5
[9.0.4]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v9.0.3...v9.0.4
[9.0.3]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v9.0.2...v9.0.3
[9.0.2]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v9.0.1...v9.0.2
[9.0.1]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v9.0.0...v9.0.1
[9.0.0]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v8.4.0...v9.0.0
[8.4.0]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v8.3.2...v8.4.0
[8.3.2]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v8.3.1...v8.3.2
[8.3.1]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v8.2.0...v8.3.1
[8.2.0]: https://github.com/codebeltnet/swashbuckle-aspnetcore/compare/v7.0.0...v8.2.0
[7.0.0]: https://github.com/codebeltnet/swashbuckle-aspnetcore/releases/tag/v7.0.0
