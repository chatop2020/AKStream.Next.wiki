# Find moments in recordings with an image or text

Recording semantic search is a separately licensed advanced module. **Recording Center → Image and text search** accepts a Chinese description or reference image and returns moments in retained source recordings. The node needs a working image and text encoder for the same model space and an available vector service. A detected accelerator alone does not mean the model has passed a real inference check.

> Unlicensed recording search pauses search and indexing on HA members and keeps existing settings. Check [Runtime overview](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) for the optional feature warning. Testing vector connectivity during setup does not grant feature access.

For first setup, use the [vector database checklist](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--pgvector) to choose a shared or separate database and verify the extension. If pgvector is installed on the server, check `current_database()` and `pg_extension` in that database before reinstalling anything.


## Enable the module and select channels

1. Confirm the Recording AI Search entitlement in the license center.
2. Enable the module under **System management → AI configuration → Recording semantic search**. Select models in rules and CPU/GPU/NPU resources in their compute policies. Service settings no longer expose a second global device selector; runtime shows the actual backend.
3. Create a rule, select sources, its model and target rate, then choose **Save and apply**. Recording is not required for live inference. Configure a recording schedule when playable results are needed. Channel configuration no longer contains a participation checkbox.
4. Check the module status for the model, selected vector service, active sampling streams, and coverage. `Unverified` coverage means that results may omit recordings.

Inference uses **current live frames from the Broker**, independently of recording state. It does not read newly finalized MP4 files. An online source continues inference while recording is paused. Frames captured during recording can be associated with playable files; without recording, only runtime statistics are updated and no unbindable vector backlog is accumulated. Resuming recording associates new frames, without backfilling the gap. Reading recording files requires explicit manual recovery. Deleting a recording removes its associated historical results.

## Search and play a match

Enter a description such as “a person wearing a yellow coat enters the doorway,” or upload a reference image. Optionally filter participating channels and time, then search. Each result identifies the device, channel, source file, time, and similarity. The result list prepares video previews gradually; opening one result seeks to the matched time in a playback dialog.

Similarity is a model ranking, not proof that the described object is present. Play the source recording to verify it. Deleted files, unavailable nodes, and insufficient playback permission can make a result unplayable.

Image mode accepts one JPG/PNG reference image up to 5 MiB by choosing a file or dropping it into the search panel. It displays a thumbnail, filename and dimensions, with replace and remove controls. Click the reference thumbnail to view the full image in an enlarged dialog; use Escape, Close or the backdrop to return. Search is also available under **Assets → Current channel → Recordings**. It initially selects the current channel; operators can change to another participating channel or all participating channels. Result cards emphasize time and similarity, with device, stream and node identifiers under source details. Completed hit previews retain static thumbnails; opening or closing recording playback does not seek those thumbnails again.

Only in ManagedLocal mode, the Qdrant storage input in Recording AI Search settings displays the current path. Its directory picker browses the server filesystem and can create and validate an empty directory. Applying a change migrates existing vectors with a brief search interruption and retains the old directory. Unknown nonempty targets and paths overlapping the source are rejected before application.

## Configure search during first installation

Select **Recording semantic search** in the first-run feature step. This also enables recording and managed MediaServer. Choose a model and inference backend, then activate a valid module license and select participating channels after installation.

| Model | Paired image/text space | Selection guidance |
|---|---|---|
| Chinese-CLIP RN50 | `chinese-clip-rn50-official-v1` | Validate Chinese descriptions, similarity and throughput with local samples |
| Chinese-CLIP ViT-B/16 | `chinese-clip-vit-b-16-official-v1` | Chinese image/text matching with a verified loading and runtime budget |
| SigLIP2 Base 224 | `siglip2-base-224-official-v1` | Separate model space; validate the query language and local samples |

Queries only use vectors from the selected model space. A new space returns empty results until indexing creates matching vectors; switching back can use retained valid indexes. Offline packages include paired encoders and tokenizer assets, without sending frames to an external model service.

For ManagedLocal only, an empty Qdrant directory in **Storage and security** uses `RecordingSearch/Qdrant/storage` under the first recording root. Use the server directory picker to choose another path. In Docker, select a persistent mounted directory so container recreation retains vectors.

## Choose a backend for the node

Each rule uses the resources permitted by its compute policy. Linux NVIDIA uses CUDA, Intel GPUs use OpenVINO, RK uses RKNN, Apple Silicon uses CoreML, and CPU runs only when permitted. Policy device changes trigger backend reselection. Legacy global backend, GPU and core pins do not override rule policies; automatic dependency preparation also follows the model policy. Hardware visibility, model loading and full business acceptance remain separate checks.

CUDA Docker deployments need explicitly mapped GPUs and NVIDIA driver interfaces; Intel GPU containers need `/dev/dri`. Compute libraries are delivered inside the image. Mounting host compute libraries does not verify offline dependency closure. Actual multi-GPU/NPU concurrency remains bounded by node resource budgets.

Shared host input avoids pixel transport from Broker to C# and extra managed arrays. CUDA mapped host input and Intel RemoteTensor have their own device boundaries. Decoding, layout conversion and output readback still perform memory operations; these paths do not establish copy-free end-to-end processing. Verify the effective backend and business results on the deployed node.

## Recover missing indexes manually

Reading frames from recording files is a recovery path and is off by default. An administrator can temporarily enable **file recovery indexing**, submit specific recording file IDs, then turn the switch off. Recovery remains bound by file concurrency and node resource limits. A separate historical sweep switch is also off by default.

## Troubleshoot empty results

Confirm that the channel was actually recording and selected, that the source file still exists, and that the model and selected vector service are ready. Check capacity drops and paused recovery jobs. When the API reports `coverage: "Unverified"`, an empty result does not establish that the content is absent from every recording. See [Recording semantic search API](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--recording-search-api) for server integration.

- [Image/text model quality, performance and hardware selection](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording-search-models)


## Unified AI rule management

Existing participating channels appear as an existing recording-search rule. Opening the page or saving changes does not alter execution. Applying uses the union of enabled rule sources; deleting one overlapping rule does not remove a channel retained by another. Disabling the final rule removes search participation without deleting recording files.

Create rules and select sources under AI configuration. Offline sources may be bound in advance. Save, check and apply; inference starts when a source is online and its model, entitlement and resources are ready. Recording plans and storage budgets remain independent: applying AI rules does not start recording or override storage pauses. File recovery requires an explicit action.

Each rule independently selects a model and a per-source target of 0.01–60 FPS. Different models may run simultaneously with different compute policies. Each model has separate image/text contexts and an independent vector space. Select the model when searching; API requests omitting `modelPackageId` use the service default. Changing that default does not rewrite applied rules.

Recording search, YOLO and other AI tasks compete through the same node CPU/GPU/NPU scheduler. Automatic balancing is the default. The fixed total-FPS ceiling applies only in manual mode. Increased resource waiting, processing cost or memory pressure lowers effective sampling; it gradually recovers without rewriting the target. Work in flight is bounded, rather than accumulating old images. Video analysis captures a fresh frame after resources and model initialization are ready.

Rules sharing a channel and model reuse inference at the highest target. Rules for the same model must share a compute policy; different models may use different policies. Runtime reports each model separately. Compute or memory pressure lowers effective rates, waits or drops expired work rather than queuing stale images. Target changes preserve existing vectors and do not rebuild history. Manual recovery retains its submitted model and sampling rate.

Unused duplicate search policies are removed, retaining the referenced policy or the one with configured resources. Active and disabled rule references and policy settings remain. Reading does not change execution; saving removes redundant entries. Policies are classified by their actual capabilities without a historical-import label. Renaming preserves the policy ID.

**Unsaved** means changes have not been submitted. **Saved, pending application** means execution is unchanged. **Applied/enabled** describes the desired state. Actual inference requires an online source, dependencies, entitlement and resources; active recording is not required. Creating a rule does not establish that a model is installed or a playable index exists.


## Older local rules awaiting source binding

Rules using example streams, text-only sources, or missing actual bindings remain in a separate local list awaiting source binding. They are not submitted or executed and do not block valid rules. Open the corresponding recording-search or video-analysis page, choose Rebind, remove the old sources, and select actual channels or streams before saving and applying.

Export pending configurations for safekeeping or explicitly remove the local copy. This does not delete or replace an existing saved server rule. Matching names do not establish a source identity. Server validation errors identify the affected rule name and ID; correct that rule instead of clearing all browser data or weakening source validation.

## Automatic balancing

In **AI capabilities → Compute resources and scheduling**, automatic balancing is enabled by default. Only online, executable search sources and other AI rules participate; recording is not required for search inference. Offline sources reserve neither FPS nor concurrency share. Eligible sources rejoin automatically; targets, policy priorities and weights guide balancing under load. Selected devices, isolation and memory limits remain effective.

Automatic mode hides and does not use manual FPS/concurrency fields; disable automatic scheduling to edit them. Older values such as 1 FPS and concurrency 1 remain available for manual mode. Disable automatic scheduling, save, check and apply if a fixed ceiling is required. An omitted scheduling switch defaults to automatic without changing rule targets.

A live source may use bounded processing across its allowed cores. Only new pictures are processed; repeated frame identities do not inflate inference counts. Source FPS, media processing and model speed still limit throughput. Overlapping search rules continue to reuse the highest-target channel index.

Current runtime fields are described below. A configured target is not a measured allocation; instantaneous device-utilization samples do not replace measured completion rates.


## Admission and association buffers

Configured targets remain unchanged. Current admitted FPS follows measured end-to-end processing capacity, and actual FPS reports completed work. Rules targeting 32 and 10 FPS on the same channel and model share one index using the higher 32 FPS target, rather than adding to 42 FPS. At roughly 8 FPS capacity, their shared index operates around 8 FPS; offline sources receive zero allocation.

Pending recording associations are completed vectors, usually waiting for a segment to close. A 120-second segment at roughly 8 FPS can hold about 960 such vectors without an image-inference backlog. If association buffering exceeds its controlled limit, new sampling pauses until it drains. The runtime reports admission, completion, and association backpressure separately.


Admitted rates also follow recently completed throughput, with small upward probes for recovery. Rates vary with available end-to-end capacity rather than becoming a newly configured fixed FPS.

See [AI setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--ai-configuration) for field guidance, resource budgets and runtime troubleshooting, and the [HA guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) for external vector requirements.

## Vector storage and HA choices

Open System management → AI capabilities → Recording search → Model and service settings. Preview and save the deployment mode, then perform the controlled restart requested by the page.

| Mode | Data and memory | Application failover |
| --- | --- | --- |
| LocalDisk | Member-local disk data and metadata, independent low-memory process; runtime shows actual RSS and a 200 MB target budget | No local-index migration; the new primary uses its own index |
| ManagedLocal | Local Qdrant disk data; indexes and caches may still require substantial RAM | No local-index migration |
| External | Qdrant HTTPS or a writable PostgreSQL + pgvector service; no local vector process | Identical endpoint, credentials and collection prefix let every member reuse the same index |

Existing installations never silently switch to an empty index. Choosing LocalDisk keeps the managed Qdrant serving while current model collections are copied in batches, read back and checked, including metadata and vectors. Concurrent inserts and deletes are mirrored. Runtime displays total, copied and verified points. Only successful verification switches traffic and stops local Qdrant; failure keeps the old service available and retries. The original directory remains, but receives no further writes after cutover and is a retained copy from that time. Do not remove active or migrating data directories.

An empty lightweight directory setting creates a member-specific directory beside the existing search data volume. A custom directory must be an empty absolute server path and cannot contain, or be contained by, the Qdrant directory. Later directory changes copy and verify the latest lightweight index and retain its former directory; they do not revert to an old Qdrant copy. LocalVectorPort defaults to loopback TCP 16334; give each same-host member a distinct port and avoid ManagedLocalPort (Qdrant, default 16333). Low-memory disk queries trade RAM for latency; validate with the expected data size and hardware.

External mode does not copy local vectors automatically. Operators must import existing model collections and verify historical searches first. Use the REST root endpoint, never an S3 URL, dashboard path or gRPC port. An empty API Key preserves the saved value; explicit clear removes it. Offline previews exclude the key. Models retain separate collections and dimensions. The choice does not change Broker live frames, global AI scheduling or recording storage policies.

For high CPU, compare actual inference rate, pending bindings, backpressure, memory and logs. The system reduces idle polling when every source is paused and batches recording-binding reads. It does not tune database services. After an OOM, inspect total host memory and other services rather than treating a database crash-recovery spike as continuous load.

## Configure PostgreSQL + pgvector

This release has been validated with PostgreSQL 17 and pgvector 0.8.1. The vector service is independent of the business database type. The database team owns PostgreSQL installation, replication, promotion, backups and extension installation. AKStream.Next maintains only its application vector tables and indexes.

1. Choose a target database with the database team. It can also hold application data. Use a separate database for independent retention. Obtain an application account, writable HA endpoint or candidate list, and TLS CA. Have the database team prepare the extension and schema in the **vector database**; the example role below must already exist:

   ```sql
   CREATE EXTENSION IF NOT EXISTS vector;
   CREATE SCHEMA IF NOT EXISTS akstream_vectors AUTHORIZATION ak_vector_app;
   GRANT USAGE, CREATE ON SCHEMA akstream_vectors TO ak_vector_app;
   ```

   After restoring or importing tables, also verify SELECT, INSERT, UPDATE and DELETE permissions on the application's vector tables. Use an application account, not a database superuser. The application does not create databases or install extensions.
2. Open **System management → AI capabilities → Recording search → Model and service settings**. Choose the external shared vector deployment and **PostgreSQL + pgvector**.
3. Enter host, port, database, username, password and transport separately. During setup, importing step 3 PostgreSQL settings leaves schema and index mode untouched. TLS is the default. Advanced mode accepts a complete connection string. The example below omits credentials.

   ```text
   Host=vector-ha.example.com;Port=5432;Database=ak_vectors;Username=ak_vector_app;SSL Mode=Require;Trust Server Certificate=false
   ```

   Use `Root Certificate` to specify a private CA file on the member. On a trusted isolated network you may explicitly select `SSL Mode=Disable` only when every candidate is loopback or an IPv4 address in `10.0.0.0/8`, `172.16.0.0/12` or `192.168.0.0/16`. This leaves the server unauthenticated and traffic exposed to inspection or modification. Public addresses and non-loopback hostnames require certificate-verified TLS. Never share credentials.
4. A candidate list can use Host=pg-a.example.com:5432,pg-b.example.com:5432 with Target Session Attributes=primary or read-write. The application checks for a writable primary, skips read-only standbys and never promotes a server. Probes have bounded timeouts and failed candidates are reconsidered; an operator-managed stable proxy endpoint is also supported.
5. Enter the prepared schema, for example akstream_vectors. Every member of one business group uses the same vector database, schema and collection prefix, while retaining independent application/media identities and hardware mapping. With application HA enabled, save shared vector settings on the current primary; a takeover restores the group's settings.
6. Choose exact search or HNSW. Exact search filters tenant, channel and time before cosine ranking. HNSW prepares an approximate model index and falls back to exact search when filtering leaves too few candidates. Building large indexes can take time; plan a maintenance window and size remote resources. PostgreSQL memory must be measured separately; the local lightweight 200 MB test is not a remote database memory guarantee.
7. Run the read-only connection test. It checks connectivity, writable role, extension and schema permissions without saving settings or creating vector spaces. It does not certify replication/failover. Then preview, save and perform the requested controlled restart. Runtime identifies PostgreSQL + pgvector as connected or unavailable.
8. Select the saved connection to keep server-side credentials. Use explicit clear only after disabling search or switching services. Offline previews and exports omit the password.


Step 3 only tests connectivity. Importing a pending database into step 8 can return `3D000`. A read-only probe cannot create it. With intelligent search off, valid settings allow installation to proceed. With external search enabled, the step 10 probe must pass before database creation. Choose the local disk index first or an existing vector database. Switch after the extension, schema and permissions are ready. A local index does not follow HA failover. Resetting the same database removes its vector data.

**Exact search** compares every vector after channel and time filtering. Start here for complete ranking. **HNSW approximate search** typically speeds up frequent queries on large collections. It can miss similar items and adds storage, memory and write costs. When too few candidates remain the search falls back to exact ranking.

Distinguish TLS handshakes, server access rules and authentication. For `28000` ask the database team to check `pg_hba.conf` against the actual source IP, account, database and encryption mode. For `28P01` check the username and password. For `3D000` check whether the database has been created, then confirm the exact name. Verify that `vector` is installed in that database and the role has `USAGE` and `CREATE` on the selected schema.

Changing from Qdrant or a local index does not automatically copy data to the external service. Retain the old index and explicitly rebuild historical recordings using manual recovery, or have operations import the data. A successful job on an old backend does not prevent a requested rebuild on a new backend; password rotation alone does not duplicate jobs. Live capture, model choices, recording playback/download and storage policies retain their existing entry points.

An application takeover reuses vectors in the same pgvector service. A database failure reconnects through the writable endpoint/candidate list. PostgreSQL replication, commit and promotion policies determine the potential loss of recent writes. Test application takeover and database failover separately rather than treating one successful connection as proof of both.


## Vector files, configurable directories and recording-binding buffers

**LocalDisk uses SQLite + SQLite-Vector 1.2.0.** Each model has an independent local database containing vectors and search metadata. Vectors are not all resident in the main service. The --local-vector-host child serves vector writes/queries/deletes, not video capture, recording or image inference. It starts with the selected local mode and may remain after reboot.

Runtime exposes the effective directory, engine/version/PID, model collections, dimensions, points, database filenames and exact bytes, including WAL/shared-memory files and an observation timestamp, refreshed about every ten seconds. SQLite files include allocated pages and may not shrink immediately after deletion. Process RSS is physical memory; file size is disk data. They measure different resources.

Use **Search model/service settings → Lightweight local vector directory** to enter an absolute server path or browse for one. Blank selects an automatic directory, displayed separately; it does not clear the index. For example use /mnt/vector-data/akstream-a, writable by that member and empty or already owned by it. Never choose the Qdrant directory or its ancestor/child. Same-host members need independent directories and loopback ports.

Preview and save the change, following the resulting controlled restart/application instructions. Existing local vectors are copied and verified before switching; the old directory remains, and failure is not reported as an empty-index success. Validate the new location and backups before removing old copies. An active .sqlite3 file can have -wal/-shm companions; copying only the main file is not a consistent live backup. Changing vector paths does not move recordings/models or switch the S3 target.

Pending binding vectors are completed Broker-frame inference results staged durably in the business database until a unique recording file closes. Online streams without recording continue inference but do not accumulate this staging. 120 seconds is not fixed: the issued duration of the active recording session takes precedence, followed by channel/default duration. Multiple sources show a duration range and expandable per-source/model details.

Each source gets a window based on measured throughput, segment duration and closure headroom, bounded together by MaxPendingVectorBytes for raw staged vectors and bounded in-flight reservations. Long segments are proactively rate-limited when their normal window exceeds the budget, preserving short-source budgets. Requested FPS remains intact, and other AI work can use released compute. A full buffer pauses only that source's new captures; existing results still bind and sampling resumes below the recovery watermark. This budget is separate from local S3 recording cache, SQLite file size and process RSS.

Live decoding and scaling are shared with [periodic snapshots](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--snapshots) and can also be configured under **System management → Global parameters** or **Runtime environment**. The AI rule action at the top does not submit acceleration settings. Preview, confirm and check the effective values at the bottom of the model and service settings card.

Live decoding/scaling controls are always visible under live-frame preprocessing. Recording-file recovery controls affect only explicit recovery. Diagnose CPU separately for the application, Frame Broker, MediaServer and vector host alongside actual FPS; NPU inference still requires CPU preprocessing, scheduling and index coordination.

File inventories require an interactive session with system.config.manage. Ordinary read-only users do not receive per-source identifiers, and long-lived API Tokens do not receive local file paths or inventories.


## Stopped AI and background index cleanup

Stopping/disabling rules should bring live inference to zero. Completed vectors may still need recording association or cleanup of retired scopes. Runtime shows cleanup batches separately and labels resident models idle. The minimum 64-row sampling window is not applied to retained results when no new sampling exists.

Cleanup performs no image inference but still reads database state and deletes index entries. Model-space discovery is deduplicated in the database, repeated invalidations within one completed batch are combined, and history processing is bounded per sweep. Discarded history is not rewritten, and large tasks share deletion capacity fairly. Large histories may require time to drain; observe batches, inference rate and process CPU rather than deleting business recordings to hide load.

For existing business databases with AutoSyncStructure disabled, administrators should use GET /api/v2/system/database-schema-audit?includeDdl=true to obtain differential application-index DDL, have database operators review it, and apply required cleanup/reconciliation indexes after backup and capacity checks. The audit is read-only. Do not enable whole-database automatic synchronization merely to add these indexes. Database services, replication and promotion remain operated separately.
