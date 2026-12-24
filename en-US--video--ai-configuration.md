# AI configuration: rules, models, resources and runtime

For 1.0.1.10. Open **System management → AI capabilities**. Configuration and proof of execution are different steps. See [search usage](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search) and [model installation/comparison](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording-search-models) for those workflows.

## Separate configuration from license state

Applied means the server accepted the rule. Check that the source is online and the license, model and compute resources are available before expecting inference. **Stop inference** by disabling the relevant rules and choosing Save and apply. **Remove an unfinished draft** by deleting only its local entry. Export unsaved edits first. Avoid clearing all site data.

An unlicensed search notice in HA retains the configuration and rules but pauses queries and indexing. Check the [license details](https://github.com/chatop2020/AKStream.Next/wiki/en-US--licensing--offline) if search is needed. For a failed read-only probe, check the [pgvector guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--pgvector).


## Shared inference runtimes

In AI capabilities → Model Center, review the runtime suggested for the server OS, process architecture and visible devices. Approve the download and restart the main service during a maintenance window before testing the GPU. Optional automatic downloads are off by default. Enabling the official download option permits shared runtime preparation even with search disabled. CPU mode does not request GPU libraries. The downloader checks the direct source first, then the official proxy, and validates the archive and each file.

- Each runtime sits beside AKStream.Next.dll. The base runtime_onnx also serves Core ML on macOS. Windows bundles runtime_directml. Linux ARM64 bundles runtime_rknn.
- On Windows or Linux x64, NVIDIA uses runtime_cuda and Intel graphics uses runtime_openvino. For offline installation, verify the matching ZIP and extract the single runtime folder beside AKStream.Next.dll. Install GPU drivers separately.
- Under the installation root, video analysis stores imported models in Data/Ai/Models/VideoAnalysis. Recording search uses Data/Ai/Models/RecordingSearch by default or its configured directory. Temporary downloads are cleaned up. Old layouts are not migrated.

## Download and start Model Lab

Go to **AI capabilities → Model center → Download Model Lab**. Extract into a writable directory and read `QUICKSTART.md`. You can train on a separate computer. The archive contains tools, instructions and download manifests. Allow at least 10 GB for the environment, plus space for data, weights and results.

1. Run `start.cmd` on Windows or `sh start.sh` on macOS and Linux from the extracted directory. The launcher creates a private Python 3.11 environment. Connect to the internet for initial setup. Set `MODELLAB_DOWNLOAD_SOURCE` to `cn` or `global` to select mirrors if necessary. If neither uv nor Conda is available, enter y to install a verified private copy of uv. Declining or a failed install shows native package commands first.
2. Keep the terminal open and visit `http://127.0.0.1:9864`. Append `--port 9865` if the port is busy. Stop training before pressing Ctrl+C. Back up workspace before upgrading. Model Lab listens on 0.0.0.0 by default. On a trusted LAN, use the printed address and the per-start password. HTTP is unencrypted. Limit access to trusted clients. For local use or SSH forwarding pass `--host 127.0.0.1`.
3. Pick a use case such as intrusion. Review its annotation examples and class order. Detection uses boxes, pose also needs keypoints and visibility. Split training and validation by camera or time. Include empty scenes prone to false positives. Check the data before choosing hardware and batch size. Try small samples on CPU, then train on available CUDA or Apple MPS devices. For multiple CUDA devices use a batch divisible by their count. Review missed labels, small objects and lighting when recall is low. Add confusing backgrounds for frequent false positives.
4. Export existing weights directly if training is unnecessary. Compile RKNN on Linux x64 or ARM64. The tool downloads and verifies the matching Toolkit2 dependencies on demand. Use a Linux conversion kit on other systems. Read `RKNN.md` and check model licenses.

Windows 11 ARM64 uses uv with x64 emulation. Mac training requires Apple silicon. Use `start.cmd --check` or `sh start.sh --check` to test training operators and ONNX execution. Windows and Linux x64 hosts detect NVIDIA automatically. Choose `MODELLAB_ACCELERATOR=cpu` for CPU packages or `cuda` for the CUDA 12.6 combination. Set `MODELLAB_WHEELS` for a local wheel directory if you already have a compatible Python and offline packages. See `QUICKSTART.md` for setup, repair and offline preparation.

## Import your own weights

Pick a file in **Model center** and name the business task. Model presets are starting points. Verify input size, color order, padding, normalization and label indices against the training and export settings.

- **ONNX** reads inputs, outputs and available labels. Distinguish raw YOLOv8 boxes from six-column post-NMS output. Other adapters include classification, heatmaps, semantic segmentation, Paddle detection and CTC. Use the original class groups or CTC dictionary without the blank at index zero. Provide the expected crop for models trained on crops.
- **RKNN** requires the matching target NPU. Check input dimensions, type and normalization. Single-output YOLOv8n and 6 or 9 Rockchip DFL outputs require different decoders.
- **PT / PTH** requires administrator setup using `pt-converter/README.md`. Only convert trusted files up to 256 MiB.
- **Action classification** accepts FP32 video `[1,T,3,H,W]` or single-person skeletons `[1,2,T,K,1]`. Match the training sample rate. Skeletons require an enabled YOLO pose rule on the same source with matching keypoints in the same order. Each complete sequence yields one observation. A stream or track interruption starts a new sequence. These rules are observation only. Single frames cannot verify actions.

Device checks measure execution capability. Use separate labeled footage to check misses and false positives per camera, particularly after quantization. For geometry, follow the stream at up to one update per second or freeze it before dragging the markers.

### Adjust settings after verification fails

In **Model center → Installed models**, find the weight and select **Adjust settings**. This works with registered ONNX and RKNN files, including ONNX converted from a trusted PT file. Only the configuration is sent.

1. Choose the actual device and give the new configuration a distinct name. Verification runs on this device only.
2. Check label order, input layout and size. Expand preprocessing and postprocessing to check color order, resizing, normalization and output format. If a six-column output is ambiguous, use the table below. Recheck the target classes when changing the business category, labels or decoder.
3. Select **Verify and save as**. If verification fails, correct the form and retry. No failed copy is created. A successful configuration appears at the top of the list and shares the original weight file. The original verification and running rules stay unchanged.
4. Select **New rule**, try positive and empty scenes, then save and apply the rule. To switch an existing rule, explicitly select the new configuration and check for duplicate alerts.

API clients can obtain the current node and original artifact from `GET /api/v2/ai/models/context`. Send `nodeId`, `artifactId`, `sha256`, `backend`, `resourceId` and a complete `manifest` to `POST /api/v2/ai/models/{modelId}/configure`. Use the original model ID in the path and a new `manifest.id`. Use the returned artifact ID for the new configuration. After a connection interruption, refresh the list before trying again.

### Choosing a six-column detection format

For `[1,N,6]` or `[N,6]`, check whether the exporter included non-maximum suppression (NMS), then check the meaning of each column. In this example, coordinates are in input pixels.

| Export | First four values | Last two values | Output format |
| --- | --- | --- | --- |
| Two-class raw YOLOv8 or YOLO11 | Center, width and height | Person probability, bus probability | `yolo-v8-raw6` |
| Single-class raw YOLOv5 | Center, width and height | Objectness, class probability | `yolo-v5-raw6` |
| After NMS | Top left and bottom right | Score, class ID | `yolo-nms` |

The application suppresses duplicate raw boxes and multiplies the two YOLOv5 scores. Enter one label per line in training order, e.g. person followed by bus in the first case. For conventional two-class `[1,6,N]` output, keep the standard YOLOv8 / YOLO11 raw decoder. If automatic RKNN verification reports an ambiguous six-column result, select the explicit export format and import again. Test a known object and an empty scene and inspect labels and box positions.

### Deploy your weights on RK3588

**Already have RKNN weights?** Select the file in Model center on the target board. Confirm the architecture and labels. For YOLOv8 or YOLO11 detection, select automatic detection on the board. Validation reads the input size and layout and distinguishes a single raw output from a 6- or 9-output DFL head with strides 8, 16 and 32. Select NMS for suppressed six-column results. Choose the output explicitly for pose, segmentation or unusual strides. Use the COCO 80 shortcut only for that exact class order. The file name only suggests a model family. Verify the device, check the resolved settings and test known scenes.

**Have ONNX or a trusted PT already converted to ONNX?** Select the business template and confirm labels, channel order, resizing and normalization. Expand the RK3588 deployment section and download the Linux conversion package. The browser packages the weights locally. Protect the archive as you would the model. Use a single FP32 NCHW image model up to 256 MiB. P01, P05 and V01 also accept standard single-class 640 × 640 PP-YOLOE graphs with scale_factor. Choose the correct camera orientation for dynamic V02 and compile each orientation separately.

Windows and macOS prepare the package. Extract everything to a writable Linux x64 or ARM64 directory with Python 3.11 installed. Run `sh convert.sh` as a regular user. The first run downloads and checks the required dependencies. Run `sh convert.sh --verify` and import **RK3588/AKStream-RK3588.zip** on the target board. Keep the source ONNX for devices supporting any incompatible operators. Use ONNX for temporal models.

### Import a custom image classifier

Classify the whole image or a detected crop. To classify multiple vehicles separately, first verify a vehicle detector, then choose it as the locator in the classification rule.

1. In Model Center select a trusted PT or PTH file. Choose the **exact training architecture** under TorchVision classification, confirm the input size (usually 224) and convert. The node needs the updated isolated converter.
2. Supported files contain a plain tensor dictionary or one under `state_dict` or `model_state_dict`. A common `module.` prefix is accepted. All keys and shapes must match the standard architecture with 2–10,000 outputs. Export ONNX from the training project for custom networks or a different head structure.
3. Verify the defaults against the training recipe. RGB, short-edge resize, center crop, division by 255, mean 0.485 / 0.456 / 0.406 and standard deviation 0.229 / 0.224 / 0.225 are suggested. Use Softmax for mutually exclusive logits. Avoid normalizing a second time for RKNN with built-in normalization.
4. Only exact matches to reviewed TorchVision DEFAULT weights receive ImageNet labels. For custom classifiers, supply labels in training order starting at zero. Verify on the target device and test known positive and negative samples.

| Network | API kind | Short edge at 224 input |
| --- | --- | --- |
| ResNet-18, 34 | `resnet18`, `resnet34` | 256 |
| ResNet-50 | `resnet50` | 232 |
| MobileNet V2 | `mobilenet_v2` | 232 |
| MobileNet V3 Small, Large | `mobilenet_v3_small`, `mobilenet_v3_large` | 256, 232 |
| EfficientNet B0 | `efficientnet_b0` | 256, bicubic |

For the API use `decoder=classification` with `videoShortSide` for the resized short edge, and disable `letterbox` for a center crop. Use `catalogId=efficientnet_b0` for bicubic interpolation. The other presets use bilinear interpolation.

### Import your own detector

1. Select ONNX or RKNN. Single-image ONNX accepts FP32, FP16 and raw UInt8. UInt8 skips scaling and normalization. Verify color order, NCHW or NHWC, and padding or stretching.
2. Trusted PT and PTH files require the matching converter image on the node. Choose automatic conversion for Ultralytics and single-image TorchScript. TorchVision parameters require the exact architecture listed below. Inspect the output and save the converted ONNX for reuse.
3. Match boxes, classes, scores and the optional valid count to separate output tensors. SSD seven-column rows contain image ID, class, score and four coordinates. DETR accepts boxes and class scores separately, or four coordinates followed by scores in each row. Check coordinate order, units, activation and NMS. For softmax with a final background logit, omit background from the label list.
4. Use the original labels. The TorchVision COCO preset preserves all 91 slots, including background and unused indices. For separate outputs with a one-based list, set the first label ID to 1. Check custom pose keypoints, mask channels and DFL bins against the export.
5. Verify the device and try images with known objects and empty images. Review accuracy, coordinates and false positives.

| TorchVision weights | Selection |
|---|---|
| SSDLite320 MobileNet V3 Large for CUDA or Apple CoreML | Choose application NMS for fixed-shape predictions. Keep the background label |
| Same network with embedded NMS | Verify on CPU first. Strict accelerators may reject dynamic outputs |
| Same network for RK3588 | Select the RK3588 variant. Save the ONNX in Model Lab on Linux and run `sh convert.sh --ssdlite320 ssdlite320-raw.onnx`. Import `RK3588/model.rknn` on the board. Choose SSDLite320 raw offsets and logits, RGB 320 × 320, stretch, UInt8 with on-board normalization and background label |
| Faster R-CNN MobileNet V3 Large 320 FPN | Select the matching 320 FPN parameters. Use boxes, labels and scores on CPU. Export other backbones or custom heads from the training project |

Keep the RK3588 and CUDA/CoreML decoder contracts separate. Their coordinates and scores have different meanings.

#### Reviewing calling and smoking candidates

Convert Paddle inference files to ONNX in the training environment before import. The original P04 preset uses calling and other in that order. The single-class P05 preset uses smoking. Check custom labels against the training order. Verify the person locator on the same backend and select person crops. Begin in observation mode and confirm only the target classes are checked. Select them manually if your labels differ.

Try clips with the action and clips with similar gestures. Compare calling with texting or touching the face, and smoking with brushing teeth or drinking. Use the clip expectations described below to compare thresholds. Review candidates with a person and test at the intended camera angle before enabling alerts.

#### Choosing DETR or RT-DETR

- **Original DETR** uses `logits` and `pred_boxes`. Check output order, normalized center coordinates, width and height, and softmax with background last. The COCO preset for 92 scores fills 91 slots, including unused IDs. The last score participates in normalization but needs no label. Use training IDs for custom weights. For a graph with `pixel_values` and `pixel_mask`, the application supplies the valid image mask of shape [1,height,width].
- **Ultralytics RT-DETR-L** accepts a trusted PT file via Ultralytics conversion or an exported ONNX file. Select RT-DETR manually when metadata is absent. The standard merged output contains normalized center coordinates, width and height followed by class probabilities. Stretch RGB to the input size and divide by 255. Preserve label order and avoid applying sigmoid again. For a custom export follow its own preprocessing and output contract.
- **Choosing a device** Both 640 × 640 examples matched the references on CPU and NVIDIA CUDA. Strict Apple CoreML rejected both graphs. Use CPU or automatic selection and check the actual device. On RK3588 the fixed-mask DETR example produced extra boxes and RT-DETR-L conversion failed. Review positive and empty scenes before enabling alerts.

#### Trying a sequence classifier

**P06 video classification** uses an exported PP-TSM ONNX file. Check eight RGB frames, short side 340, center crop 320 × 320. Original IDs are 0 for other and 1 for possible fighting. Use your own training order for custom exports. Select Softmax for raw mutually exclusive class scores, probability for outputs already normalized, or Sigmoid for independent scores when only the highest is required. Automatic detection can misinterpret raw scores within the unit interval.

1. Verify the weights on the intended device. Create a rule and choose a local video in the sequence trial. A recording from a selected channel is also available with playback permission.
2. Pick the start and sample rate. Eight frames at 4 FPS span 1.75 seconds from first to last. If too short, move the start earlier, try a longer clip or select the suggested FPS. This button updates the draft rule. Check it against the training interval before saving.
3. Run the window and review the samples, class, confidence, device and threshold. Adjusting the threshold compares it with the same result. Run again after changing the video, start, rate or model. The result covers one window only.

**P03 skeleton classification** uses class 0 for a possible fall and 1 for other in the original export. Select an enabled 17-point pose rule covering the same source and collect 50 valid poses for one person. If Concat.0 fails and the page recognizes the affected graph, select the ST-GCN compatibility copy to fix the final shape concatenation and set the input batch to one person. Verify the copy again. The original stays intact.

- **Try a clip** Choose a local video or a recording you can play. Use the selected pose rule’s model, threshold and person crop or temporarily choose a verified YOLO pose model without connecting a camera. The trial tracks the full frame and keeps its own track IDs. Live geometry and state are not shared. The trial supports up to eight people at once.
- **Read the result** Check frames with poses, the longest individual window and completed classifications. Zero completed windows means insufficient evidence. Different windows may have different winning labels. Click a peak time to see the person in a yellow box on the last frame of that window. The event may have started earlier.
- **Check the source** Live operation requires an enabled pose rule. At 3 FPS the first 50 poses span at least 16.3 seconds, or 4.9 seconds at 10 FPS. Check progress under results and video output. If a person disappears when lying down, try 0.25 on the upstream YOLO pose rule. Check sitting, kneeling and picking up objects for false positives. The P03 confidence filter applies only to classification.
- **Short occlusion** Standard P03 tolerates up to two missing observations within 750 ms for a recovered track ID. No poses are fabricated. Stream interruption, time discontinuity, frame dimension change or loss of identity restarts collection. After filling a 50-frame window, P03 at 10 FPS checks again every ten new poses. Overlapping windows can describe the same event. Require human review and never rely solely on the classifier for personal safety.

Both sequence types are observation only. Send `POST /api/v2/ai/models/{modelId}/infer-video` with verified `artifactId`, `backend`, `resourceId` and `frames`. Each item has a strictly increasing nonnegative millisecond timestamp `timeMs` and plain `imageBase64`. For video classification use exactly the configured window length. For skeletons, supply one to two window lengths, up to 150 frames. Include the upstream `pose` with `modelId`, `artifactId`, `backend`, `resourceId`, `confidence` and optional `crop`. Read `poseTrial.windows` and `poseTrial.peaks`. Use equal frame sizes and gaps up to 5 seconds. Limit images to 2.1 million pixels each and 48 million total, with Base64 up to 2 MiB each and 12 MiB total. The response gives the window classification. The browser submits sampled images only.

## Locate objects before recognition

When a model expects one person, one vehicle or a single line of text, set the rule's **recognition scope** to locate objects first. Use the entire image if the camera already frames the required object.

1. Import and verify both models in Model center. Use the same backend for both, such as CPU or CUDA. For RKNN the board reads dimensions and layout during verification by default. Manual input is available. Match labels, normalization and color order to the export.
2. Create a rule from the second model and choose the locator and weights. If one verified locator matches the business template, the editor can preselect it. Check the classes. The location threshold filters crops. The recognition threshold filters results.
3. By default each frame processes the top three objects by confidence. Select a limit of 1–8. Empty frames skip recognition. Allow enough memory for both models. On constrained devices reduce the target limit before lowering the sample rate.
4. Select the camera and test an image or clip. Coordinates refer to the original frame. Check candidate counts, boxes, text and scores on independent samples before saving and applying.

| Use case | Locator | Recognition |
|---|---|---|
| Pose | Person detector filtered to people | P02. For sequence classification, select this rule as the pose source for P03 |
| Phone or smoking-related object | Person detector | P04 uses the upper 60%, P05 the whole person. Starting thresholds are 0.8 and 0.6 respectively. A single object does not establish an action |
| Vehicle attributes | V01 or vehicle classes in a general detector | V04, with 10 color and 9 type labels in training order |
| Single text line or plate | V02 using text-region detection and a single label | V03 with CTC and the original dictionary. Four corners guide alignment before recognition |

#### Inspecting lane segmentation

Import a matching PP-LiteSeg ONNX or RKNN in Model center and select V05. Check a full road view, RGB 640 × 384 and normalization by dividing pixels by 255, subtracting 0.5 and dividing by 0.5. Original channels are background, double yellow, solid and dashed. Each pixel selects only its highest score. Background is hidden. Use manual configuration for custom multi-label segmentation.

Create a rule and try a clip or an image from the intended viewpoint. Start at 0.50. Toggle the legend to compare with the source. Changing the threshold requires fresh inference because it affects individual pixels. The displayed score is their mean. A high cutoff may remove a line entirely. A low-contrast image or implausibly large or fragmented response is inconclusive. A segmentation preview cannot establish a traffic violation.

In video wall overlay settings enable segmentation. Use the detection frame for exact alignment. Request `masks=true` on `/api/v2/ai/results/overlay` when needed. The response includes up to 32768 run counts and omits any mask that exceeds the remaining budget. Place the `mask.width` by `mask.height` grid within normalized `mask.bounds`. Read `mask.counts` in row-major order starting at the top left and alternating background and foreground. A leading zero indicates a foreground first pixel.

#### Matching vehicle colors and body types

To distinguish buses from trucks, choose a locator marked as supporting both classes. Select both labels and use a full vehicle crop. If there is only one compatible choice, the hint provides a shortcut. V01 reports a generic vehicle, so V04 can still mistake a bus for a truck. Test representative examples of both classes.

With the standard V04 labels, an explicit `bus` or `truck` detection scoring at least 70% takes precedence for that full vehicle crop. When both models agree, the higher score is retained. The rule threshold still applies. Color is assessed separately. Generic `car` and `vehicle` detections and upper-body crops leave the attribute result unchanged. To distinguish buses and trucks, choose a locator with both classes and enable the relevant labels.

1. **Choose the view.** Classify a single clear vehicle directly with V04. For multiple vehicles verify V01 or a general vehicle detector first. Create the rule from V04 and select the locator and its vehicle classes. Review the locator first if vehicles are missing or incorrectly cropped.
2. **Check the model.** V01 uses a single vehicle class. If an exported six-column model with built-in suppression declares exactly 8,400 output rows, select the variable-row copy when offered to avoid repeated shape warnings. V04 uses RGB at 256 × 192, normalized input, probabilities and a preset of ten colors followed by nine body types. Confirm the order for custom weights. Use manual configuration for different groups.
3. **Combine conditions.** Choose red, blue and truck to match red or blue trucks. A red sedan alongside a white truck does not match. Type-only rules require no color. Each score must pass the threshold independently. Unconfirmed attributes cannot match a filter. Count each vehicle once. Check a real multi-vehicle scene. Dark blue and black or buses and trucks can be confused.

V04 with `classificationGroups` set to `[10,9]` returns at most one vehicle detection per candidate. Read `classId`, `label` and `confidence` separately under `vehicle.color` and `vehicle.type`. Unconfirmed attributes are null or omitted. If both fall below threshold there is no attribute result. Pass each detection’s `vehicle` and the frame’s `vehicleColors` when calling `/scenes/trial`. Other grouped classifiers keep separate group outputs.

#### Matching plate detection to the camera orientation

For a vehicle scene, locate the plate with V02 and read it with V03. A tightly cropped single-line plate can go straight to V03. Verify the locator and reader on the same backend.

1. In **Model center**, select the ONNX locator and apply **V02**. Start with RGB 960 × 544 or try 800 × 448 on constrained hardware. Automatic orientation switches between 960 × 544 and 544 × 960 based on the actual frame, using one detection pass. Choose the specified width and height option for a single orientation.
2. If CUDA rejects a dynamic graph, choose the fixed-size copy under input sizing. Switch to portrait for a vertical camera and check for width 544 and height 960. Import with these settings to use the copy directly or download it separately. The original remains intact. This option applies to supported dynamic single-image ONNX inputs and sets batch size to 1. Weights and operators stay unchanged. Verify the device again. For RKNN and fixed ONNX, prepare weights matching each camera orientation.
3. Select the ONNX reader and **V03**, import its complete dictionary and check the blank and space indices. Use 320 × 48 for this reader when fixing its input for CUDA. Verify both models on the target backend, create a rule from V03 and select the matching V02 under recognition area. Review placement and full strings on real test clips.
4. Existing fixed configurations stay as saved. To enable automatic orientation, import the original dynamic model as a separate entry, verify it, and switch the rule to that locator. For manifest imports set `decoder` to `text-regions` and `autoInputShape` to `true`. Swapping applies only when both spatial axes are dynamic and the configured sides have different lengths.

Paired V03 crops resize by height with right padding. Review glare, tilt and similar characters on real positive and negative samples. Do not use single-frame predictions alone for access decisions.

The optional `crop` object on `AiRule` and `POST /api/v2/ai/models/{modelId}/infer` specifies locator `modelId` and `artifactId`, locator `labels`, `confidence`, per-frame `limit` and `upperBody`. The response reports eligible `locatedTargets` before limiting and second-stage `detections`.

## Deploy video analytics from Model Lab

1. In the standalone Model Lab, download an ONNX or RKNN **inference ZIP**. For RK3588, compile on Linux first. On Windows and macOS, transfer the Linux conversion kit to Linux x64 or ARM64, extract it and run `sh convert.sh`. Import the resulting model and manifest together. A conversion kit, synthetic demo or training checkpoint cannot run directly as a production detector.
2. In **AI capabilities → Model center**, choose the inference ZIP, verify and import it. For advanced manifest import, supply weights and `manifest.json` from the same export. Importing an identical package reuses its record. Use a new model ID when replacing the weights or class list so existing rules keep their version.
3. Run the device check. Automatic mode tries compatible accelerators first. If a model is rejected, ONNX can try the CPU. The page reports the device that succeeded. A manual selection checks that device only. RKNN requires a compatible NPU. Start a new rule from the verified artifact. Check the selected runtime and hardware policy. An unused empty policy can take the suggested device when saved. When the node lacks the CUDA inference runtime, approve the download or defer it. Auto mode also offers CPU-only validation. The download requires system configuration management permission and fetches only the shared runtime. Close the progress dialog to continue in the background. Repeat the check to see progress. After verification, restart the main service at a suitable time and retry the GPU check. Model Lab uses a separate training environment.
4. Select a channel or existing stream. Check the model's actual classes. Fetch a current frame with configuration management and playback permissions or use a screenshot of the same camera view. Draw separately for each source. Drag vertices to adjust the green region or red exclusion. The yellow arrow shows the crossing direction.
5. Run recognition on the reference frame to see detections, scores and the decision. This sends the local reference image to the node. Simulated paths test the conditions without sending alerts. A single image cannot validate tracking, duration or field accuracy.
6. Save only to stage changes or **save and apply** to activate the workspace. Under video analytics, request a detection frame for a running rule. This waits for a matching frame without starting the stream. To receive notifications, enable business alerts under outputs and check your webhook subscription.

| Goal | Setup | Expected behavior |
|---|---|---|
| Results only | Optional classes and region. An empty class selection includes all. | Detections without business alerts |
| Missing PPE or smoke and fire | Select presence, matching model labels and usually the box center | Confirm after the same target persists |
| Intrusion or dwell | Draw a region and optional exclusion, typically using the bottom center for people | The same track must stay inside for the configured duration. Zero confirms on first match |
| Directional crossings | Place two endpoints, choose a direction and test a path crossing the segment | Immediate count. Touching, brief jitter and passing outside the endpoints do not count |
| Crowding | Set region, classes, minimum count and duration | The total matching count must meet the threshold continuously |

Use 3–32 vertices per polygon. Each source supports one region or one line, plus one exclusion. Short-lived tracking handles up to 128 objects per frame. Crossing counts cover the current observation period. Interruptions, time gaps and reapplying rules reset tracking. Low frame rates, occlusion and dense traffic may cause missed or inaccurate counts. A change of more than 2% in the reference aspect ratio suspends old geometry. Review the view manually after replacing or moving a camera, changing a preset or cropping, even if the aspect ratio is unchanged. Exclusions do not redact video.

Keypoints, cigarettes or vehicles alone cannot establish falls, smoking or parking violations. A detection preview is a single frame. It does not publish a continuous annotated stream.

## Test a rule on a short clip

Open Video quality diagnostics and create a check, or create a rule from a verified model in the model center. You can try a local file without a camera. Use a seekable video supported by your browser, such as H.264 MP4. Users with recording view and playback permissions can also select a closed recording by date for the selected channel and stream.

1. Choose a start offset and duration in seconds. A run stops after ten minutes or 120 samples, whichever comes first. Check the last planned timestamp and split long tests into sections. Sampling follows the rule rate.
2. For intrusion or crossing, choose targets and draw an area or directed line. Unbound drawings are temporary. Draw again against the actual camera view when binding a channel.
3. Start the trial. The browser sends sampled images to the current node. Quality checks use 160 × 90 RGB thumbnails. Model inference uses JPEG frames with a maximum long edge of 1280 pixels. Use authorized material only. The original file and audio are excluded from trial requests.
4. Yellow indicates a pending condition and red a confirmed match. Scrub the timeline, step through frames or jump to the next trigger. Orange boxes identify triggering targets. Track numbers are local to the clip. Geometry, direction and timer edits can reuse detected boxes. Most models offer 0.25, 0.50 and 0.70. P04 uses 0.50, 0.65 and 0.80. P05 uses 0.60, 0.70 and 0.80. You can also enter a value. After selecting target classes, choose whether the target should appear in every sampled frame or none. Leave it unspecified for mixed clips. A frame counts once if any selected class matches. The panel estimates missed or false-positive frames for this clip before geometry and timing checks. It does not count unique people. Lower confidence can reduce misses but increase false positives. Going below the cached threshold or changing the clip, interval, frame rate, model or device requires fresh inference.
5. The first device probe may include warm-up costs. Expand inference timing in the trial to compare the first frame and subsequent frames. Timing includes postprocessing and excludes video reading, networking and queuing.
6. Trials use relative clip time and ignore arming schedules. They start no camera pulls, persist no samples and emit no alerts. Switching sources or closing the editor clears temporary results. Browser decoding, scaling and sampling can affect outcomes. Bind a real source, save and apply, then verify the live result.

## Diagnose image quality without a model

In Video quality diagnostics, create a check, select an online channel and a camera preset, then save and apply. Fixed cameras support black or green frames, low brightness, overexposure, possible freezing, blur, obstruction and camera shift. Start with the low-light preset for night scenes. Use the PTZ preset for moving cameras. Quality checks run on the CPU without a model or an inference policy.

- Start at one check every five seconds. The other intervals are 1, 2, 10 and 20 seconds. Longer intervals delay detection. Inspect brightness, sharpness and the confirmation state through a day and night before enabling alerts.
- The first three usable frames establish the reference. A reconnect on the same source at the same size retains the completed reference but restarts the confirmation timer. Reapplication, failover or a size change rebuilds the reference.
- Shift is the larger of horizontal and vertical translation relative to frame width and height. A measured shift at or above the threshold or a large scene change across the frame uses the shifted alert after confirmation. An uncertain match or insufficient detail has no percentage. Verify the view before attributing changes to camera motion.
- A freeze requires multiple prior changes followed by nearly identical content with advancing timestamps. Disconnects or repeated timestamps cause a wait for fresh frames. Freezing has its own timer. Other checks use the persistence setting.
- Results are visible by default. To record incidents, enable both persistent alerts on the rule and business alerts under outputs. External delivery also requires a subscription.

### Choosing an inference device

- Try CUDA on NVIDIA hardware. Use a matching RKNN export on RK3588. DirectML on Windows and Intel OpenVINO require compatible devices and runtimes. Check the device list and probe the actual model.
- macOS uses Core ML with ML Program. Runtime validation works without GPU load metrics. Apple can schedule work across the CPU, GPU and Neural Engine. A successful probe does not establish which physical unit ran each operation.
- Existing policies retain their assigned resources. Compare the verified device, the rule policy and the reported live device. A failed test on another accelerator preserves the earlier successful device record.

## Schedules, live overlays and incident review

Select a source, follow its live frames and freeze the view. Drag a rectangle or select polygon vertices for a region. For a crossing line, click two endpoints. The yellow arrow indicates the forward direction. Incomplete drawing hints clear when the geometry is complete. New rule names follow the task and source until edited manually. Test one frame to check detections, then check the forward and reverse counters on a running stream.

After saving and applying, check the actual backend, device, last inference time and completed frames below the rules. Compatible rules can share inference while evaluating different geometry. Trying an image leaves deployment verification unchanged. To switch backends, verify the model again in Model center. A locator and its second-stage model must be verified on the same backend.

1. Choose weekdays and a time window in the application time zone. Monday 22:00 to 06:00 includes early Tuesday and stops at 06:00. Disable the window to run all day. Use absence for an empty post and stationary detection for suspected parking. Loitering requires sustained presence and at least two reversals. Occlusion and missed detections can affect these decisions.
2. Compatible rules on the same source, model and compute policy can share inference. Classes, confidence thresholds, geometry and timers remain independent. Place matching model files on standby nodes in advance. Failover restarts tracking and quality references.
3. In live preview or the video wall, enable **AI overlay** and choose an applied, enabled rule. Rules remain selectable between frames. Timing uses the playback buffer or HLS latency as an estimate. If boxes appear early, increase the delay. If late, reduce it. Each click adjusts 0.1 seconds per browser, channel and protocol. Reset to automatic to remove the adjustment. Monitoring areas, exclusions and crossing lines follow the applied rule even when detections lapse. Pausing or expiry clears dynamic boxes. Switching rules or channels updates the areas. An aspect ratio mismatch hides them. Source video and recordings stay unchanged.
4. Enable business alerts to populate the AI event center. Choose a time window and select a category such as fire, smoke or forward crossings. Counts cover the entire window. Refine the list by rule, method and review state. Zero means no matching events. Observation-only, disabled and muted rules appear separately. New rules save event snapshots and positions by default. Closed incidents are kept for 30 days. Cleanup leaves recordings intact.
5. Event access requires stream playback permission. Images and playback also require recording playback permission. A unique closed segment matching the channel and time enables playback up to five seconds before the event within that segment. Keep the tab visible for automatic checks every 15 seconds within five minutes of the event. Missing or damaged footage cannot be recreated. Configuration managers can confirm, flag a false alarm or return it to pending. Refresh if another reviewer has changed it.

### Choose frames or seconds for confirmation

Choose frames to count actual qualifying samples, starting at 1. Three detections of different people in one image do not count as three frames. Crowd and absence rules count qualifying scenes. Seconds start at 0.1 with increments of 0.1. Observation and line crossings do not wait for confirmation. Quality checks count each issue separately, with an independent timer for freezing.

Sampling can slow down under load. The frame threshold is independent of target FPS. Existing time settings are retained. A positive integer in `sustainedFrames` takes precedence. Omit it to use `sustainedSeconds`.

### Why can fire or smoke boxes appear without an event?

The overlay distinguishes current targets, frames with detections and recorded events for the current stream session. Reapplying a rule or changing streams resets the counts. A sustained alert may include many frames in one event. Enable business alerts, select target presence, and choose fire or smoke.

By default, a miss restarts confirmation. With the optional 0.5-second gap setting, confirmation can resume for a nearby target of the same class. Time across a missed interval does not count. In time mode the total gap allowance is the larger of the selected gap and half of the confirmation period. Exceeding the allowance, leaving the area or switching streams resets the timer. In frame mode, missed frames do not count and the total gap cannot exceed the selected gap limit. With one-frame confirmation, even a single false detection may trigger an alert. Check both false positives and misses on representative footage.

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

Fresh installations can capture frames on demand with recording search disabled. Check the frame Broker in global settings. It does not require recording indexing. If an existing installation has capture disabled, verify the packaged components, apply the change and restart the media service as prompted. For an ownership mismatch, check the source media server ID against the local managed instance. During a brief gap between complete pictures the editor keeps the last frame and retries. Freezing or changing sources cancels the retry.

Check actual binding and fresh frames, saved versus active revisions, rule Enabled, both model encoders, entitlement, permitted devices, memory/backend errors and any dependency/capacity/association pause. For replayable results also verify that recording existed at the time, remains readable and uses the queried model space.

Stopped recording does not require stopped live inference. Conversely, inference does not imply recorded video is available.

## Manual recovery

Use explicit historical-file recovery only for the intended files, model and sampling frequency. Track durable task progress and close the recovery feature when appropriate. A new rule does not sweep all recordings automatically. S3 input uses platform storage locators; local-only input still needs its source member.

## Hardware acceptance boundaries

Live analysis can reuse recent pictures from the same source at the same capture size. The longest side is capped at 640 pixels for regular rules and 960 pixels for object crops or model inputs larger than 640. Smaller sources keep their original size until model preprocessing. Check small or distant targets and text on the actual channel before deploying a rule.

Live AI, quality checks, recording search and snapshots share persistent frame workers. Preview and alert images use the actual analysis pixels.

### Hardware decoding and resizing

Enable both options in video hardware acceleration, select Auto for both and apply. Start an analysis rule and refresh the capture status. The PID view shows each worker’s last successful decoder, scaler and timestamp within 45 seconds. A worker can serve multiple streams.

- Linux x64 tries Intel VAAPI before NVIDIA NVDEC and CUDA scaling. Intel requires an accessible /dev/dri/renderD* and a working VA driver. NVIDIA requires libcuda and libnvcuvid. Containers need the render device or NVIDIA video and compute driver capabilities.
- macOS uses VideoToolbox decoding and resizing. RK3588 uses RKMPP and RGA. Live capture on Windows still uses software. Inference devices are selected independently. Inference libraries do not install GPU drivers.
- Auto can fall back to software. Explicit engines must match and never silently switch to CPU. On Linux x64 and macOS disabling hardware scaling keeps hardware decoding and resizes on CPU. Idle workers are reclaimed after about a minute.

CUDA, RKNN, OpenVINO, CoreML, DirectML and CPU availability depend on OS, driver, matching runtime, both model encoders and allowed resources. Code presence, device discovery or a single probe is not full model/concurrency/business acceptance.

**Test the file you have first.** Try the original M04 and M05 ONNX files with CUDA in Model Center. Recognized graphs are adapted at load time without changing the original. For some standard P01, P05 and V01 exports the application filters candidate boxes. P03 and P06 require sequences. Verify a five-dimensional ONNX input on the selected device, then test a real clip. For Intel OpenVINO, test the target GPU. The RK3588 RKNN path accepts single frames only. Use ONNX for sequences.

Video analysis on macOS uses CoreML MLProgram and requires macOS 12 or later. Run the model probe on the target Mac with a fixed-shape ONNX model. The first load may take longer while CoreML compiles the model. Later loads can reuse the local cache for the same weights. Unsupported operations can cause the probe to fail. Re-export a compatible model or explicitly test the CPU backend. CoreML can use the CPU, GPU and Neural Engine. A successful probe does not guarantee exclusive GPU execution.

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

### Follow detection frames and share video

The detection viewer follows each sample with its own results. Freeze and resume as needed. Closing or hiding the viewer stops the subscription. Crowd rules show the current count, target, shortfall, confidence and confirmation requirement. The last valid result can remain visible for up to two seconds between samples.

1. Select Share video on an applied analysis rule, or go to Results and video output. Both configuration management and stream playback permissions are required.
2. Choose a rule and bound channel, name the recipient and select an expiry. Create an independent link per recipient. No derived stream ID is needed. Sharing does not alter rules, source streams or recordings.
3. Select the original frame rate or a cap of 25, 20, 15, 10, 5 or 1 FPS for web, iframe and HLS links. The live channel supplies video and AI supplies annotations at the analysis cadence. Encoding H.264 takes resources. Web links prefer NVIDIA and can fall back to CPU. Allow time for the initial segments. Actual speed depends on source and encoder capacity. Detection-frame mode keeps the lightweight preview. Existing links keep their previous settings.
4. Audio is off by default. When enabled, available audio is encoded as AAC. Web players start muted. Anyone with the link can unmute. Links with identical source, rule, format, resolution, FPS and audio share an encoder. Each node accepts four concurrent encoders and stops idle jobs after about 15 seconds. Inactive rules or offline channels supply no new frames.
5. Anyone holding a link can view that output. Use HTTPS, omit query parameters from access logs, and share only with trusted recipients. Timed links last up to 30 days. Permanent links remain valid until revoked. Revocation blocks new requests, not previously received frames.

Use GET `/api/v2/ai/results/frames` for newline-delimited JSON and reconnect at EOF. POST `/api/v2/ai/video-links` accepts name, ruleId, sourceKey, format (web, hls-nvenc or hls-cpu) and hours (1–720, or 0 for permanent with expiresAtMs 0). Optional resolution accepts 0 for detection size, 720 or 1080 for a maximum long edge of 1280 or 1920 pixels. Set fps to 0 for source cadence or one of the caps above. Omit fps for detection-frame mode. Set audio to true only for video mode. GET lists active links. Append the link ID and use DELETE to revoke.

### Intel Movidius Myriad X

Native Linux x64 supports one USB device via an isolated OpenVINO 2022.3.2 process. When one stick is detected, installation and upgrades automatically download and verify the separate runtime in `AKStream.Next/runtime_myriad/lib`. For offline setup run the bundled install-myriad.sh with a directory containing the specified Intel archive and wheel. This does not replace system libraries, change USB permissions or restart the service.

Refresh resources, explicitly select Myriad X in Model Center and verify a trusted single-input ONNX model. Test with representative footage before assigning it to the analysis policy. Only one resident model is supported. Automatic verification, semantic search and multi-model pipelines do not use this device. Model compatibility and scores may differ from CPU inference.


### Preview and event files

Returning to AI settings restores the last tab in the session. Search runtime rows by rule, source or status, select attention or target filters, and expand a status for details. Frame totals count processed frames. Use the arrow to rotate a crossing line in eight directions. Live drawing prefers the channel stream and falls back to reference frames. Open sharing directly from a rule. Higher resolutions require more bandwidth and encoding work.

Open **AI configuration → Results and video output → Event snapshots** to choose image quality, capture and overlays. Save and apply for future events. Each rule can opt out. Existing explicit opt-outs are preserved and can be enabled together. Observation-only rules, muted alerts and rules without events do not create snapshots. Missing historical images cannot be recovered.

- **Compressed JPEG** saves the analysis frame by default. **Original PNG** decodes the exact trigger frame from the local video cache at source resolution and stores it losslessly. This requires more storage and decoding capacity. If the frame has left the cache, timing cannot be matched or decoding resources are unavailable, the event identifies the fallback JPEG from the same frame. The event is retained even if neither image is available.
- Each incident gets one image, including simultaneous crossings. Toggle and download the captured image with or without the original regions, exclusions, crossing line, boxes, segmentation and keypoints. Available marks depend on the rule and the detections. Absence and quality events do not have target boxes.
- A per-node limit of 0 keeps snapshots until the events expire. A positive limit removes older images beyond the limit while preserving event details. Reserve disk space for incoming alerts.

When enabled, event snapshots are written to Evidence under the data directory. The database keeps metadata. Remote transfers run in the background and remove the local file only after verified readback. Interrupted uploads retry. Old inline snapshots migrate in the background. Viewing images requires playback permission.


### Troubleshooting video links

Quality checks and playback run at separate rates. Allow time for the local stream and encoder to start. On retries, check the page message and AI logs. Verify channel state, active rule, local RTSP listener and encoder support. Keep RTSP authentication enabled and camera addresses private.


### Shared annotations and playback recovery

Web and HLS video include the detected category and confidence with each box. Quality-only results have no object boxes. Labels with unavailable characters use the class number.

The encoder matches detections to video time and uses small luminance samples from moving regions to correct timing offsets. Stale boxes are suppressed during calibration and gaps. Lower inference rates can produce intermittent labels even at the original video frame rate. On a stall, the web player can seek to the live edge or reconnect. A manual pause is respected.
