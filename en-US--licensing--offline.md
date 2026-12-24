# Apply for and import an offline license

An offline instance uses the supplied request and import interfaces without public internet access. This guide describes customer operations only; do not edit license contents.


## Add AI or high availability to an installation

Before upgrading, check the licensed capabilities on each server. A legacy base license or trial does not enable video quality checks, video analysis, the standalone inference API or high availability. The open API and standalone inference API require separate entitlements. Existing recording search rights and channel limits remain valid.

A perpetual base license does not extend an add-on. For example, a 30-day fire detection add-on stops at its expiry without affecting recording rights. Check high availability on each primary and standby before scheduling the upgrade.

1. On the target server, export a fresh offline request from License Management. To add a new capability, install a release supporting it before exporting the request.
2. In the website user center, open My Devices and register or update the request. Check the installation ID if several devices have similar names.
3. Choose the required add-on or use an internal plan assigned by the administrator. Import the issued license on that same server.
4. Check the new capability and its expiration date. A feature-only add-on retains the current stream and recording allowances. For example, after enabling smoke detection, install a matching model, apply the rule and review the camera feed.

Recording search needs playable recordings and an index. The independent inference endpoint also needs API access and the analysis capability for the task. Check custom model access before importing your own weights.

Obtain HA access separately on each primary and standby server. You can export a request and import a license during initial HA setup. Standalone installations do not need HA. Before switching, check the standby has the permissions it needs, especially for AI tasks and recording search.

## Distinguish licensed recording from paused search

Review effective modules in license details on the current member. Trial includes basic recording and excludes intelligent recording search. A database connection, downloaded model or pgvector configuration cannot grant the feature.

- In 190, the HA overview can report both a ready primary and an unlicensed search warning. Rules and settings remain while queries and indexing pause. Disabling inference rules has a different effect. Licensed users can still query existing indexes.
- If search is needed, verify each candidate’s license. After import, read the effective modules again, check models and vector dependencies and run a query. For `409 feature_not_licensed`, review feature entitlements. Check account or token scope separately for permission failures.
- For HTTP 503, follow the [reason code table](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness). Base authorization, media and storage failures can still block readiness.


## Prepare information

Record the product version, instance identifier, device name, purpose and required capabilities and capacity. Arrange controlled file transfer.

## Step 1: export a request

Open the instance licensing page, confirm the target instance and export the request file. Do not edit or reuse it for another instance.

## Step 2: submit the request

Sign in to the official user portal, upload the original request and select an available plan or contact the provider.

## Step 3: download the file

Check the target device, plan and validity period. Download the original license file and transfer it through controlled media.

## Step 4: import and verify the result

Import the file into the original requesting instance. Check the returned result and entitlement page for features, capacity and validity, then verify actual business operations.

## Common failures

| Symptom | Action |
|---|---|
| Modified or unrecognized file | Download the official original again |
| Target instance mismatch | Submit a new request from the target instance |
| Expiry or time issue | Check system time and validity, then contact the provider |
| Insufficient capacity | Adjust usage or request expansion |

## Device migration

Contact the provider before migration or hardware changes and follow the supplied process for the target instance. Copying license files does not replace migration.

## Completion criteria

Entitlements match the request and business operations work within capacity. Retain the request, import result and necessary service records.

## View licensed capabilities

Open license details to see readable names for capabilities actually present in the effective entitlement. The list does not infer authorization from an edition name. Trial capabilities are explicitly labelled. Opening the dialog refreshes status; a failed refresh offers retry without presenting stale grants as current authorization.

A licensed capability still requires its configuration and runtime dependencies. `GET /api/v2/licensing/status` retains features codes and adds featureDetails with codes and display names, preserving compatibility with existing callers.
