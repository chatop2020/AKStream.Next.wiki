# System, operations, and node APIs

Use this layer to inspect platform health, nodes, configuration, logs, and operational jobs. Business applications normally read status; administrators own configuration and lifecycle changes.

This page covers **238** operations. Each row states the endpoint, purpose, timing, completion check, and caller identity. Use the matching OpenAPI file for exact field schemas.

> Business APIs may be called by the WebUI or an authorized integration. Administrator APIs require an admin session. Internal APIs and callbacks are only for trusted product components.

**Common instructions used in the tables**

- **Member maintenance session** · Connect directly to the standby. Pause candidacy before upgrades, entry changes or departure. Send the single-use code in X-AK-Maintenance for login, then the returned local session token. See the HA deployment guide for local actions.
- **HA upgrade review** · Sign in as a super administrator on the current primary. Read members, runtime IDs and epoch before planning. Online and Upload update the primary last. Sync targets older standbys only. Confirm with UPGRADE or stop subsequent work with STOP.
- **Database switch checks** · Use an interactive super administrator session. Read the fingerprint from settings and test the migrated schema and identity. After stopping writes and verifying the migration, submit testId and confirmApply=true within five minutes. Restart this member and verify the active connection.
- **Load, refresh or search** · Use it when loading a page, refreshing state, or searching current data.
- **Submit changes** · Use it when the user submits this action or configuration change.
- **Check data and status** · Use the returned data, paging totals, and current resource state.
- **Verify saved and live state** · Read the target resource again and verify both saved and runtime state.

## 系统与健康

| Endpoint | Plain meaning | When to use it | How to confirm | Audience / permission | Main input |
|---|---|---|---|---|---|
| `GET /api/v2/config/center` | Read config / center. | Load, refresh or search | Check data and status | Administrator API<br>`system.config.view` | No business input |
| `PUT /api/v2/config/center` | Update config / center. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | AkConfigurationPatchRequest |
| `GET /api/v2/config/raw` | Read config / raw. | Load, refresh or search | Check data and status | Administrator API<br>`system.config.raw.manage` | fileName |
| `PUT /api/v2/config/raw` | Update config / raw. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.raw.manage` | AkRawConfigurationApplyRequest |
| `POST /api/v2/config/raw/plan` | Create or run config / raw / plan. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.raw.manage` | AkRawConfigurationPlanRequest |
| `GET /api/v2/config/runtime` | Read config / runtime. | Load, refresh or search | Check data and status | Administrator API<br>`system.config.view` | No business input |
| `PUT /api/v2/config/runtime` | Update config / runtime. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | AkRuntimeConfigurationApplyRequest |
| `POST /api/v2/config/runtime/plan` | Create or run config / runtime / plan. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | AkRuntimeConfigurationPlanRequest |
| `GET /api/v2/events/outbox` | Read events / outbox. | Load, refresh or search | Check data and status | Business API<br>`system.logs.view` | page, pageSize |
| `GET /api/v2/events/runtime/info` | Read events / runtime / info. | Load, refresh or search | Check data and status | Business API<br>`authenticated` | No business input |
| `GET /api/v2/events/runtime/ws` | Read events / runtime / ws. | Load, refresh or search | Handle authentication, disconnects, reconnects, and event sequence numbers after the WebSocket upgrade. | Business API<br>`authenticated` | No business input |
| `GET /api/v2/ha/configuration` | Read ha / configuration. | Check one member directly. | Check data and status | Business API<br>`system.config.view` | No business input |
| `PUT /api/v2/ha/configuration` | Update ha / configuration. | Check member identity and dependencies during setup. | After saving, restart this member under supervision. Verify its role and readiness. | Business API<br>`system.config.manage` | HaConfigurationRequest |
| `POST /api/v2/ha/configuration/join-package` | Export a protected join package for one standby. | Check member identity and dependencies during setup. | A signed-in super administrator on the primary specifies the target member and direct URL. Transfer the file and passphrase separately. | Business API<br>`*` | HaJoinExportRequest |
| `POST /api/v2/ha/configuration/maintenance` | Pause or resume a member’s election participation. | Check member identity and dependencies during setup. | Submit the member and current term as a signed-in super administrator on the primary. Confirm primary handover explicitly. Resuming does not preempt. | Business API<br>`*` | HaMaintenanceRequest |
| `POST /api/v2/ha/configuration/maintenance-code` | Issue a one-time code for the target standby. | Check member identity and dependencies during setup. | A super administrator on the primary specifies the online standby or maintenance member, group and current term. Keep the single-use code private and redeem within three minutes. | Business API<br>`*` | HaMaintenanceCodeRequest |
| `POST /api/v2/ha/configuration/member-template` | Create or run ha / configuration / member template. | Check member identity and dependencies during setup. | Review the check result or template. This operation does not switch roles. | Business API<br>`system.config.manage` | HaMemberTemplateRequest |
| `POST /api/v2/ha/configuration/standalone-join` | Preview a join package or pause a standalone member for enrollment. | Check member identity and dependencies during setup. | Standalone super administrator session only. Preview first, pause the host and use the local join wizard for verification and irreversible cleanup. | Business API<br>`*` | HaStandaloneJoinRequest |
| `POST /api/v2/ha/configuration/test` | Create or run ha / configuration / test. | Check member identity and dependencies during setup. | Review the check result or template. This operation does not switch roles. | Business API<br>`system.config.manage` | HaConfigurationRequest |
| `POST /api/v2/ha/configuration/transfer` | Request a one-time handover to a specific eligible standby. | Check member identity and dependencies during setup. | Interactive super administrator session only. Read the primary overview and verify the group, term, target fingerprint and configuration revision. Repeat the target name in confirmation. After acceptance verify the new term, readiness, VIP and media through the shared entry. Never automatically replay. | Business API<br>`*` | HaTransferRequest |
| `POST /api/v2/ha/configuration/validate` | Create or run ha / configuration / validate. | Check member identity and dependencies during setup. | Review the check result or template. This operation does not switch roles. | Business API<br>`system.config.manage` | HaConfigurationRequest |
| `GET /api/v2/ha/live` | Check whether this member is running. | Check one member directly. | Check liveness or role. Use /api/v2/ha/ready for traffic decisions. | Public entry<br>`Public authentication flow` | No business input |
| `POST /api/v2/ha/local-maintenance/detach` | Retire this member and return to independent setup. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required), HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/keepalived` | Preview or confirm the local readiness check. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required), HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/license-import` | Import a license issued for this standby. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required), HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/license-request` | Read the licensing request code of this standby. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required), HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/login` | Redeem a one-time maintenance code on the target member. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-code` | X-AK-Maintenance (required) |
| `POST /api/v2/ha/local-maintenance/logout` | End the local maintenance session. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required) |
| `POST /api/v2/ha/local-maintenance/online-cancel` | Cancel this member’s ongoing official package download. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required), HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/online-check` | Check the official release catalog for this paused member. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required), HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/online-download` | Download and validate the official package on this member without installing it. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required), HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/packages` | Upload and validate a release for this standby. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required), Stream |
| `POST /api/v2/ha/local-maintenance/start` | Confirm an upgrade on the paused member. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required), HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/status` | Read local maintenance, license and upgrade status. | Check member identity and dependencies during setup. | Member maintenance session | Business API<br>`maintenance-session` | X-AK-Maintenance (required) |
| `GET /api/v2/ha/overview` | Read HA runtime, active membership, VIP, Keepalived and feature warnings. | Review roles, leases, entry points and warnings in the runtime overview. | Read the version and canTakeOver flag of each online member in memberDetails. Leave unreported versions unknown. Check ready before routing traffic. | Business API<br>`system.config.view` | No business input |
| `GET /api/v2/ha/ready` | Check whether this member can accept HA traffic. | Check one member directly. | Route HA traffic only on HTTP 200. Standalone, standby, recovery or unavailable dependencies return 503. | Public entry<br>`Public authentication flow` | No business input |
| `GET /api/v2/ha/status` | Read the member role, term and write eligibility. | Check one member directly. | Check liveness or role. Use /api/v2/ha/ready for traffic decisions. | Public entry<br>`Public authentication flow` | No business input |
| `GET /api/v2/setup/catalog` | Read setup / catalog. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required) |
| `POST /api/v2/setup/complete` | Apply the confirmed setup and begin restart. | Use the installation code during first-run setup. | Check completion and restart instructions. On timeout read setup status before retrying. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunInstallationRequest |
| `POST /api/v2/setup/database/test` | Test the application database and preview user tables. | Use the installation code during first-run setup. | Read-only preview. Check databaseExists and recreateRequired. Removal requires the target name or filename and the current resetFingerprint. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunDatabaseInput |
| `GET /api/v2/setup/detect/network` | Read setup / detect / network. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required) |
| `POST /api/v2/setup/detect/nginx` | Create or run setup / detect / nginx. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunEnvironmentDetectionRequest |
| `POST /api/v2/setup/files/browse` | Create or run setup / files / browse. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunPathRequest |
| `POST /api/v2/setup/files/directories` | Create or run setup / files / directories. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunDirectoryCreateRequest |
| `GET /api/v2/setup/files/roots` | Read setup / files / roots. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required) |
| `POST /api/v2/setup/files/validate` | Create or run setup / files / validate. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunPathRequest |
| `POST /api/v2/setup/ha/cancel-standalone-join` | Cancel enrollment before cleanup and resume standalone service. | Use the installation code during first-run setup. | Use the local setup code to cancel before cleanup starts. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required) |
| `POST /api/v2/setup/ha/groups` | List available HA groups and members. | Use the installation code during first-run setup. | List groups and member leases under the selected coordinator prefix. A selection still requires group keys. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunHaInput |
| `POST /api/v2/setup/ha/import-join-package` | Import a protected standby join package. | Use the installation code during first-run setup. | Import an encrypted package on the standby. Use the temporary ticket for Join only. Keys are written at final confirmation. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunJoinImport |
| `POST /api/v2/setup/ha/remove-stopped-group` | Retire an inactive etcd group after explicit confirmation. | Only after all former members are stopped and the operator confirms retirement. | Immediately remove the specified etcd group records. Retain the database and recordings. The preview expires after five minutes. Recheck after timeout and never retry automatically. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunGroupRemoval |
| `POST /api/v2/setup/ha/shared-database` | Verify access to the original shared database for a joining member. | Use the installation code during first-run setup. | Join checks the shared database, users and storage credentials read-only. Verify the original keys and database on failure. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunInstallationRequest |
| `POST /api/v2/setup/ha/test` | Check coordinator connectivity and group membership. | Use the installation code during first-run setup. | Inspect success, errors and details. For an existing group, display members and active leases before offering Join or a new name. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunInstallationRequest |
| `GET /api/v2/setup/media/build/inspect` | Read setup / media / build / inspect. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | sourceMode, X-AK-Setup-Token (required) |
| `POST /api/v2/setup/media/build/start` | Create or run setup / media / build / start. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunMediaBuildRequest |
| `GET /api/v2/setup/media/build/status` | Read setup / media / build / status. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required) |
| `POST /api/v2/setup/notifications/test` | Create or run setup / notifications / test. | Use the installation code during first-run setup. | Send X-AK-Setup-Token. Review the returned state, checks or failure reason. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunNotificationInput |
| `POST /api/v2/setup/preflight` | Review the final setup plan and blocking errors. | Use the installation code during first-run setup. | Check success, errors, warnings and final ports. Review details.keepalived.restoreTracking and the path, files and bytes of each entry in details.standaloneCleanup.historicalRecordRoots. Preflight does not clear tables or reload services. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunInstallationRequest |
| `GET /api/v2/setup/progress` | Read setup / progress. | Use the installation code during first-run setup. | Use the setup token. percent measures the current stage and cleanupPercent counts cleanup operations. A null percentage means the total is unknown. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required) |
| `GET /api/v2/setup/status` | Read setup / status. | Check installation mode first. | Read the installation state without a setup token. | Public entry<br>`Public authentication flow` | No business input |
| `POST /api/v2/setup/storage/test` | Test recording storage with a temporary object. | Use the installation code during first-run setup. | Verify upload, readback, Range and deletion with a dedicated test object. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunObjectStorageInput |
| `POST /api/v2/setup/vector/test` | Check the selected vector service without creating a database. | Use the installation code during first-run setup. | Read-only. For pgvector check the target database, vector extension and schema privileges. A pending database is created in step 10. | First-time setup only<br>`setup-token` | X-AK-Setup-Token (required), FirstRunVectorInput |
| `GET /api/v2/system/api-docs` | Read system / api docs. | Load, refresh or search | Check data and status | Diagnostic API<br>`system.view` | No business input |
| `GET /api/v2/system/background-tasks` | Read system / background tasks. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `GET /api/v2/system/clock` | Read the responding member’s local clock, UTC offset and configured time zone. | Load, refresh or search | Check data and status | Business API<br>`authenticated` | No business input |
| `POST /api/v2/system/config/deploy` | Create or run system / config / deploy. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | SystemConfigDeployRequest |
| `GET /api/v2/system/config/effective` | Read system / config / effective. | Load, refresh or search | Check data and status | Administrator API<br>`system.config.view` | scopeType, scopeId |
| `POST /api/v2/system/config/plan` | Create or run system / config / plan. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | SystemConfigPlanRequest |
| `GET /api/v2/system/config/revisions` | Read system / config / revisions. | Load, refresh or search | Check data and status | Administrator API<br>`system.config.view` | scopeType, scopeId, limit |
| `POST /api/v2/system/config/rollback` | Create or run system / config / rollback. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | SystemConfigRollbackRequest |
| `GET /api/v2/system/config/scopes` | Read system / config / scopes. | Load, refresh or search | Check data and status | Administrator API<br>`system.config.view` | No business input |
| `POST /api/v2/system/config/wizard/apply` | Create or run system / config / wizard / apply. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | ConfigurationWizardApplyRequest |
| `GET /api/v2/system/config/wizard/assessment` | Read system / config / wizard / assessment. | Load, refresh or search | Check data and status | Administrator API<br>`system.config.view` | nodeId |
| `GET /api/v2/system/config/wizard/catalog` | Read system / config / wizard / catalog. | Load, refresh or search | Check data and status | Administrator API<br>`system.config.view` | nodeId |
| `POST /api/v2/system/config/wizard/plan` | Create or run system / config / wizard / plan. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | ConfigurationWizardPlanRequest |
| `POST /api/v2/system/config/wizard/recommend` | Create or run system / config / wizard / recommend. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | ConfigurationWizardRecommendRequest |
| `GET /api/v2/system/console/summary` | Read system / console / summary. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `GET /api/v2/system/data-retention/cleanup/preview` | Read system / data retention / cleanup / preview. | Load, refresh or search | Check data and status | Business API<br>`system.config.view` | actor, reason |
| `POST /api/v2/system/data-retention/cleanup/run-once` | Create or run system / data retention / cleanup / run once. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | DataRetentionCleanupRunRequest |
| `GET /api/v2/system/database-schema-audit` | Read system / database schema audit. | Load, refresh or search | Check data and status | Business API<br>`system.view` | includeDdl, maxDdlChars |
| `POST /api/v2/system/database/apply` | Recheck and save a local connection for the next restart. | Submit changes | Database switch checks | Administrator API<br>`*` | ApplyDatabaseSettings |
| `GET /api/v2/system/database/settings` | Read the running and saved business database settings without passwords. | Load, refresh or search | Database switch checks | Administrator API<br>`*` | No business input |
| `POST /api/v2/system/database/test` | Check the migrated schema and caller identity using read-only queries. | Submit changes | Database switch checks | Administrator API<br>`*` | TestDatabaseSettings |
| `POST /api/v2/system/filesystem/directories` | Create or run system / filesystem / directories. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | SystemDirectoryCreateRequest |
| `GET /api/v2/system/filesystem/entries` | Read system / filesystem / entries. | Load, refresh or search | Check data and status | Administrator API<br>`system.config.manage` | fieldPath (required), path |
| `GET /api/v2/system/filesystem/roots` | Read system / filesystem / roots. | Load, refresh or search | Check data and status | Administrator API<br>`system.config.manage` | fieldPath (required) |
| `POST /api/v2/system/filesystem/validate` | Create or run system / filesystem / validate. | Submit changes | Verify saved and live state | Administrator API<br>`system.config.manage` | SystemPathValidationRequest |
| `GET /api/v2/system/info` | Read system / info. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `GET /api/v2/system/legacy-api-coverage` | Read system / legacy api coverage. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `GET /api/v2/system/lifecycle/agents` | Read system / lifecycle / agents. | Load, refresh or search | Check data and status | Administrator API<br>`system.lifecycle.view` | No business input |
| `POST /api/v2/system/lifecycle/agents/{nodeId}/enrollment` | Create or run system / lifecycle / agents / the selected nodeId / enrollment. | Submit changes | Verify saved and live state | Administrator API<br>`system.lifecycle.manage` | nodeId (required), CreateNodeAgentEnrollmentRequest |
| `GET /api/v2/system/lifecycle/operations` | Read system / lifecycle / operations. | Load, refresh or search | Check data and status | Administrator API<br>`system.lifecycle.view` | nodeId, limit |
| `POST /api/v2/system/lifecycle/operations` | Create or run system / lifecycle / operations. | Submit changes | Verify saved and live state | Administrator API<br>`system.lifecycle.manage` | CreateNodeLifecycleOperationRequest |
| `POST /api/v2/system/logs/agent/sessions` | Create or run system / logs / agent / sessions. | Submit changes | Verify saved and live state | Business API<br>`system.logs.view` | LogDiagnosticAgentStartRequest |
| `GET /api/v2/system/logs/agent/sessions/{id}` | Read system / logs / agent / sessions / the selected id. | Load, refresh or search | Check data and status | Business API<br>`system.logs.view` | id (required) |
| `POST /api/v2/system/logs/agent/sessions/{id}/cancel` | Create or run system / logs / agent / sessions / the selected id / cancel. | Submit changes | Verify saved and live state | Business API<br>`system.logs.view` | id (required) |
| `GET /api/v2/system/logs/agent/sessions/{id}/events` | Read system / logs / agent / sessions / the selected id / events. | Load, refresh or search | Check data and status | Business API<br>`system.logs.view` | id (required), after |
| `POST /api/v2/system/logs/agent/sessions/{id}/messages` | Create or run system / logs / agent / sessions / the selected id / messages. | Submit changes | Verify saved and live state | Business API<br>`system.logs.view` | id (required), LogDiagnosticAgentMessageRequest |
| `GET /api/v2/system/logs/analysis/status` | Read system / logs / analysis / status. | Load, refresh or search | Check data and status | Business API<br>`system.logs.view` | No business input |
| `POST /api/v2/system/logs/analyze` | Create or run system / logs / analyze. | Submit changes | Verify saved and live state | Business API<br>`system.logs.view` | LogAnalysisRequest |
| `GET /api/v2/system/logs/catalog` | List local and replicated application logs with source members, current roles and synchronization status. | Load, refresh or search | Check data and status | Business API<br>`system.logs.view` | No business input |
| `GET /api/v2/system/logs/files/{fileId}/download` | Read system / logs / files / the selected fileId / download. | Load, refresh or search | Check data and status | Business API<br>`system.logs.download` | fileId (required), nodeId |
| `POST /api/v2/system/logs/files/archive` | Download a ZIP of selected application logs. | Submit changes | Verify saved and live state | Business API<br>`system.logs.download` | LogArchiveRequest |
| `GET /api/v2/system/logs/query` | Read system / logs / query. | Load, refresh or search | Check data and status | Business API<br>`system.logs.view` | Source (required), FileId, Level, Keyword, TraceId, From, To, TailLines |
| `POST /api/v2/system/logs/read` | Read or search application logs. Use nodeId for the responding member and sourceNodeId to filter by origin. Keep the same filters on every page. | Submit changes | Verify saved and live state | Business API<br>`system.logs.view` | LogReadRequest |
| `GET /api/v2/system/logs/sources` | Read system / logs / sources. | Load, refresh or search | Check data and status | Business API<br>`system.logs.view` | No business input |
| `GET /api/v2/system/logs/stream` | Read system / logs / stream. | Load, refresh or search | Check data and status | Business API<br>`system.logs.view` | after, sessionId, tail, nodeIds, mediaServerIds |
| `GET /api/v2/system/migration-audit` | Read system / migration audit. | Load, refresh or search | Check data and status | Business API<br>`system.view` | clusterId, includeSamples, sampleSize, includePassed |
| `POST /api/v2/system/migration-audit/removed-protocol-residues/cleanup` | Create or run system / migration audit / removed protocol residues / cleanup. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | RemovedProtocolResidueCleanupRequest |
| `POST /api/v2/system/notifications/email/test` | Create or run system / notifications / email / test. | Submit changes | Verify saved and live state | Business API<br>`system.view` | SystemEmailTestRequest |
| `GET /api/v2/system/openapi-audit` | Read system / openapi audit. | Load, refresh or search | Check data and status | Diagnostic API<br>`system.view` | onlyProblems |
| `GET /api/v2/system/parity-audit` | Read system / parity audit. | Load, refresh or search | Check data and status | Business API<br>`system.view` | clusterId, checkDatabase, includeDetails, includePassed |
| `GET /api/v2/system/readiness` | Read system / readiness. | Load, refresh or search | Check data and status | Business API<br>`system.view` | checkDatabase, checkZlm |
| `GET /api/v2/system/roles` | Read system / roles. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `GET /api/v2/system/runtime/diagnostics` | Read system / runtime / diagnostics. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `GET /api/v2/system/runtime/ports` | Read system / runtime / ports. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `GET /api/v2/system/runtime/tuning` | Read system / runtime / tuning. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `PUT /api/v2/system/runtime/tuning` | Update system / runtime / tuning. | Submit changes | Verify saved and live state | Business API<br>`system.host.manage` | HostTuningApplyRequest |
| `POST /api/v2/system/runtime/tuning/plan` | Create or run system / runtime / tuning / plan. | Submit changes | Verify saved and live state | Business API<br>`system.host.manage` | HostTuningPlanRequest |
| `GET /api/v2/system/source-documentation-audit` | Read system / source documentation audit. | Load, refresh or search | Check data and status | Diagnostic API<br>`system.view` | onlyProblems, checkParameterAndReturnTags, maxResults |
| `GET /api/v2/system/swagger` | Read system / swagger. | Load, refresh or search | Check data and status | Diagnostic API<br>`system.view` | No business input |
| `GET /api/v2/system/tasks` | Read system / tasks. | Load, refresh or search | Check data and status | Business API<br>`system.tasks.view` | No business input |
| `POST /api/v2/system/tasks/{taskName}/run` | Create or run system / tasks / the selected taskName / run. | Submit changes | An HTTP success means accepted; poll or subscribe until the resource reaches a final state. | Business API<br>`system.tasks.execute` | taskName (required), RunSystemTaskRequest |
| `GET /api/v2/system/tls/acme` | Read system / tls / acme. | Load, refresh or search | Check data and status | Business API<br>`system.config.view` | No business input |
| `POST /api/v2/system/tls/acme/apply-nginx` | Create or run system / tls / acme / apply nginx. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | No business input |
| `PUT /api/v2/system/tls/acme/automation` | Update system / tls / acme / automation. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | AcmeAutomationRequest |
| `POST /api/v2/system/tls/acme/complete` | Create or run system / tls / acme / complete. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | AcmeCompleteRequest |
| `POST /api/v2/system/tls/acme/issue` | Create or run system / tls / acme / issue. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | AcmeCertificateRequest |
| `POST /api/v2/system/tls/acme/preflight` | Create or run system / tls / acme / preflight. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | AcmeCertificateRequest |
| `POST /api/v2/system/tls/acme/prepare` | Create or run system / tls / acme / prepare. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | AcmeCertificateRequest |
| `POST /api/v2/system/tls/acme/renew` | Create or run system / tls / acme / renew. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | AcmeRenewRequest |
| `GET /api/v2/system/tls/deployment` | Read system / tls / deployment. | Load, refresh or search | Check data and status | Business API<br>`system.config.view` | No business input |
| `POST /api/v2/system/tls/nginx/reload` | Create or run system / tls / nginx / reload. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | NginxReloadRequest |
| `POST /api/v2/system/tls/nginx/template` | Create or run system / tls / nginx / template. | Submit changes | For a separate proxy, upstreamHost is the LAN address of AKStream.Next. Certificate and key paths belong to the proxy host. | Business API<br>`system.config.manage` | NginxTemplateRequest |
| `POST /api/v2/system/tls/nginx/validate` | Create or run system / tls / nginx / validate. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | No business input |
| `GET /api/v2/system/upgrades` | Read system / upgrades. | Load, refresh or search | Check data and status | Business API<br>`system.upgrade.view` | No business input |
| `GET /api/v2/system/upgrades/{id}` | Read system / upgrades / the selected id. | Load, refresh or search | Check data and status | Business API<br>`system.upgrade.view` | id (required) |
| `POST /api/v2/system/upgrades/{id}/start` | Create or run system / upgrades / the selected id / start. | Submit changes | An HTTP success means accepted; poll or subscribe until the resource reaches a final state. | Business API<br>`system.upgrade.manage` | id (required), StartSystemUpgradeRequest |
| `GET /api/v2/system/upgrades/ha` | List standby platforms and the latest local batch. | Load, refresh or search | Use batch.plan.id to identify the run. batch.packages reports package preparation on the initiating primary. batch.steps covers LAN transfer and member installation checks. Unconfirmed requires receipt verification. Never replay installation after a handover. | Business API<br>`system.upgrade.view` | No business input |
| `POST /api/v2/system/upgrades/ha/plan` | Validate members and required platform archives before a rolling upgrade. | Submit changes | HA upgrade review | Business API<br>`system.upgrade.manage` | HaUpgradeSelection |
| `POST /api/v2/system/upgrades/ha/start` | Confirm a reviewed HA upgrade plan and start distribution. | Submit changes | HA upgrade review | Business API<br>`system.upgrade.manage` | HaUpgradeConfirmation |
| `POST /api/v2/system/upgrades/ha/stop` | Stop the HA batch at a safe boundary. | Submit changes | HA upgrade review | Business API<br>`system.upgrade.manage` | HaUpgradeConfirmation |
| `GET /api/v2/system/upgrades/online` | Read system / upgrades / online. | Load, refresh or search | Check data and status | Business API<br>`system.upgrade.view` | No business input |
| `POST /api/v2/system/upgrades/online/cancel` | Create or run system / upgrades / online / cancel. | Submit changes | Verify saved and live state | Business API<br>`system.upgrade.manage` | No business input |
| `POST /api/v2/system/upgrades/online/check` | Create or run system / upgrades / online / check. | Submit changes | Verify saved and live state | Business API<br>`system.upgrade.manage` | No business input |
| `GET /api/v2/system/upgrades/online/download` | Read system / upgrades / online / download. | Load, refresh or search | Check data and status | Business API<br>`system.upgrade.view` | No business input |
| `POST /api/v2/system/upgrades/online/download` | Create or run system / upgrades / online / download. | Submit changes | Verify saved and live state | Business API<br>`system.upgrade.manage` | DownloadSystemUpdateRequest |
| `POST /api/v2/system/upgrades/packages` | Create or run system / upgrades / packages. | Submit changes | Send a binary stream with X-AKStream-Package-Name. Use forStandby=true on the primary to stage a supplemental platform archive. | Business API<br>`system.upgrade.manage` | forStandby |
| `GET /api/v2/system/version` | Read system / version. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `GET /api/v2/system/webhooks/catalog` | Read system / webhooks / catalog. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `POST /api/v2/system/webhooks/deliveries/{id}/retry` | Create or run system / webhooks / deliveries / the selected id / retry. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | id (required) |
| `POST /api/v2/system/webhooks/outbox/{id}/retry` | Create or run system / webhooks / outbox / the selected id / retry. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | id (required) |
| `GET /api/v2/system/webhooks/status` | Read system / webhooks / status. | Load, refresh or search | Check data and status | Business API<br>`system.view` | No business input |
| `GET /api/v2/system/webhooks/subscriptions` | Read system / webhooks / subscriptions. | Load, refresh or search | Check data and status | Business API<br>`system.view` | includeArchived |
| `POST /api/v2/system/webhooks/subscriptions` | Create or run system / webhooks / subscriptions. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | OutboundWebhookSubscriptionRequest |
| `PUT /api/v2/system/webhooks/subscriptions/{id}` | Update system / webhooks / subscriptions / the selected id. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | id (required), OutboundWebhookSubscriptionRequest |
| `POST /api/v2/system/webhooks/subscriptions/{id}/archive` | Create or run system / webhooks / subscriptions / the selected id / archive. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | id (required) |
| `GET /api/v2/system/webhooks/subscriptions/{id}/deliveries` | Read system / webhooks / subscriptions / the selected id / deliveries. | Load, refresh or search | Check data and status | Business API<br>`system.view` | id (required), page, pageSize |
| `POST /api/v2/system/webhooks/subscriptions/{id}/test` | Create or run system / webhooks / subscriptions / the selected id / test. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | id (required), OutboundWebhookTestRequest |
| `POST /api/v2/system/webhooks/test` | Create or run system / webhooks / test. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | OutboundWebhookTestRequest |
| `POST /api/v2/system/zlm-configuration/apply` | Create or run system / zlm configuration / apply. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | ZlmConfigurationApplyRequest |
| `GET /api/v2/system/zlm-configuration/operations/{id}` | Read system / zlm configuration / operations / the selected id. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | id (required) |
| `POST /api/v2/system/zlm-configuration/plan` | Create or run system / zlm configuration / plan. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | ZlmConfigurationPlanRequest |
| `POST /api/v2/system/zlm-configuration/read` | Create or run system / zlm configuration / read. | Submit changes | Verify saved and live state | Business API<br>`nodes.view` | ZlmConfigurationContext |
| `GET /health` | Read health. | Load, refresh or search | Check data and status | Public entry<br>`Public authentication flow` | No business input |

## 日志与安全

| Endpoint | Plain meaning | When to use it | How to confirm | Audience / permission | Main input |
|---|---|---|---|---|---|
| `GET /api/v2/logging/level` | Read logging / level. | Load, refresh or search | Check data and status | Business API<br>`system.logs.view` | No business input |
| `PUT /api/v2/logging/level` | Update logging / level. | Submit changes | Verify saved and live state | Business API<br>`system.logs.manage` | GlobalLogLevelRequest |
| `POST /api/v2/logging/overrides` | Create or run logging / overrides. | Submit changes | Verify saved and live state | Business API<br>`system.logs.manage` | LogLevelOverrideRequest |
| `DELETE /api/v2/logging/overrides/{scope}/{key}` | Delete logging / overrides / the selected scope / the selected key. | Use it only after the user has reviewed and confirmed the affected data. | Verify saved and live state | Business API<br>`system.logs.manage` | scope (required), key (required) |
| `PUT /api/v2/logging/zlm-module-output` | Update logging / zlm module output. | Submit changes | Verify saved and live state | Business API<br>`system.logs.manage` | ZlmModuleOutputLogRequest |
| `PUT /api/v2/logging/zlm-process-output` | Update logging / zlm process output. | Submit changes | Verify saved and live state | Business API<br>`system.logs.manage` | ZlmProcessOutputLogRequest |

## 集群与节点

| Endpoint | Plain meaning | When to use it | How to confirm | Audience / permission | Main input |
|---|---|---|---|---|---|
| `GET /api/v2/cluster/monitoring` | Read cluster / monitoring. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | clusterId, historyMinutes, historyNodeId, historyStart, historyEnd, historyBucketSeconds |
| `GET /api/v2/cluster/monitoring/current` | Read cluster / monitoring / current. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | clusterId |
| `GET /api/v2/cluster/monitoring/local-runtime` | Read cluster / monitoring / local runtime. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | No business input |
| `GET /api/v2/cluster/status` | Read cluster / status. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | clusterId |
| `GET /api/v2/media-servers` | Read media servers. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | clusterId |
| `GET /api/v2/media-servers/{mediaServerId}/references` | Read media servers / the selected mediaServerId / references. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | mediaServerId (required), clusterId, sampleSize |
| `POST /api/v2/media-servers/{mediaServerId}/retire` | Create or run media servers / the selected mediaServerId / retire. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | mediaServerId (required), clusterId, RetireMediaServerRequest |
| `GET /api/v2/node/commands` | Read node / commands. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | page, pageSize, nodeId, zlmNodeId, status, commandType, requestedBy, localOnly, from, to, sinceHours, keyword |
| `GET /api/v2/node/commands/{commandId}` | Read node / commands / the selected commandId. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | commandId (required) |
| `GET /api/v2/node/commands/{commandId}/detail` | Read node / commands / the selected commandId / detail. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | commandId (required) |
| `GET /api/v2/node/commands/local` | Read node / commands / local. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | status |
| `GET /api/v2/node/commands/stats` | Read node / commands / stats. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | nodeId, zlmNodeId, status, commandType, requestedBy, localOnly, from, to, sinceHours, keyword |
| `GET /api/v2/node/ffmpeg-templates` | Read node / ffmpeg templates. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | mediaServerId |
| `POST /api/v2/node/ffmpeg-templates` | Create or run node / ffmpeg templates. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | SaveFfmpegTemplateRequest |
| `DELETE /api/v2/node/ffmpeg-templates/{templateName}` | Delete node / ffmpeg templates / the selected templateName. | Use it only after the user has reviewed and confirmed the affected data. | Verify saved and live state | Business API<br>`nodes.manage` | templateName (required), mediaServerId |
| `PUT /api/v2/node/ffmpeg-templates/{templateName}` | Update node / ffmpeg templates / the selected templateName. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | templateName (required), SaveFfmpegTemplateRequest |
| `GET /api/v2/node/rtp/leases` | Read node / rtp / leases. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | status, direction |
| `POST /api/v2/node/rtp/leases` | Create or run node / rtp / leases. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | RtpPortLeaseRequest |
| `POST /api/v2/node/rtp/leases/{leaseId}/release` | Create or run node / rtp / leases / the selected leaseId / release. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | leaseId (required), RtpPortReleaseRequest |
| `POST /api/v2/node/rtp/ports/{port}/release` | Create or run node / rtp / ports / the selected port / release. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | port (required), direction, RtpPortReleaseRequest |
| `GET /api/v2/node/zlm/config` | Read node / zlm / config. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | No business input |
| `POST /api/v2/node/zlm/config/apply` | Create or run node / zlm / config / apply. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | No business input |
| `POST /api/v2/node/zlm/config/plan` | Create or run node / zlm / config / plan. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | No business input |
| `GET /api/v2/node/zlm/config/raw` | Read node / zlm / config / raw. | Load, refresh or search | Check data and status | Business API<br>`system.config.raw.manage` | No business input |
| `PUT /api/v2/node/zlm/config/raw` | Update node / zlm / config / raw. | Submit changes | Verify saved and live state | Business API<br>`system.config.raw.manage` | ZlmRawConfigurationApplyRequest |
| `POST /api/v2/node/zlm/config/raw/plan` | Create or run node / zlm / config / raw / plan. | Submit changes | Verify saved and live state | Business API<br>`system.config.raw.manage` | ZlmRawConfigurationPlanRequest |
| `GET /api/v2/node/zlm/core-settings` | Read node / zlm / core settings. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | No business input |
| `PUT /api/v2/node/zlm/core-settings` | Update node / zlm / core settings. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | SaveZlmCoreSettingsRequest |
| `GET /api/v2/node/zlm/process` | Read node / zlm / process. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | No business input |
| `POST /api/v2/node/zlm/process/reload` | Create or run node / zlm / process / reload. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | No business input |
| `POST /api/v2/node/zlm/process/restart` | Create or run node / zlm / process / restart. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | No business input |
| `POST /api/v2/node/zlm/process/start` | Create or run node / zlm / process / start. | Submit changes | An HTTP success means accepted; poll or subscribe until the resource reaches a final state. | Business API<br>`nodes.manage` | No business input |
| `POST /api/v2/node/zlm/process/stop` | Create or run node / zlm / process / stop. | Submit changes | An HTTP success means accepted; poll or subscribe until the resource reaches a final state. | Business API<br>`nodes.manage` | No business input |
| `GET /api/v2/nodes` | Read nodes. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | clusterId |
| `POST /api/v2/nodes/{nodeId}/commands` | Create or run nodes / the selected nodeId / commands. | Submit changes | An HTTP success means accepted; poll or subscribe until the resource reaches a final state. | Business API<br>`nodes.manage` | nodeId (required), clusterId, CreateNodeCommandRequest |
| `POST /api/v2/nodes/self/heartbeat` | Create or run nodes / self / heartbeat. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | firstPost |

## MediaServer 适配

| Endpoint | Plain meaning | When to use it | How to confirm | Audience / permission | Main input |
|---|---|---|---|---|---|
| `GET /api/v2/zlm/nodes` | Read zlm / nodes. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | No business input |
| `GET /api/v2/zlm/nodes/{nodeId}/apis` | Read zlm / nodes / the selected nodeId / apis. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | nodeId (required) |
| `GET /api/v2/zlm/nodes/{nodeId}/capabilities` | Read zlm / nodes / the selected nodeId / capabilities. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | nodeId (required) |
| `GET /api/v2/zlm/nodes/{nodeId}/recording-status` | Read zlm / nodes / the selected nodeId / recording status. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | nodeId (required), vhost, app, stream, type |
| `GET /api/v2/zlm/nodes/{nodeId}/rtp-servers` | Read zlm / nodes / the selected nodeId / rtp servers. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | nodeId (required) |
| `POST /api/v2/zlm/nodes/{nodeId}/rtp-servers` | Create or run zlm / nodes / the selected nodeId / rtp servers. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | nodeId (required), OpenManagedRtpServerRequest |
| `POST /api/v2/zlm/nodes/{nodeId}/rtp-servers/{streamId}/close` | Create or run zlm / nodes / the selected nodeId / rtp servers / the selected streamId / close. | Submit changes | Verify saved and live state | Business API<br>`nodes.manage` | nodeId (required), streamId (required), CloseManagedRtpServerRequest |
| `GET /api/v2/zlm/nodes/{nodeId}/version` | Read zlm / nodes / the selected nodeId / version. | Load, refresh or search | Check data and status | Business API<br>`nodes.view` | nodeId (required) |
| `GET /api/v2/zlm/webhook-inbox` | Read zlm / webhook inbox. | Load, refresh or search | Check data and status | Business API<br>`system.logs.view` | page, pageSize, hookName, mediaServerId, status, businessStatus |

## AI 能力

| Endpoint | Plain meaning | When to use it | How to confirm | Audience / permission | Main input |
|---|---|---|---|---|---|
| `GET /api/v2/ai/configuration` | Read ai / configuration. | Load, refresh or search | Check data and status | Business API<br>`system.config.view` | nodeId, baseRevision |
| `PUT /api/v2/ai/configuration` | Update ai / configuration. | Submit changes | Check the saved revision, review the plan and apply it. | Business API<br>`system.config.manage` | AiSaveConfigurationRequest |
| `POST /api/v2/ai/configuration/apply` | Create or run ai / configuration / apply. | Submit changes | Verify the applied revision, then check source availability, model and actual frame rate. | Business API<br>`system.config.manage` | AiApplyConfigurationRequest |
| `GET /api/v2/ai/configuration/history` | Read ai / configuration / history. | Load, refresh or search | Check data and status | Business API<br>`system.config.view` | nodeId |
| `GET /api/v2/ai/configuration/plan` | Read ai / configuration / plan. | Load, refresh or search | Check data and status | Business API<br>`system.config.view` | nodeId |
| `POST /api/v2/ai/configuration/rollback` | Create or run ai / configuration / rollback. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | AiRollbackConfigurationRequest |
| `GET /api/v2/ai/models` | Read ai / models. | Load, refresh or search | Check data and status | Business API<br>`system.config.view` | No business input |
| `POST /api/v2/ai/models/{modelId}/infer` | Create or run ai / models / the selected modelId / infer. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | modelId (required), AiInferenceImageRequest |
| `GET /api/v2/ai/models/context` | Read ai / models / context. | Load, refresh or search | Check data and status | Business API<br>`system.config.view` | No business input |
| `POST /api/v2/ai/models/import` | Create or run ai / models / import. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | AiModelImportForm |
| `POST /api/v2/ai/models/probe` | Create or run ai / models / probe. | Submit changes | Verify saved and live state | Business API<br>`system.config.manage` | AiProbeModelRequest |
| `GET /api/v2/ai/resources` | Read ai / resources. | Load, refresh or search | Check data and status | Business API<br>`system.config.view` | nodeId |
| `GET /api/v2/ai/results` | Read ai / results. | Load, refresh or search | Check data and status | Business API<br>`streams.play` | No business input |
| `GET /api/v2/ai/rules/status` | Read ai / rules / status. | Load, refresh or search | Check data and status | Business API<br>`streams.play` | No business input |
| `GET /api/v2/ai/runtime` | Read ai / runtime. | Load, refresh or search | Check data and status | Business API<br>`system.config.view` | No business input |

## Other APIs

| Endpoint | Plain meaning | When to use it | How to confirm | Audience / permission | Main input |
|---|---|---|---|---|---|
| `GET /api/v2/display-wall/programs` | Read display wall / programs. | Load, refresh or search | Check data and status | Business API<br>`display-wall.view` | No business input |
| `POST /api/v2/display-wall/programs` | Create or run display wall / programs. | Submit changes | Verify saved and live state | Business API<br>`display-wall.manage` | SaveDisplayWallProgramRequest |
| `DELETE /api/v2/display-wall/programs/{id}` | Delete display wall / programs / the selected id. | Use it only after the user has reviewed and confirmed the affected data. | Verify saved and live state | Business API<br>`display-wall.manage` | id (required) |
| `GET /api/v2/display-wall/programs/{id}` | Read display wall / programs / the selected id. | Load, refresh or search | Check data and status | Business API<br>`display-wall.view` | id (required) |
| `PUT /api/v2/display-wall/programs/{id}` | Update display wall / programs / the selected id. | Submit changes | Verify saved and live state | Business API<br>`display-wall.manage` | id (required), SaveDisplayWallProgramRequest |
| `GET /api/v2/display-wall/runtime` | Read display wall / runtime. | Load, refresh or search | Check data and status | Business API<br>`display-wall.view` | No business input |
| `POST /api/v2/display-wall/runtime/start` | Create or run display wall / runtime / start. | Submit changes | An HTTP success means accepted; poll or subscribe until the resource reaches a final state. | Business API<br>`display-wall.manage` | StartDisplayWallProgramRequest |
| `POST /api/v2/display-wall/runtime/stop` | Create or run display wall / runtime / stop. | Submit changes | An HTTP success means accepted; poll or subscribe until the resource reaches a final state. | Business API<br>`display-wall.manage` | No business input |

## Fields and examples

This page keeps business purpose readable. When coding, use the OpenAPI and Postman assets shipped with the deployed version for request bodies, response bodies, enums, file types, and examples. Do not use a newer website contract against an older service.
