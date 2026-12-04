# Case presentation and execution-trace guide

Use this reference for **every report** produced with the Android triage skill. The full local dashboard is the primary report view, backed by a maintained evidence-linked text report and, where useful, a rendered HTML narrative. Adapt the analysis depth to the delivered APK and requested scope. A static case still needs a full dashboard: show the behavior section with an explicit unrun state and the concrete reason rather than inventing observations.

## Keep one evidence source of truth

Place the original APK or split set and derived evidence under a case directory with stable paths. Useful groups are `evidence/` for raw tool output and inventories, `compiled/` for extracted DEX/native artifacts, `decompiled/` for reconstructed source, `decrypted/` for validated decoded outputs, `assets/` for icon/diagrams, and `scripts/` for reproducible transforms and renderers. Keep a maintained text report (for example `report.md`) and generate its HTML view from that source. A deeper trace can have its own maintained `walkthrough.md` and generated `walkthrough.html`. The layout is a convention, not a reason to create empty directories.

For every conclusion, preserve the exact original bytes, SHA-256, package/version/split identity, tool command/version, output path, and a method, line, offset, or manifest component. Record failure logs and unresolved methods. Reconstructed Java is a guide to bytecode, especially when obfuscation creates invalid branches or JADX leaves a method undecoded.

## Acquisition and trust analysis

When the user supplies a download page or APK URL, save the response chain and distinguish the original page from the final APK source. If JavaScript performs a redirect, retain the relevant script and decode only the transformations needed to explain it. Record each host and byte hash; do not conflate a suspicious distributor with malicious code inside a signed APK. Check whether the distributor hostnames or filename occur in decompressed APK entries, and label a negative string scan as a plaintext-only finding.

Verify APK signatures and record the certificate fingerprint. If assessing claimed publisher identity, compare the fingerprint to an authoritative publisher-controlled source when available; a valid signature or familiar package name alone does not authenticate a download site. Query existing hash reputation when relevant, report detections, non-verdicts, failures, and analysis time, and do not treat zero detections as proof of safety. Follow the main skill's VirusTotal lookup-only rule; do not upload an APK just to complete a report.

## Static reconstruction that supports a detailed walkthrough

Build an explicit, linked call map in this order where the evidence permits:

1. Manifest application, providers, exported launcher, deep-link intent filters, permissions, backup/network policy, and process declarations.
2. `Application` constructor, `attachBaseContext`, generated injection superclass, base `onCreate`, process gates, and module registration.
3. Named startup tasks, their prerequisites, process scope, and exact task callbacks. Represent dependencies as a graph; do not invent serial timing from registration order.
4. Launcher Activity lifecycle, splash conditions, route transition, home Activity/fragment host, saved mode or account state, and alternate external-link entry paths.
5. Network initialization, base URL/DNS configuration, Retrofit interface methods, client/interceptor construction, request signing/encryption, response decryption, retry, and native calls. Separate configured headers from headers proven on the wire.
6. Feature flows such as market data, orders, portfolio, withdrawals, wallet, DApp, and DEX. For each endpoint, capture HTTP method, relative path, query names, header annotations, typed request body, and where possible the caller/UI trigger. A Retrofit declaration alone is a **request contract**, not evidence of an invocation.
7. Native libraries and opaque resources relevant to the path. Map Java native declarations and load sites to JNI/export evidence. Scan every ABI library with radare2; if a packaged library is encoded, identify its decoder, recover it offline when feasible, validate the output format/architecture, and scan the recovered file too. Search for extra DEX by magic/structure rather than extension alone. Keep unresolved encrypted assets as unresolved.

Use four evidence labels in prose or tables: **observed runtime**, **confirmed static call edge**, **conditional static path**, and **declared interface/packaged capability**. State when a decompiler failure prevents exact routing. A first-launch narrative must not say “the app sends X to host Y” unless a trace or a fully supported direct call establishes it. If only static code exists, give the strongest defensible shape: for example `GET /path?parameter=<caller value>` or `POST /path` with a named request model, then explain conditional middleware and unknown runtime values. Keep illustrative values plainly marked as examples. For actual runtime traffic, state the device image, account state, user action, timestamp, final host/method/path, and capture source.

## Report and visual format

For every case report, maintain an evidence-linked Markdown source and create the full local dashboard described below. A rendered HTML narrative provides the longer explanation. The top panel has the APK's **actual extracted app icon**, package, version, SHA-256, static/dynamic scope, and links to the narrative, deeper walkthrough when present, explorer when present, and raw evidence. Follow with a short assessment, acquisition/signature facts, manifest/permissions, architecture and flow diagram, native/resource findings, reputation, limitations, and next checks. Diagrams should distinguish normal launch, external intents, feature branches, and network middleware, and mark all unobserved arrows as reconstruction.

**Dashboard default:** Build the complete VirusTotal-like local view for every report, with navigable sections for overview/assessment, reputation and detection breakdown, APK/signing details, DEX/native/resource findings, indicators and permissions, and behavior. Include file identity and hash, acquisition provenance, signature status, component/capability summary, a flow diagram, and direct evidence links. Keep reputation and static capability visually separate from observed behavior. If a phase is unperformed or a source is unavailable, retain its section and display an explicit status, reason, and evidence gap. The dashboard is the link to lead with in the final handoff; the narrative report and raw evidence remain accessible from it.

When requested, add an interactive APK explorer with three distinct views: original archive entries, reconstructed source, and validated decrypted outputs. Useful interactions are tree navigation, filename/class search, a DEX class index, on-demand single-class decompilation for a bounded JADX workflow, and text/hex/image/metadata previews. Preserve the original artifact and limit any server to local read-only serving except an explicit on-demand reconstruction action. Constrain requested paths to the case directory. Do not imply that a decompiled tree is a lossless Android Studio project.

For a class-by-class walkthrough, use a timeline followed by the startup dependency table, request-construction pipeline, feature API tables, native/resource edges, and an uncertainty section. Link class names directly to reconstructed files and mention method names and line numbers in nearby text. Explain the *first network send* separately: either identify it from a runtime trace or say that static initialization and endpoint annotations cannot establish its host, order, payload, or whether it happened.

## Make every link work

Self-contained HTML should embed the icon and diagrams or serve them from the same local origin; avoid remote CDN dependencies for the case view. If the report links to local evidence, map workspace file paths to URLs accepted by the local case server. Keep a single mapping rule across report, walkthrough, dashboard, and explorer. Serve `.html` views explicitly, and raw source/evidence files as text or downloads according to type.

Before delivery, parse the generated HTML and verify every local `href` and image target. Confirm navigation anchors exist. Start the loopback server if the view depends on it, then request the report, dashboard, explorer, walkthrough, and representative cited source/evidence URLs and confirm successful responses. A link to a filesystem path may work in a workspace viewer yet fail in the browser; check both contexts that the user will use. Report remaining unreachable links rather than assuming the renderer corrected them.
