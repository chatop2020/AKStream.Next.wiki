# Licensing and Publishing

AKStream.Next allows for device application, license issuance, and import in deployment environments without public internet connectivity. The licensing platform simultaneously manages users, devices, orders, product versions, installation packages, and bilingual product documentation.

```mermaid
flowchart LR
    A[User registers deployment device] --> B[Request or purchase license]
    B --> C[Activate online or download offline license]
    C --> D[AKStream.Next imports and verifies]
    D --> E[Run within features and capacity]
```

## User Entry Points

- To apply for a license for a deployment instance: [Apply for and Import Offline Licenses](https://github.com/chatop2020/AKStream.Next/wiki/en-US--licensing--offline).
- To migrate or initialize the Help Center: [Import and Export Product Documentation](https://github.com/chatop2020/AKStream.Next/wiki/en-US--licensing--documentation).
- To download, verify, or upgrade installation packages: [Versions and Installation Packages](https://github.com/chatop2020/AKStream.Next/wiki/en-US--licensing--releases).
- To reset user passwords, inspect licensed devices, or merge account assets: [Manage Users, Devices, and Licensing Assets](https://github.com/chatop2020/AKStream.Next/wiki/en-US--licensing--user-management).

## Licensing Modes

Common modes include Trial, Free Basic License, Professional Basic License, as well as access or recording expansion packs. Specific available quotas and features are subject to the current plan on the licensing platform and the effective entitlements after device import.

Use the instance entitlement page to check available features and capacity. Adjust business scale or contact the provider when capacity is exhausted; stopping and cleanup remain available.

Entitlement capacity does not establish server performance; validate concurrency, storage and network separately.

## Trust and Security

Request files and license files are customer assets; store and transfer them through controlled channels.

## Licensing Anomalies

First, record the installation ID, product version, license ID, error code, and timestamp. Do not manually modify the license body or signature, and do not copy the entire configuration directory in an attempt to migrate a license from one machine to another. Regenerate the application via [Offline Licensing](https://github.com/chatop2020/AKStream.Next/wiki/en-US--licensing--offline) or contact the license administrator.
