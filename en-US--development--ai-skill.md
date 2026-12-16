# AI-assisted integration and customization

The official package includes the developer Skill at `Documentation/SKILL/akstream-next-integration`. It covers the complete public API and RTC SDK integration rules so AI can find interfaces, implement features and verify results in your business project.

## Browse and download online

Check the [published Skill versions](https://softnvr.com/api/public/developer-skills) first. Once 1.0.0.190 is listed, [read it online](https://softnvr.com/api/public/developer-skills/1.0.0.190/read) or [download its ZIP](https://softnvr.com/api/public/developer-skills/1.0.0.190/download). Until then, use the matching installation package or standalone ZIP.

These endpoints use the public Skill files retained during website import. Update the website application to a version supporting this feature, then import the matching documentation ZIP. Importing articles into an older application does not create the downloads. Match the deployed instance and SDK versions, and download the entire folder rather than saving only the webpage.

## Verify the download

In `references/contract.json` expect `productVersion` equal to `1.0.0.190` and `operationCount` equal to `689`, including 20 setup operations. Compare the SHA-256 of `openapi.json` with `openapiSha256` and follow the [Postman guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--assets). If they differ, extract the entire matching package into a clean directory.

For an offline check, ask the assistant which probe admits HA traffic and which credential reads media preparation progress. Expect HTTP 200 from `GET /api/v2/ha/ready` and `X-AK-Setup-Token` on `GET /api/v2/setup/media/build/status`.

## Installation

Copy the entire `akstream-next-integration` folder into your AI development tool's skills directory, retaining its references. Tools supporting explicit invocation can use `$akstream-next-integration`; other tools can load `SKILL.md` as the entry point and follow its reference links.

## Obtain the complete Skill

Take the entire `Documentation/SKILL/akstream-next-integration` folder from the [matching official installation package](https://github.com/chatop2020/AKStream.Next/wiki/en-US--licensing--releases), or use the provider's matching standalone Skill ZIP. Retain OpenAPI, the operation index, version metadata, task guides and images. This article explains usage for developers; the AI entry point is the folder's `SKILL.md`.

## Let AI use all public documentation

AI may search and read the entire public `Documentation` directory for the task, beyond the Skill's own references. In the package, the documentation root is two levels above the Skill folder. Begin with `Home.md`, `_Sidebar.md` and `catalog.json`, then search by feature, endpoint, field, error code or SDK method and inspect relevant articles and images. Read on demand rather than loading everything at once.

If the Skill is installed separately, tell AI where the full `Documentation` directory is located. Without it, use bundled references and supply matching documentation when needed. This access covers public deliverables only, not private sources or runtime credentials.

## Information to provide

Describe the target version and HTTPS address, business features, RTC client platform, and permitted test environment and resources. Supply API Tokens through controlled runtime configuration, never through chat, source or screenshots. Your business backend must authorize users and resources.

## Contents

| File | Purpose |
|---|---|
| `SKILL.md` | Task routing, product boundaries, API and SDK responsibilities and completion criteria |
| `references/architecture.md` | Third-party product structure and customization scope |
| `references/api.md` | API discovery and development rules for complete WebUI functionality |
| `references/rtc.md` | Meeting identity, SDK, host and cross-platform acceptance rules |
| `references/recipes.md` | Recipes for live video, recordings, formal meetings and platform integration |
| `references/api-operations.md` | All public methods, paths and permissions |
| `references/openapi.json` | Request fields, models, types and constraints |
| `references/contract.json` | Contract version, digest and operation count |
| `references/postman-collection.json` | Test requests derived from the same public contract |
| `references/postman-environment.json` | Environment template with empty credentials |
| `references/guides/` | Task guides exported from the matching help-center source |

## Example task

Tell AI: “Use the AKStream.Next integration Skill to implement channel management, live playback and recording queries in our backend. Check the deployment version first, call APIs through our backend, and give browsers only authorized short-lived media URLs. Verify missing permissions, expired tickets and asynchronous failures.”

For RTC tasks, also specify Web, Android, iOS or UniApp, require the matching official SDK, and report compilation, runtime and actual-device verification separately.

## Information and delivery boundaries

The Skill provides public contracts and SDK usage only. It does not provide server sources, licensing implementation, internal business processes or core implementation details. Customize the delivered WebUI, SDK and Demo sources; extend business behavior through public APIs. Contact the provider for missing version capabilities rather than editing platform data or simulating success.

Documentation coverage and static checks do not establish that every feature was tested on site. Check the deployed version, permissions, capacity, device capabilities and platform configuration individually.
