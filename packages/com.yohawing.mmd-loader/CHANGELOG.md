# Changelog

All notable changes to `com.yohawing.mmd-loader` are documented here.

## [Unreleased]

### Breaking

- Changed implementation types that were public but not part of the supported API to `internal`. Use the importer, playback, and asset entry points instead.
  - `Mmd`: `MmdAnimationBakePlanner`, `MmdHumanoidAppendTransformApplier`, `MmdHumanoidAvatarBuildResult`, `MmdHumanoidBoneMappingEvaluator`, `MmdHumanoidBoneMappingMatch`, `MmdHumanoidBoneMappingReport`, `MmdHumanoidMappingReadiness`, `MmdHumanoidProxyRigFactory`, `MmdHumanoidProxyRigResult`, `MmdHumanoidRequiredBoneInfo`, `MmdHumanoidRetargeter`, `MmdPlaybackTime`.
  - `Mmd.Editor`: `MmdEditorPlaybackLoader`, `MmdEditorPmxLoader`, `MmdGenericAnimationClipBakeWindow.ClipType`, `MmdMmeFxMaterialOverrideBuilder`, `MmdPbrTextureConventionScanner`.
  - `Mmd.Mme`: `MmeEmdEffectMap`, `MmeEmdMaterialEffectAssignment`, `MmeEmdParser`, `MmeFxEffectDescriptor`, `MmeFxFloatParameter`, `MmeFxParser`, `MmeFxScanner`.
  - `Mmd.Motion`: `MmdSelfShadowMappingPolicy`, `VmdSelfShadowSampler`.
  - `Mmd.Parser`: `MmdParserInput`.
  - `Mmd.Physics`: `MmdPhysicsBackendAvailability`, `MmdPhysicsBodyTransform`, `MmdPhysicsDescriptorValidator`, `MmdPhysicsPolicy`.
  - `Mmd.Rendering`: `MmdCompositeMorphWeightResolver`, `MmdMaterialDescriptorBuilder`, `MmdMaterialMorphEvaluator`, `MmdMaterialPropertyNames`, `MmdMaterialTransparencyPolicy` (with its nested `TextureAlphaScanResult`), `MmdMeshDescriptorBuilder`, `MmdMorphDescriptorBuilder`, `MmdRenderingMeshSplitResult`, `MmdRenderingMeshSplitter`, `MmdSkinningDescriptorBuilder`, `MmdSplitVertexSourceDescriptor`, `MmdSubmeshDescriptorBuilder`, `MmdTextureOrientationDescriptorBuilder`, `MmdUrpMaterialBindingDescriptorBuilder`.
  - `Mmd.UnityIntegration`: `MmdCoordinateSpace`, `MmdPmxGenericAvatarImportBuilder` (with its nested `MmdPmxGenericAvatarImportResult`), `MmdPmxHumanoidAvatarImportBuilder` (with its nested `MmdPmxHumanoidAvatarImportResult`), `MmdPmxImportAssetCacheBuilder`, `MmdPmxImportedAssetBuilder`, `MmdPmxParsePayload`, `MmdSelfShadowBoundsCollector`.
- Removed public implementation types that nothing in the package used. They have no replacement.
  - `Mmd.Editor`: `MmdEditorBatchmodeDiagnosticsCommand`, `MmdEditorSelectionSnapshot`, `MmdEditorWorkflow`.
  - `Mmd.Physics`: `MmdPhysicsModePolicyRecord`.
  - `Mmd.Rendering`: `MmdGroupMorphWeightResolver`, `MmdMorphMeshPartitionDescriptorBuilder`, `MmdMorphMeshPartitionMaterialDescriptor`, `MmdMorphMeshPartitionSubmeshDescriptor`, `MmdMorphMeshPartitionSummaryDescriptor`, `MmdMorphTypeInventoryDescriptor`, `MmdSkinningModeInventoryDescriptor`, `MmdTextureUvMorphEvaluator`, `MmdVertexMorphEvaluator`, `MmdVertexMorphMeshPartitionCoverageDescriptor`, `MmdVertexMorphMeshPartitionDescriptor`, and `MmdMaterialTransparencyPolicy.MaterialTransparencyDiagnostic` and `MmdMaterialTransparencyPolicy.RenderQueueValue`.
- Moved the morph descriptor types that were nested in `MmdMorphDescriptorBuilder` to top-level types in `Mmd.Rendering`. Replace `MmdMorphDescriptorBuilder.X` with `X`; the Unity API updater can do this automatically. Field names and inline serialized data are unchanged, and the public types carry `[MovedFrom]` so `[SerializeReference]` data saved with the old nested names still loads.
  - `MmdMorphDescriptorBuilder.MmdFlipMorphDescriptor` → `MmdFlipMorphDescriptor`, `MmdMorphDescriptorBuilder.MmdFlipMorphOffsetDescriptor` → `MmdFlipMorphOffsetDescriptor`.
  - `MmdMorphDescriptorBuilder.MmdMaterialMorphDescriptor` → `MmdMaterialMorphDescriptor`, `MmdMorphDescriptorBuilder.MmdMaterialMorphOffsetDescriptor` → `MmdMaterialMorphOffsetDescriptor`.
  - `MmdMorphDescriptorBuilder.MmdUvMorphDescriptor` → `MmdUvMorphDescriptor`, `MmdMorphDescriptorBuilder.MmdUvMorphOffsetDescriptor` → `MmdUvMorphOffsetDescriptor`.
  - The nested `MmdBoneMorphDescriptor`, `MmdBoneMorphOffsetDescriptor`, `MmdImpulseMorphDescriptor`, and `MmdImpulseMorphOffsetDescriptor` were removed; nothing produced or consumed them.
- Changed members of supported types that only the importer and playback pipeline use to `internal`. The types stay public, and their properties and fields can still be read.
  - Constructors of the result and diagnostic types: `MmdHumanoidAppendTransformBinding`, `MmdHumanoidBoneMappingDiagnosticEntry`, `MmdHumanoidBoneMappingDiagnosticSummary`, `MmdHumanoidMissingRequiredBone`, `MmdHumanoidRetargetBinding`, `MmdHumanoidRetargeterResult`, `MmdMaterialProfileProvenance`, `Mmd.Motion.MmdSelfShadowProjectionState`, `Mmd.Motion.MmdSelfShadowUnityShadowSettings`, `Mmd.UnityIntegration.MmdLivePhysicsBodyDiagnostics`, `Mmd.UnityIntegration.MmdLivePhysicsFrameDiagnostics`, `Mmd.UnityIntegration.MmdLivePhysicsPinnedBodyDiagnostics`, `Mmd.UnityIntegration.MmdTimelineSetupTimingSummary`, and the static `Mmd.UnityIntegration.MmdSelfShadowBoundsResult.FromBounds`.
  - `MmdPmxAsset`: `ApplyHumanoidAvatarImportSummary`, `ApplyProjectTextureBindingSummary`.
  - `MmdVmdAsset`: the static `CreateNativeClipMotionHeader(byte[], MmdVmdParseSummary)`. The instance `CreateNativeClipMotionHeader()` stays public.
  - `Mmd.UnityIntegration.MmdSceneEnvironmentBinding`: `ApplyLightState`, `ApplySelfShadowState`, `EnsureSelfShadowDefaultState`, `TryEvaluateSelfShadowAtFrame`.
  - `Mmd.UnityIntegration.MmdSelfShadowTarget`: `RefreshReceiverGate`, `DisableAllReceiverGates`.
  - `Mmd.UnityIntegration.MmdUnityPlaybackController`: `ApplyHumanoidRetargetNow`, `ConfigureFromPlaybackSourceIfAvailable`, `ConfigureFromRuntimeImporterPaths`, `ConfigureHumanoidRetarget`, `StartPlaybackIfRequested`.
- Removed obsolete APIs.
  - `Mmd.UnityIntegration.MmdSceneEnvironmentBinding`: `ApplySelfShadowToLight` (use `SelfShadowEnabled`), and `SelfShadowDistanceScale`, `SelfShadowMinDistance`, `SelfShadowMaxDistance`, `SelfShadowStrength`, `SelfShadowLightMode`, which had no effect (self-shadow no longer drives a Unity Light; the distance comes from VMD self-shadow keys). The serialized `selfShadowEnabled` field is unchanged.
  - `Mmd.UnityIntegration.MmdSceneSelfShadowApplyStatus`: `Applied` (use `Recorded`), `NoTargetLight`, and `UnsupportedLightType`. Self-shadow recording never returned the last two; check `Recorded` or `Disabled` instead.
  - `Mmd.Editor.MmdHumanoidSetupAssetBuilder`, including `GetDefaultSetupAssetPath` and `CreateHumanoidSetupAsset`. Reimport the PMX with Animation Type = Humanoid instead.
  - `MmdHumanoidSetupAsset.Initialize`. Reimport the PMX with Animation Type = Humanoid and use the imported Avatar and retarget mapping. Existing `MmdHumanoidSetupAsset` files still load, and the obsolete `MmdHumanoidSetupPreset` enum stays because it is the type of their serialized `setupPreset` field.
- Removed `Mmd.Editor.MmdPmxPrefabExporter.CreatePrefabWithFeedback`, which no menu or window called. Call `CreatePrefab(pmxAsset, GetDefaultPrefabPath(pmxAsset))` instead; it throws on failure and does not change the selection.
- `MmdUnityModelFactory.CreateExistingSkinnedModelInstance` and the other paths that rebind an existing mesh now throw `InvalidOperationException` with the validator's message for an invalid model, instead of an `AggregateException` that wrapped the same error four times.

### Added

- `MmdLivePhysicsFrameDiagnostics` reports the native physics tick of each Live frame in three new fields: `nativeInputDeltaTime` (the seconds passed to the tick), `nativeClampedDeltaTime` (the seconds added to the tick's fixed-step accumulator after its maximum-step clamp; not the simulated time, which follows the substep count) and `nativeAccumulatorTime` (the fixed-step remainder carried into the next frame, which can be slightly negative within single-precision epsilon). They are filled for both VMD and Humanoid Live playback, and are zero on a seed frame.

### Changed

- Faster PMX and VMD handling with identical results: building a model's rendering descriptor validates the model once instead of ten times (about 5x faster on large models), mesh splitting no longer allocates a string per index, and VMD reimports no longer hash the whole file (about 2.5x faster for large motions). Dropping an imported PMX into the scene reuses the imported mesh without rebuilding its full rendering descriptor (about 2.5x faster), and dropping the same PMX again reuses the model already parsed for it (on the largest test model, 770 ms to 25 ms). Starting native playback, including the first Timeline Evaluate, no longer computes a SHA256 of the whole PMX and VMD (for a 300,000-key VMD, about 250 ms to 32 ms).

- Updated the bundled Windows runtime and native pin to `mmd-anim` v0.5.7 (`ea8153cab0acd7df1eea787e50dac37dc0f6ada9`), from v0.5.3. ABI 3 is unchanged. VMD reimports scan large motions faster, because the native summary scan validates each bone and morph name once instead of on every key. Results can change in these cases:
  - Live physics: bones driven by Append no longer get the Append transform applied twice when physics writes them back, physics bones follow the completed Bullet solver pose without a one-substep delay, and PMX rigid bodies use the PMX rotation order (Ry * Rx * Rz) consistently.
  - VMD: when a VMD has duplicate keys for the same bone or morph and frame, the last one wins, and bone and morph names end at a line feed, as in MMD.
  - PMX 2.1: the native runtime reads flip and impulse morph payloads with their correct layouts. Native playback used to reject PMX models with impulse morphs and could misread the data after a flip morph.

- The PMX importer version is now 31, so existing PMX assets reimport once after updating and pick up the material changes in this release.

- Material transparency is now decided only from the PMX material alpha and the alpha of the diffuse texture over the used UVs. Material and texture names are no longer consulted: a material whose name or diffuse file name contains words such as "shadow", "shade", "影", "cheek", "blush", "頰", "ほほ" or "チーク" is no longer upgraded from alpha test to alpha blend.
  - Visual impact: only an opaque-alpha material whose texture scans as a hard cutout (mostly fully opaque texels with a few transparent ones) and whose name contains one of those words changes. It now renders as alpha test (Geometry queue, alpha clip) instead of alpha blend (Transparent queue after earlier materials). Materials with PMX alpha below 1, or whose texture scans as opaque or soft alpha, are unchanged. No material in the bundled fixtures or samples changes.

### Fixed

- After a PMX is reimported with new content, playback and Timeline rebinds through `MmdPmxAsset` use the new model. They used to keep the model parsed before the reimport.
- Humanoid Live playback no longer re-parses the PMX every frame after the model-only physics binding fails to build; it retries once after the scene is reconfigured or Live physics is re-enabled.
- `MmdUnityPlaybackController` teardown (`OnDisable` and resource release) no longer leaks the native Humanoid host pose session when a bone transform was destroyed, and restores the surviving bones.
- Pausing a controller that plays through the automatic worker keeps its Live physics state instead of reseeding physics on resume.
- A locked or corrupt texture no longer fails the whole runtime model build; it is reported as an unreadable or decode-failed texture and already decoded textures are released. Sphere and toon files holding PNG or JPEG data now decode.
- `MmdUnityModelFactory.CreateFromImportedHierarchy` no longer leaves the instantiated hierarchy or cloned materials behind when validation fails, and static hierarchies use the mesh of the renderer they bind.
- A material override with alpha below 1 and an alpha clip threshold but no explicit surface mode is now transparent without clipping on both the material and its URP binding.
- `MmdModelValidator` reports a missing `physics`, `physics.rigidbodies` or `physics.joints` as a validation error instead of throwing `NullReferenceException`.
- In Humanoid Live playback, `MmdLivePhysicsFrameDiagnostics.hostPoseCaptureMs` now reports the time spent retargeting the Humanoid pose into the physics input. It used to time an empty interval and was always close to zero.

## [0.5.1] - 2026-10-23

### Changed

- Added a per-clip Foot IK option for Humanoid Timeline playback in Play Mode; existing and converted VMD clips remain off by default.

- Updated the bundled Windows runtime and native pin to `mmd-anim` v0.5.3 (`7c626636ef75dfeca4d32771d1eebccc15441615`), retaining ABI 3 and adopting improved MMD IK iteration, fixed-axis, append, and rotation behavior.
- Consolidated native frame evaluation and material override descriptor updates.

### Fixed

- Preserved residual Humanoid Hips translation alongside Timeline root motion so the MMD display rig follows the animated body without sliding.

- Preserved vertical root motion from ordinary Humanoid clips without the converted VMD vertical-offset curve.
- Fixed frozen Humanoid Live physics during multi-track Timeline playback by using the owning Director's clock.
- Kept Physics Off and Timeline samples independent of evaluation order by clearing retained native IK history before each sample. Live physics retains history during forward playback and clears it on reset or reseed.
- Preserved Humanoid-driven bones through model-bound native host-rig evaluation and Live physics, with helper and IK evaluation using fresh parent-local host poses.
- Preserved fractional playback time during synchronous ticks.

### Known Limitations

- The platform, physics, Timeline blending, bake, and optional shader limitations listed for 0.5.0 remain unchanged. Native IK improvements do not guarantee full original-MMD parity.

## [0.5.0] - 2026-08-29

### Added

- Added a main-thread `PoseApplied` event after a playback route successfully applies a new pose.

### Changed

- Improved standalone Physics Off and Live performance in Play Mode, including scenes with multiple models.
- Improved Physics Off Timeline performance across multiple tracks and Playable Directors.
- Removed the manual `MmdMultiCharacterPlaybackGroup` setup; multi-model playback is now optimized automatically.
- Isolated background evaluation failures per controller, with clock rollback and retry on PMX/VMD reassignment, controller reconfiguration, explicit fast-runtime re-enable, or component re-enable.
- Consolidated PMX/VMD playback caches, source transactions, native setup, retry, and cleanup ownership so stale preload results are rejected and failed preloads remain retryable.
- Hardened project-relative model, texture, and MME normal-map resolution against escaped or junction-based paths while preserving custom material targets, mapper keywords, and compatible legacy material fallback.
- Updated the packaged Windows native runtime and `native/mmd-anim` pin to `mmd-anim` remote `main` commit `4a6334b` (v0.4.3 plus tooling-only follow-up commits), retaining runtime ABI version 3 and adopting the MMD-compatible IK rollback and bounded extreme-PMX effective-mass fixes.
- Strengthened local and GitHub release evidence to reject zero-test, incomplete, or unapproved skipped-test results, and pinned a deterministic C# whitespace baseline.

### Fixed

- Fixed parallel playback clocks so fixed-step playback advances through consecutive logical frames without duplicate/compensating-skip transitions.
- Fixed fractional standalone playback time being truncated after background evaluation, preserving 30 fps motion under 60 Hz updates.
- Fixed parallel playback poses being applied after the expected Unity `Update` phase, preserving same-frame consumers and pose notifications.
- Fixed stale PMX descriptors and VMD snapshots after source replacement, pending cleanup retry, playback-frame seed rollback, and Humanoid Timeline target cleanup.
- Fixed material-profile provenance and custom material state propagation across playback setup and material reapplication.

### Known Limitations

- Runtime evaluation requires the bundled native runtime; unavailable or incompatible native paths report diagnostics and do not fall back to the removed managed evaluator.
- macOS and Linux native binaries are not distributed in the package.
- Timeline random access keeps physics off; Live physics is limited to Play Mode forward playback.
- Raw VMD Timeline clips use deterministic hard-cut selection rather than weighted blending.
- Humanoid bake does not include Live physics, facial morphs, or native MMD IK/helper behavior.
- Automatic multi-model optimization requires controller-owned PMX/VMD sources. The Timeline performance improvement currently applies to Physics Off; Timeline Live Physics and Humanoid retarget input retain their existing behavior.
- The Unity Toon Shader adapter remains optional and conservative; it falls back to MMD Toon when UTS is absent or its shader schema is unsupported.

## [0.4.1] - 2026-08-12

### Added

- Added an optional Cinemachine camera binding for native VMD camera motion, including Timeline shot ownership and lens parity coverage without adding a core package dependency on Cinemachine.
- Added an advanced, bounded per-chain IK iteration override with fail-closed handling for unsupported Humanoid Physics Off combinations.
- Added opt-in phase-level Live Physics and Unity frame-apply diagnostics for attributing native, bridge, pose, morph, and material costs.

### Changed

- Evaluated Humanoid helper bones and Live Physics poses through the native host-pose session, preserving deterministic Timeline scrubbing and native MMD helper/IK behavior.
- Reused Live Physics sessions and frame buffers, avoided unchanged steady-frame revalidation, and split native host-frame timing into evaluation, output-copy, and physics-step phases.
- Replaced per-frame blend-shape bounds rebuilding with a conservative fixed renderer bound computed at import from skinning reach and acyclic group/flip morph contributions.
- Skipped inactive material-morph evaluation while preserving all-target, add, multiply, zero-reset, and external material-edit reapplication behavior.

### Fixed

- Fixed Humanoid Live Physics pose evaluation so native helper-bone and after-physics results are applied to the retargeted model.
- Fixed morph-heavy playback stalls and per-frame allocations caused by dynamic renderer-bounds rebuilding and inactive material evaluation.

### Known Limitations

- Runtime evaluation requires the bundled native runtime; unavailable or incompatible native paths report diagnostics and do not fall back to the removed managed evaluator.
- macOS and Linux native binaries are not distributed in the package.
- Timeline random access keeps physics off; Live physics is limited to Play Mode forward playback.
- Raw VMD Timeline clips use deterministic hard-cut selection rather than weighted blending.
- Humanoid bake does not include Live physics, facial morphs, or native MMD IK/helper behavior.
- The Unity Toon Shader adapter remains optional and conservative; it falls back to MMD Toon when UTS is absent or its shader schema is unsupported.

## [0.4.0] - 2026-08-04

### Added

- Added native VMD summary and raw-track readback for source-backed import and playback, including bone, morph, camera, light, and self-shadow channels.
- Added fail-closed diagnostics and contract coverage for native runtime unavailability, invalid motion bytes, ABI mismatch, and retained native-handle lifetime.

### Changed

- Routed source-backed PMX/VMD playback, Timeline evaluation, post-physics pose handoff, and Generic/Humanoid AnimationClip baking through the native `mmd-anim` runtime.
- Updated the packaged Windows native runtime and `native/mmd-anim` pin to `mmd-anim` `v0.4.0` / remote `main` commit `22e7d7b`, retaining runtime ABI version 3.
- Reduced fast-playback overhead by reusing native pose worksets and avoiding repeated per-frame source fingerprint scans.

### Fixed

- Fixed fast playback material preset rebinding and preserved the native post-physics pose handoff for deform-after-physics models.

### Removed

- Removed the obsolete managed VMD JSON parser/evaluator, source-less frame and trace evaluation stack, managed physics/IK/pose compatibility paths, legacy camera keyframe shims, and direct Timeline `ProcessFrame` compatibility path.
- Removed the legacy PMX buffer fallback; native parser failures now remain explicit instead of silently switching to a managed fallback.

### Known Limitations

- Runtime evaluation requires the bundled native runtime; unavailable or incompatible native paths report diagnostics and do not fall back to the removed managed evaluator.
- macOS and Linux native binaries are not distributed in the package.
- Timeline random access keeps physics off; Live physics is limited to Play Mode forward playback.
- Raw VMD Timeline clips use deterministic hard-cut selection rather than weighted blending.
- Humanoid bake does not include Live physics, facial morphs, or native MMD IK/helper behavior.
- The Unity Toon Shader adapter remains optional and conservative; it falls back to MMD Toon when UTS is absent or its shader schema is unsupported.

## [0.3.0] - 2026-07-30

### Added

- Added an opt-in MMD Toon Lit material profile with dedicated inspectors and authoring for shade colors, toon boundaries and bands, stylized specular, rim lighting, HDR emission, cutout surfaces, ambient SH, fog, realtime shadows, SSAO, and reflection probes.
- Added an optional Unity Toon Shader adapter sample with fail-closed shader capability diagnostics, custom material profile support, generated-material comparison coverage, and a self-contained demo scene.
- Added extensible material mapper/profile contracts, per-shader property targets, material-morph routing, unsupported-feature diagnostics, external PMX material extraction/remaps, and automatic MME normal-map import.
- Added a clean Unity 6000.0 LTS consumer compatibility gate.

### Changed

- Updated the packaged Windows native runtime and `native/mmd-anim` pin to `mmd-anim` `v0.3.3` / remote `main` commit `25c956d`, retaining runtime ABI version 3.
- Lowered the supported Unity floor to Unity 6000.0 LTS while retaining current Unity 6000.4 compatibility.
- Migrated reduced-pose consumption to the runtime-neutral ABI 3 curve contract and aligned Unity handedness/tangent conversion with the native source.
- Improved runtime throughput by reusing native playback sessions, compiled pose/IK topology, physics readback buffers, decoded textures, and unchanged material-morph state, while using the PMX geometry handle to reduce peak parser materialization.
- Extracted imported PMX materials beside the source asset and persisted them through Unity material remaps instead of embedding them in the generated prefab.

### Fixed

- Managed VMD sampling now uses MMD's registered interpolation layout and fixed-axis rotation projection when paired with a PMX model, matching the packaged native playback path.
- Fixed fast runtime playback for deform-after-physics bones and preserved Humanoid root height after Timeline evaluation.
- Fixed Toon Lit deferred/clustered-light routing, directional-light color, cast/received shadow policy, UTS alpha-cutout textures, public Toon texture rebinding, and MME normal-map import.
- Hardened performance report validation, Unity project guards, and missing Windows common-application-data environment initialization used by UPM.

### Removed

- Removed the experimental Editable Rig post-processing layer and its public authoring types.
- Removed unused PMX/VMD Inspector readiness helpers, the unconnected Generic AnimationClip parity verifier, and the SelfShadow RendererFeature setup warning UI.
- Removed automatic generated-model playback fallback, its transient runtime marker, and the public `allowRuntimeFallback` overload parameters; playback now requires a matching scene `SkinnedMeshRenderer`.

### Known Limitations

- macOS and Linux native binaries are not distributed in the package.
- Timeline random access keeps physics off; Live physics is limited to Play Mode forward playback.
- Raw VMD Timeline clips use deterministic hard-cut selection rather than weighted blending.
- Humanoid bake does not include Live physics, facial morphs, or native MMD IK/helper behavior.
- The Unity Toon Shader adapter remains optional and conservative; it falls back to MMD Toon when UTS is absent or its shader schema is unsupported.

## [0.2.0] - 2026-07-17

### Added

- Explicit Generic and Humanoid AnimationClip bake workflows for imported PMX/VMD assets, including frame-range controls, batched native sampling, sparse reduced curves, parity checks, and safe project-relative output paths.
- Humanoid bake round-trip coverage and Timeline authoring support that synchronizes directly assigned Humanoid clips to their AnimationClip duration.
- Bounded texture decoding and adversarial import coverage for PNG, JPEG, BMP, DDS, and TGA inputs.

### Changed

- Lowered the minimum supported Unity version to Unity 6000.0 LTS while retaining compatibility with current Unity 6000.4 editors.
- Humanoid AnimationClip bake now uses only the Avatar and retarget mapping persisted by PMX Humanoid import; the duplicate setup-asset workflow and creation UI have been removed. The obsolete `MmdHumanoidSetupAsset` type, preset enum, serialized field layout, original MonoScript GUID, and builder signatures remain as read-only/source-compatible bridges for existing assets and integrations. The builder no longer creates assets and instead directs callers to reimport with `Animation Type = Humanoid`.
- Live physics now uses the bundled `mmd-anim` Bullet runtime, with the package native runtime aligned to `mmd-anim` `v0.3.0` / remote `main` commit `c3a35e0`.
- PMX and VMD inspectors now expose a smaller, asset-focused action surface, and no-op importer settings and duplicate scene-action buttons have been removed.
- Imported playback reconfiguration now treats borrowed scene objects, preview visibility, SelfShadow targets, and transient runtime instances as explicit ownership boundaries.

### Fixed

- Unity launch scripts now restore missing Windows common-application-data environment values before starting UPM, avoiding misleading local-package `path ... undefined` failures.
- Generic and Humanoid AnimationClip writers reject oversized dense bake ranges before allocating unbounded managed key buffers, and failed Humanoid writes now release unreturned clips.
- Generic sparse AnimationClip bake now preserves Unity coordinate conversion and accepts Euler rotation curves in parity checks.
- Humanoid AnimationClip bake now preserves frame-wise body pose and root-motion fidelity.
- PMX importer failures roll back generated Unity objects instead of leaving partial imported state.
- Runtime texture references are sandboxed to approved asset roots, and oversized or malformed texture inputs are rejected before unbounded decode allocation.
- Playback rebind paths restore borrowed scene state and dispose owned runtime instances.
- PMX draw-edge materials render outlines again after the material-policy refactor.

### Known Limitations

- macOS and Linux native binaries are not distributed in the package.
- Timeline random access keeps physics off; Live physics is limited to Play Mode forward playback.
- Raw VMD Timeline clips use deterministic hard-cut selection rather than weighted blending.
- Humanoid bake does not include Live physics, facial morphs, or native MMD IK/helper behavior.

## [0.1.3] - 2026-07-11

### Added

- Release Gate v2 with golden-path coverage, local-asset preflight, and packaged-native parity reporting.
- URP Lit material conversion with per-material PBR overrides, MME `.fx` / `.emd` mapping, and conventional normal/roughness/metallic/AO texture discovery.
- Basic Playback Timeline smoke coverage and explicit Humanoid clip-bake readiness diagnostics.

### Changed

- Native runtime package binary and submodule are aligned with `mmd-anim` remote `main` commit `d82a022` while retaining runtime ABI version 2.
- VMD Timeline overlaps use deterministic single-winner arbitration; weighted pose blending is not advertised.
- Runtime, Timeline, editable-rig, morph, and Live-physics tests now use native-backed fixtures across the release path.
- SelfShadow setup diagnostics and troubleshooting now distinguish static RendererFeature readiness from runtime binding/pass state.

### Fixed

- DX12 SelfShadow receiver toggling no longer corrupts instancing-buffer rendering.
- PlayMode fixtures provide the native PMX/VMD source bytes required by current runtime evaluation.

### Known Limitations

- macOS and Linux native binaries are not distributed in the package.
- Timeline random access keeps physics off; Live physics is limited to Play Mode forward playback.
- Raw VMD Timeline clips use deterministic hard-cut selection rather than weighted blending.

## [0.1.2] - 2026-07-04

### Added

- MMD SelfShadow rendering path with dedicated URP RendererFeature, character bounds collection, scene binding state, R32F map sampling, and diagnostics.
- Runtime Verification viewer mode for fixture-manifest-driven PMX/VMD playback case switching.
- VMD camera/light native track sampling through the `mmd-anim` v0.1.9 runtime surface.
- PMX scene placement now instantiates the imported prefab hierarchy path instead of rebuilding a separate scene hierarchy.
- Public SelfShadow setup and troubleshooting documentation.

### Changed

- MMD toon materials no longer receive Unity/URP standard main-light shadows as their character self-shadow source; MMD SelfShadow is explicit and isolated from scene-wide lighting mutation.
- Native runtime package binary is aligned with `native/mmd-anim` v0.1.9.
- Backface-culled materials keep outline visibility disabled to match culling policy.

### Known Limitations

- SelfShadow visual parity is still a fidelity backlog item; it is not a release blocker for the PMX -> Scene -> VMD Timeline -> Play Mode golden path.
- macOS and Linux native binaries are not distributed.
- Timeline random access keeps physics off; Physics Cache is not implemented.

## [0.1.1] - 2026-06-26

### Added

- Basic Playback sample now includes redistributable PMX/VMD assets for the release golden path.
- URP outline rendering is exposed through `MmdOutlineRendererFeature`, with release readiness surfaced by the PMX inspector.
- Runtime Verification sample is listed in package metadata for direct PMX/VMD parse, playback, Timeline drive, and JSON diagnostics.

### Changed

- Package metadata now declares the URP dependency required by the release rendering path.
- README roadmap now treats Humanoid AnimationClip bake and outline RendererFeature as existing release surfaces, not future work.

## [0.1.0] - 2026-06-22

### Added

- PMX import and scene placement through Unity asset workflows.
- VMD import and Timeline clip workflow.
- VMD camera and directional light runtime binding.
- Play Mode forward playback with Live physics on Windows x86_64.
- Edit Mode Timeline scrub as animation-only random access with physics off.
- URP baseline toon rendering, alpha handling, texture diagnostics, and material order handoff.
- Default PMX import scale of 0.1 for human-friendly meter-scale models, with import-scale-aware Live physics and VMD camera framing.
- Humanoid rig setup at import (Animator plus a persistent proxy control rig) with retargeted playback that drives the real MMD bones and append (付与) transforms and steps Live physics.
- Unified MmdHumanoidAnimationTrack: a single Timeline track poses the Humanoid avatar and drives the native MMD model via retarget side-effect, replacing the former two-track setup.
- Explicit Humanoid AnimationClip bake path when PMX, VMD, and imported Humanoid prerequisites are ready.
- Windows x86_64 packaged native runtime binaries (mmd-anim v0.1.5).

### Known Limitations

- macOS and Linux native binaries are not distributed.
- Timeline random access keeps physics off; Physics Cache is not implemented.
- Humanoid bridge covers retarget, Timeline scrub, and Live physics; advanced features (IK override, runtime rig swap) and rayMMD compatibility, broad export workflows, experimental physics backends, and Compute Skinning are future work.
- Third-party PMX / VMD / texture / motion / audio / capture assets are not redistributed.

