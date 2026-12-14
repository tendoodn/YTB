# YTB — R01 SOURCE AUDIT / RECOVERY
Date: 2026-12-14 (Vietnam)
Owner goal: personal Android TV app for parents; no commercial distribution; lightweight and stable. FREE ONLY.
Upstream: reisxd/TizenTubeCobalt v2.0.3, tag resolves to 9809b5aae6d820c852bc6cf7095304fb1c92f31a.
Same exact commit is reachable in tendoodn/YTB (local tag absent at audit). Baseline tree 255449c99949680f0849363da565d8818d7a6318.
Owner main at audit: 295b61e59a11716d0e2050a018b0ae7ac2b90c90; compare baseline...main ahead 1, behind 0. Do not reset or modify main.
Development branch: dev/ytb-family-lite, created from exact baseline.
Status: targeted source inventory completed; dependency closure / compile / device tests NOT RUN. BUILD HOLD. No APK produced.

## Source evidence (baseline)
- README.md f42241f2ac8da964fb5eaab3d58189cc114e4ba0 describes Cobalt runtime and upstream app.
- DEPS 4358d969c0935355109f6876e3d276c5eb20b0c5: Android checkout false by default, Android SDK packages via CIPD, public and optional internal dependency paths. Full sync unverified.
- cobalt/android/BUILD.gn e924ec173f1cd8a9d0c3869c288224a02a320dc0: manifest generated from shell template; package io.gh.reisxd.tizentube.cobalt; Java resources separate; native/Java media interfaces.
- cobalt/shell/android/shell_apk/AndroidManifest.xml.jinja2 a3191cc548549a3c8a618b5fdf2b146da7bf8e72: TizenTube label, @mipmap/ic_app, @drawable/app_banner, LEANBACK_LAUNCHER; development shell explicitly debuggable=true; REQUEST_INSTALL_PACKAGES and QUERY_ALL_PACKAGES present. Audit their consumers before changing; do not expose debug/override features in family release.
- cobalt/shell/android/BUILD.gn f9ac050061508b7c9f4a59b2865805e572375efa: density-specific banner resources. cobalt/android/apk/app/src/app/assets/web/cobalt_logo_1024.png exists; audit usage before replacement.
- cobalt/build/configs/android-arm/args.gn 61f94d8bd23616fa24654febe030dc8fb74d2434 and android-arm64/args.gn f7ad5fb77f6226250fb0c6b8d176b45b86c9526e import android_common.gn and set arm / arm64. android_common.gn 051070c8284aaddd8638c1290107332c66f7e026 keeps OpenSL ES microphone fallback; preserve.
- .github/config/android-arm.json 334ccc806647d93387c7ee86d7aac0bd706fb7e4 and android-arm64.json bf647739d041d0b3225b03288eb1b9e5487d3f65: test root //cobalt/android:cobalt_apk; CI uses device pools/internal tests. Not proof fork can build.
- .github/workflows/android_27.lts.yaml a0a78b75a2a1460fa33609e6166b2e054b9de7cd: PR/push targets 27.lts plus manual dispatch. main.yaml 30a1574b2fd3ab348cf5fd85e0f5adc7fc51dc4f defaults to self-hosted runners when platform config lacks override. Do not assume upstream runner or credentials available. Do not trigger CI or request paid infrastructure.
- cobalt/android/oom_intervention/oom_intervention_config.cc 4bda7daf21153ec80338d2a06ea3094f0c8c7432: existing OOM protection; V8 purge disabled to avoid freezes; preserve.
- cobalt/doc/memory_tuning.md 297a7e4594a91f81766c2a8701ac958eb5253de8 and performance_tuning.md 0fa03572ab64a167af36225d50586b4d885fee92 describe AutoMem and gold builds. These docs may include legacy engine guidance: verify active call sites on this exact Android target before using flags. No speculative RAM caps or global FPS throttling.
- cobalt/browser/h5vcc_updater/h5vcc_updater_sideloading_impl.cc 091b134dfa1175ed405bfb61ed715d6d268e0249 is an Evergreen/sideloading interface, not proven to be the TizenTube Android updater. Trace actual update callers before removal.
- starboard/android/shared contains MediaCodec, audio, DRM, buffer, graphics and device support. Preserve playback, audio sync, hardware capability checks and security.

## Plan and gates
R02: inventory package ID references across GN, manifest, Java, JNI, FileProvider, permissions, intents, update and cast integrations; use distinct family package (proposed io.github.tendoodn.ytb, not yet assigned). Label YouTube per owner for personal use; red/white play-style artwork, separate unofficial identity in app details, do not present as official or publish branded APK. Preserve upstream notices and all applicable third-party licenses. Audit actual launcher icon/banner/splash files, replace all applicable densities in one scoped patch; preserve update compatibility with own signing key. Never store private signing keys in public repo.
R03: trace app-specific auto-update, notification and startup network/timer callers; disable app version auto-updates and popups without weakening TLS, sandbox, security updates policy, or disabling OOM/lifecycle safeguards. Preserve D-pad, voice, Google login, playback, captions, accessibility and language. Keep feature removal reversible.
R04/R05: gold build, target-specific performance only after build path proof; baseline measure first. Prefer existing memory pressure/lifecycle mechanisms, hardware decode, bounded cache if active and evidenced; adaptive profile based on device capability, not forced quality or unsupported codecs.
R06/R07: dependency/build preflight, native smoke + regression, ARM32 and ARM64 APK, sign locally, device acceptance. No paid runners, no upstream modifications, no cloud services, no merge main, no automatic CI triggers.
Acceptance: same TV, same content and network, baseline vs candidate; 5 cold starts (am start -W), total app-process PSS via dumpsys meminfo including renderer subprocesses, CPU idle/playback, dropped frames, 30-min and 2-hour playback, D-pad focus/back/home, voice, account/login, subtitles, audio, suspend/resume, low memory, install/update with same signing cert. Record device model, OS, ABI, RAM, APK SHA256 and log. No target percentages asserted as achieved.
R01 evidence: GitHub ref, commit, compare, directory and file reads; no runtime test results. This checkpoint is documentation only; no application code changes.

## Next-session handoff prompt
YTB — R02 / IDENTITY & BUILD PREFLIGHT
MODE: HIGHEST AVAILABLE. Repository tendoodn/YTB; branch dev/ytb-family-lite; read current HEAD and YTB_CHECKPOINT.md. Baseline 9809b5aae6d820c852bc6cf7095304fb1c92f31a. Preserve main. FREE ONLY; BUILD HOLD until dependency/runner feasibility and owner build decision; no Actions trigger, no paid resources, no secret exposure, no public branded release.
Read actual GN/manifest/resources and all package ID callsites. Implement scoped identity changes and a static regression inventory, preserve playback/voice/D-pad/login; do not blindly change Java namespace or JNI. Trace update code separately for R03. Commit only verified patch on dev branch with exact SHA, changed paths, test/log evidence, blockers, updated checkpoint and next-session prompt. No claim of build or TV acceptance until actual evidence.

## R02 — identity candidate / 2026-12-14
Parent ec56b731f1d10e1f989eb772f6da25ccf18d88be. Package candidate io.github.tendoodn.ytb, display YouTube, original red/white launcher icon and YTB banner artwork across 5 densities, DIAL friendly name YTB. Source static checks only. Read ytb/R02-IDENTITY.md and ytb/evidence/R02-static.json; exact current HEAD via GitHub branch readback. Full repository grep, splash audit, build/toolchain, release signing/debug gates remain OPEN. No APK / no CI / no merge / no device QA. R03 recovery: read actual HEAD, complete package/splash trace, then app-specific updater and notification source work; preserve engine, media, D-pad, voice, login and security. FREE ONLY, BUILD HOLD, no Actions. Commit evidence and next prompt.
