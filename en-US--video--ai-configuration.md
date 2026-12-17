# AI configuration: rules, models, resources and runtime

For 1.0.0.192. Open **System management → AI capabilities**. Configuration and proof of execution are different steps. See [search usage](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search) and [model installation/comparison](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording-search-models) for those workflows.

## Separate configuration from license state

Applied means the server accepted the rule. Check that the source is online and the license, model and compute resources are available before expecting inference. **Stop inference** by disabling the relevant rules and choosing Save and apply. **Remove an unfinished draft** by deleting only its local entry. Export unsaved edits first. Avoid clearing all site data.

An unlicensed search notice in HA retains the configuration and rules but pauses queries and indexing. Check the [license details](https://github.com/chatop2020/AKStream.Next/wiki/en-US--licensing--offline) if search is needed. For a failed read-only probe, check the [pgvector guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--pgvector).


## Configure the first recording-search rule

1. Confirm the recording-search entitlement.
2. Prepare the selected image/text model, tokenizer assets and runtime. Discovering a GPU/NPU does not prove both encoders work.
3. Assign permitted CPU/GPU/NPU resources in Compute resources and scheduling. Start with automatic balancing and a reasonable memory budget.
4. Create a recording-search rule with a name and actual registered channel/session sources. Offline sources may be bound in advance.
5. Select the model and per-source target FPS independently for the rule. Start low, prove search/playback, then increase demand.
6. Select **Save and apply** to save, validate and activate in one action. The editor closes on success. **Save only** stores the draft without changing execution.
7. Inspect participating sources, target/scheduled/actual rates, backend and last inference time, then perform a real query.

Recordings are required for replayable search results, **not for live inference admission**. Online non-recording sources can still infer; their frames do not accumulate as pending recording vectors. Recording recovery associates new frames rather than fills the stopped interval. MP4 files are used only for explicit manual recovery.

## Rule fields and shared work

| Field/case | Meaning |
| --- | --- |
| Rule name | Operator label, not proof of identical identity or source |
| Sources | Actual channel/session binding; sample names or hand-entered pull text are not valid bindings |
| Model | Independent per rule; multiple models can run in separate vector spaces |
| Per-source target FPS | Recording search accepts 0.01–60; desired frequency, not guaranteed throughput or camera/recording frame rate |
| Resource policy | Permitted execution resources and scheduling; overlapping same-model search rules use one policy |
| Enabled | Becomes a runtime target after save/apply; disabling does not delete original video |
| Default query model | Used when a query omits model selection; does not override applied rule models |
| Similarity and Top N | Query defaults, adjustable per search; similarity is not a detection probability |

Two rules for the same camera and model at 32 and 10 FPS share a highest target of 32, rather than perform 42 duplicate inferences. Distinct cameras or models create separate work competing globally. A 25-FPS camera cannot supply 32 distinct real frames every second.

Model vectors, dimensions and similarity spaces are incompatible across models. An empty newly selected space is not a reason to mix old vectors into it.

## Resource settings

| Setting | Purpose |
| --- | --- |
| Allowed devices | Explicit CPU/GPU/NPU selection; excluded devices are not silently borrowed |
| Automatic global balancing | Shares feedback across recording search, video analysis and other executable AI work |
| Shared/exclusive allocation | Governs sharing; handover waits for safe completion rather than kills a native inference |
| Priority and scheduling weight | Influence execution opportunities, not physical performance |
| Memory/VRAM budget | Model/concurrency and pressure limits; memory accounting differs by hardware |
| Max concurrency and total policy FPS | Manual-mode aggregate budget, not a per-rule target; automatic mode does not impose legacy 1-FPS/single-concurrency caps |
| Idle borrowing | Uses permitted idle capacity and returns it after current inference completes |

Start with automatic mode and prepared devices. In manual mode, budget the aggregate work: a total policy limit of 1 does not mean 1 FPS for every channel.

Offline, disabled and dependency-blocked sources consume no actual execution allocation. Returning sources rejoin automatically. Under pressure, effective sampling decreases or expired opportunities are skipped; the configured target remains unchanged and can recover gradually. Work reads the latest available frame instead of queuing stale images.

## Read target, scheduled and actual rates

| Metric | Interpretation |
| --- | --- |
| Target FPS | Requested rate, with highest-target sharing for same-model overlapping channels |
| Scheduled FPS | What global resources, measured throughput and dependencies currently admit |
| Actual inference rate | Completed work during the statistics window |
| Waiting for inference | Requests awaiting execution resources |
| Inference in progress | A snapshot of active requests; often zero with sparse sampling |
| Pending recording association | Already inferred vectors typically awaiting segment closure, not uninferred pictures |
| Last inference/encoding time | Evidence that work continues despite low instantaneous utilization |
| Actual backend/resources | Confirm what really runs, not merely what was discovered |

If capacity is about 8 FPS and demand is 32, admission should follow measured capacity rather than accumulate old images. Pending vectors may rise within a segment window: 8 FPS over 120 seconds can create hundreds of inferred frames awaiting closure. They should advance after sealing. Growth across multiple windows requires inspecting recording closure, association, vector/database dependencies and backpressure, rather than increasing inference limits blindly.

Overall NPU utilization may average several cores. One busy core and idle siblings do not prove the entire pipeline has spare capacity. Capture, decode, preprocessing, inference, persistence and vector service can each limit throughput. RGA/RKVDEC are media accelerators, not NPU inference utilization.

## Online source but no execution

Check actual binding and fresh frames, saved versus active revisions, rule Enabled, both model encoders, entitlement, permitted devices, memory/backend errors and any dependency/capacity/association pause. For replayable results also verify that recording existed at the time, remains readable and uses the queried model space.

Stopped recording does not require stopped live inference. Conversely, inference does not imply recorded video is available.

## Manual recovery

Use explicit historical-file recovery only for the intended files, model and sampling frequency. Track durable task progress and close the recovery feature when appropriate. A new rule does not sweep all recordings automatically. S3 input uses platform storage locators; local-only input still needs its source member.

## Hardware acceptance boundaries

CUDA, RKNN, OpenVINO, CoreML, DirectML and CPU availability depend on OS, driver, matching runtime, both model encoders and allowed resources. Code presence, device discovery or a single probe is not full model/concurrency/business acceptance.

On each real target, test image encoding, text queries, sustained inference, hit playback, throughput and memory. Historical benchmarks on other hardware are not current acceptance. Unprepared or unlicensed analysis/training/continuous-output capabilities are not runnable merely because an entry is visible.

HA search can use member-local indexes without migration or an external HA vector service shared by all members. Prepare models on every candidate. [HA prerequisites](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer#6-prepare-recording-and-search-dependencies)


## Saving and applying rules

Choose **Save and apply** to persist, validate and activate in one action. A successful rule editor closes and shows visible feedback. **Save only** stores the draft without changing execution. Validation failure clearly distinguishes a saved draft from an unchanged active configuration. Buttons show progress and prevent duplicate requests; errors remain in the fixed dialog footer.

Unchanged content can synchronize to a newer server revision automatically. A real content conflict preserves the open editor input. Load the latest configuration, review the retained rule and save again; export other unsaved local edits before reloading. A timeout leaves the result unconfirmed and must not be treated as success.

Unfinished local drafts have no real source binding and do not execute. Continue editing or remove them. Untouched legacy examples are cleared automatically, while customized drafts remain recoverable. Diagnostic revision numbers are available under configuration details.

## Check inference after disabling a rule

1. Disable the rule, save and apply it, verify the applied state and check other enabled rules for the same source.
2. Refresh runtime data. Compare target, scheduled and actual FPS with active inference requests. A loaded model can be idle. If only pending vectors remain, watch segment finalization and cleanup.
3. For high CPU, measure the application, vector worker, database and MediaServer separately. Correlate query traffic, manual repair, transfers and scans. The process with `--local-vector-host` provides the lightweight local index. Existing indexes can still serve searches after live inference stops.
