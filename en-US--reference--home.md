# Reference

This group of pages is intended for quick lookup and is not designed as a primary learning path. When attempting to achieve a business goal, please prioritize starting from "Getting Started," "Device Integration," or "Viewing and Recording."

```mermaid
flowchart LR
    A[Encounter a specific term or setting] --> B[Choose reference type]
    B --> C[Ports · config · API · compatibility · terms]
```

## Available Content

- [Ports and Firewall](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--ports): Default ports, directions, and exposure scopes for each protocol.
- [Configuration and Effective Rules](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--config): Configuration sources, priorities, hot updates, restarts, and sensitive fields.
- [API and Model Index](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--api): Versioned OpenAPI, Swagger, and full index entry points.
- [Capabilities and Compatibility Boundaries](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--compatibility): Currently defined capabilities, limitations, and production evidence levels.
- [Terminology and Status](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--glossary): Semantics for devices, channels, nodes, commands, and deletions.

## Reference Data Sources

This help center retains stable public information. The bundled integration Skill provides complete public APIs, request/response models and permissions, with integrity checks at release time.

If the help center is inconsistent with the interfaces or configurations of the target deployment, the OpenAPI delivered with the target version package, the effective running configuration, and the system read-back shall prevail. Please submit a documentation issue in such cases.

## How to Report Documentation Issues

Provide the document title, language, product version, problematic paragraph, expected behavior, and actual code or page evidence. Do not send outdated screenshots alone; try to attach the target version's OpenAPI, error TraceId, or configuration field paths. Please sanitize any keys or device credentials before submission.
