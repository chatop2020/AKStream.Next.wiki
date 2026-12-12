# Find moments in recordings with an image or text

Recording semantic search is a separately licensed advanced module. **Recording Center → Image and text search** accepts a Chinese description or reference image and returns moments in retained source recordings. The node needs a working image and text encoder for the same model space and an available vector service. A detected accelerator alone does not mean the model has passed a real inference check.

## Enable the module and select channels

1. Confirm the Recording AI Search entitlement in the license center.
2. Enable the module under **System management → AI configuration → Recording semantic search**. Select models in rules and CPU/GPU/NPU resources in their compute policies. Service settings no longer expose a second global device selector; runtime shows the actual backend.
3. Create a rule, select sources, its model and target rate, then save, check and apply. Recording is not required for live inference. Configure a recording schedule when playable results are needed. Channel configuration no longer contains a participation checkbox.
4. Check the module status for the model, Qdrant, active sampling streams, and coverage. `Unverified` coverage means that results may omit recordings.

Inference uses **current live frames from the Broker**, independently of recording state. It does not read newly finalized MP4 files. An online source continues inference while recording is paused. Frames captured during recording can be associated with playable files; without recording, only runtime statistics are updated and no unbindable vector backlog is accumulated. Resuming recording associates new frames, without backfilling the gap. Reading recording files requires explicit manual recovery. Deleting a recording removes its associated historical results.

## Search and play a match

Enter a description such as “a person wearing a yellow coat enters the doorway,” or upload a reference image. Optionally filter participating channels and time, then search. Each result identifies the device, channel, source file, time, and similarity. The result list prepares video previews gradually; opening one result seeks to the matched time in a playback dialog.

Similarity is a model ranking, not proof that the described object is present. Play the source recording to verify it. Deleted files, unavailable nodes, and insufficient playback permission can make a result unplayable.

Image mode accepts one JPG/PNG reference image up to 5 MiB by choosing a file or dropping it into the search panel. It displays a thumbnail, filename and dimensions, with replace and remove controls. Click the reference thumbnail to view the full image in an enlarged dialog; use Escape, Close or the backdrop to return. Search is also available under **Assets → Current channel → Recordings**. It initially selects the current channel; operators can change to another participating channel or all participating channels. Result cards emphasize time and similarity, with device, stream and node identifiers under source details. Completed hit previews retain static thumbnails; opening or closing recording playback does not seek those thumbnails again.

The Qdrant storage input in Recording AI Search settings displays the current path. Its directory picker browses the server filesystem and can create and validate an empty directory. Applying a change migrates existing vectors with a brief search interruption and retains the old directory. Unknown nonempty targets and paths overlapping the source are rejected before application.

## Configure search during first installation

Select **Recording semantic search** in the first-run feature step. This also enables recording and managed MediaServer. Choose a model and inference backend, then activate a valid module license and select participating channels after installation.

| Model | Paired image/text space | Selection guidance |
|---|---|---|
| Chinese-CLIP RN50 | `chinese-clip-rn50-official-v1` | Validate Chinese descriptions, similarity and throughput with local samples |
| Chinese-CLIP ViT-B/16 | `chinese-clip-vit-b-16-official-v1` | Chinese image/text matching with a verified loading and runtime budget |
| SigLIP2 Base 224 | `siglip2-base-224-official-v1` | Separate model space; validate the query language and local samples |

Queries only use vectors from the selected model space. A new space returns empty results until indexing creates matching vectors; switching back can use retained valid indexes. Offline packages include paired encoders and tokenizer assets, without sending frames to an external model service.

In **Storage and security**, an empty Qdrant directory uses `RecordingSearch/Qdrant/storage` under the first recording root. Use the server directory picker to choose another path. In Docker, select a persistent mounted directory so container recreation retains vectors.

## Choose a backend for the node

Each rule uses the resources permitted by its compute policy. Linux NVIDIA uses CUDA, Intel GPUs use OpenVINO, RK uses RKNN, Apple Silicon uses CoreML, and CPU runs only when permitted. Policy device changes trigger backend reselection. Legacy global backend, GPU and core pins do not override rule policies; automatic dependency preparation also follows the model policy. Hardware visibility, model loading and full business acceptance remain separate checks.

CUDA Docker deployments need explicitly mapped GPUs and NVIDIA driver interfaces; Intel GPU containers need `/dev/dri`. Compute libraries are delivered inside the image. Mounting host compute libraries does not verify offline dependency closure. Actual multi-GPU/NPU concurrency remains bounded by node resource budgets.

Shared host input avoids pixel transport from Broker to C# and extra managed arrays. CUDA mapped host input and Intel RemoteTensor have their own device boundaries. Decoding, layout conversion and output readback still perform memory operations; these paths do not establish copy-free end-to-end processing. Verify the effective backend and business results on the deployed node.

## Recover missing indexes manually

Reading frames from recording files is a recovery path and is off by default. An administrator can temporarily enable **file recovery indexing**, submit specific recording file IDs, then turn the switch off. Recovery remains bound by file concurrency and node resource limits. A separate historical sweep switch is also off by default.

## Troubleshoot empty results

Confirm that the channel was actually recording and selected, that the source file still exists, and that the model and Qdrant are ready. Check capacity drops and paused recovery jobs. When the API reports `coverage: "Unverified"`, an empty result does not establish that the content is absent from every recording. See [Recording semantic search API](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--recording-search-api) for server integration.

- [Image/text model quality, performance and hardware selection](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording-search-models)


## Unified AI rule management from 189

Existing participating channels appear as an existing recording-search rule. Opening the page or saving changes does not alter execution. Applying uses the union of enabled rule sources; deleting one overlapping rule does not remove a channel retained by another. Disabling the final rule removes search participation without deleting recording files.

Create rules and select sources under AI configuration. Offline sources may be bound in advance. Save, check and apply; inference starts when a source is online and its model, entitlement and resources are ready. Recording plans and storage budgets remain independent: applying AI rules does not start recording or override storage pauses. File recovery requires an explicit action.

From 205, each rule independently selects a model and a per-source target of 0.01–60 FPS. Different models may run simultaneously with different compute policies. Each model has separate image/text contexts and an independent vector space. Select the model when searching; API requests omitting `modelPackageId` use the service default. Changing that default does not rewrite applied rules.

Recording search, YOLO and other AI tasks compete through the same node CPU/GPU/NPU scheduler. Versions 192–193 apply a policy total-FPS ceiling. From 194, the fixed ceiling applies only in manual mode; automatic balancing is the default. Increased resource waiting, processing cost or memory pressure lowers effective sampling; it gradually recovers without rewriting the target. Work in flight is bounded, rather than accumulating old images. Video analysis captures a fresh frame after resources and model initialization are ready.

Rules sharing a channel and model reuse inference at the highest target. Rules for the same model must share a compute policy; different models may use different policies. Runtime reports each model separately. Compute or memory pressure lowers effective rates, waits or drops expired work rather than queuing stale images. Target changes preserve existing vectors and do not rebuild history. Manual recovery retains its submitted model and sampling rate.

From 193, unused duplicate search policies are removed, retaining the referenced policy or the one with configured resources. Active and disabled rule references and policy settings remain. Reading does not change execution; saving removes redundant entries. Policies are classified by their actual capabilities without a historical-import label. Renaming preserves the policy ID.

**Unsaved** means changes have not been submitted. **Saved, pending application** means execution is unchanged. **Applied/enabled** describes the desired state. Actual inference requires an online source, dependencies, entitlement and resources; active recording is not required. Creating a rule does not establish that a model is installed or a playable index exists.


## Older local rules awaiting source binding

From 190, rules using example streams, text-only sources, or missing actual bindings remain in a separate local list awaiting source binding. They are not submitted or executed and do not block valid rules. Open the corresponding recording-search or video-analysis page, choose Rebind, remove the old sources, and select actual channels or streams before saving and applying.

Export pending configurations for safekeeping or explicitly remove the local copy. This does not delete or replace an existing saved server rule. Matching names do not establish a source identity. Server validation errors identify the affected rule name and ID; correct that rule instead of clearing all browser data or weakening source validation.

## Automatic balancing from 194

In **AI capabilities → Compute resources and scheduling**, automatic balancing is enabled by default. Only online, executable search sources and other AI rules participate; from 205, recording is not required for search inference. Offline sources reserve neither FPS nor concurrency share. Eligible sources rejoin automatically; targets, policy priorities and weights guide balancing under load. Selected devices, isolation and memory limits remain effective.

Automatic mode hides and does not use manual FPS/concurrency fields; disable automatic scheduling to edit them. Older values such as 1 FPS and concurrency 1 remain available for manual mode. Disable automatic scheduling, save, check and apply if a fixed ceiling is required. On a 194 node, an omitted scheduling switch defaults to automatic without changing rule targets.

A live source may use bounded processing across its allowed cores. Only new pictures are processed; repeated frame identities do not inflate inference counts. Source FPS, media processing and model speed still limit throughput. Overlapping search rules continue to reuse the highest-target channel index.

Current runtime fields are described below. A configured target is not a measured allocation; instantaneous device-utilization samples do not replace measured completion rates.


## Admission and association buffers (197+)

Configured targets remain unchanged. Current admitted FPS follows measured end-to-end processing capacity, and actual FPS reports completed work. Rules targeting 32 and 10 FPS on the same channel and model share one index using the higher 32 FPS target, rather than adding to 42 FPS. At roughly 8 FPS capacity, their shared index operates around 8 FPS; offline sources receive zero allocation.

Pending recording associations are completed vectors, usually waiting for a segment to close. A 120-second segment at roughly 8 FPS can hold about 960 such vectors without an image-inference backlog. If association buffering exceeds its controlled limit, new sampling pauses until it drains. The runtime reports admission, completion, and association backpressure separately.


From 198, admitted rates also follow recently completed throughput, with small upward probes for recovery. Rates vary with available end-to-end capacity rather than becoming a newly configured fixed FPS.

See [AI setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--ai-configuration) for field guidance, resource budgets and runtime troubleshooting, and the [HA guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) for external vector requirements.
