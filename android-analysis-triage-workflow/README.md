# Android Analysis Triage Workflow

This folder contains the **Android Analysis Triage Workflow** plugin, version `0.3.2`, by `midnightcomms`. Its marketplace descriptor is at [`../.agents/plugins/marketplace.json`](../.agents/plugins/marketplace.json), and the ready-to-share archive is [`../android-analysis-triage-workflow-0.3.2.zip`](../android-analysis-triage-workflow-0.3.2.zip).

Keep only the ZIP for the version declared in `plugin.json`. After updating the plugin source and its matching skill version, run `python3 ../scripts/package_latest_plugin.py`; it rebuilds the current archive and removes older versioned ZIPs. Commit the ZIP addition and deletions with the source changes. The GitHub workflow runs `python3 scripts/package_latest_plugin.py --check` on pushes and pull requests to reject stale or mismatched archives.

To add the Git-backed marketplace and install the plugin with Codex CLI:

```bash
codex plugin marketplace add midnightcomms/codex-skills --ref main
codex plugin add android-analysis-triage-workflow@midnightcomms-codex-skills
```

Provide the Android package name when invoking the skill:

> Analyze this APK for package `com.example.app` using `$android-analysis-triage-workflow`.

The workflow checks the package name against the APK manifest, then guides evidence-led static analysis of code, permissions, native libraries, and URL literals. A full triage also selects the latest stable Google system image for the manifest target API, boots Android inside a disposable analysis VM with app egress blocked, starts a Tor/Privoxy Docker gateway after boot verification, checks that traffic fails closed, and observes the app for five minutes. It snapshots writable Android files before installation and after observation, hashes and lists created, modified, or deleted files, and looks up the APK and created-file hashes in VirusTotal. Every report opens with a full local dashboard for file identity, reputation, technical indicators, and behavior status, with explicit gaps for unrun phases. The handoff includes image hashes, runtime logs, the full file-change inventory, and VirusTotal results.

The skill does not bundle the command-line tools or a VM. VirusTotal enrichment requires the separately connected VirusTotal plugin and uses existing-report lookups only; it never uploads files for this step. See the [toolchain and fallback matrix](skills/android-analysis-triage-workflow/references/toolchain.md), [isolated dynamic runbook](skills/android-analysis-triage-workflow/references/dynamic-run.md), and [file-change/lookup procedure](skills/android-analysis-triage-workflow/references/filesystem-and-virustotal.md) before use. If isolation or routing cannot be verified, the skill records the dynamic phase as blocked and does not install the app.

When running under a Codex command sandbox, follow the [sandbox runtime preflight](skills/android-analysis-triage-workflow/references/codex-sandbox-runtime.md): an ADB listener or Docker socket denial may be a task-sandbox restriction. Retry narrow diagnostics through approved escalation, then verify the emulator, VM, and gateway separately. Socket access alone does not make a dynamic APK run safe or operational.

