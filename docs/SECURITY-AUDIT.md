# Security Audit Report — RuView Repository

**Date:** 2026-03-23  
**Scope:** Full codebase audit for malicious code, spyware, and data exfiltration vectors  
**Repository:** TuggleDigital/RuView  
**Overall Verdict:** ✅ **SAFE — No malicious code, spyware, or unauthorized data exfiltration detected**

---

## Executive Summary

A comprehensive security audit was performed across the entire RuView codebase, covering:
- **Python v1 source** (API, services, core, hardware, database, middleware, config, models, sensing, tasks, commands)
- **UI** (web components, services, config, utils, observatory, pose-fusion WASM)
- **Mobile app** (React Native/Expo — services, stores, screens, config)
- **Shell scripts** (deploy.sh, install.sh, verify, 8+ scripts in scripts/)
- **Python scripts** (10 utility scripts in scripts/)
- **Docker configuration** (Dockerfiles, docker-compose.yml)
- **GitHub Actions** (8 CI/CD workflows)
- **Rust workspace** (19 crates)
- **Firmware** (ESP32 C firmware)
- **Dependencies** (requirements.txt, pyproject.toml, package.json)
- **Configuration files** (.mcp.json, example.env, Makefile)

**No malicious code, spyware, unauthorized telemetry, crypto mining, reverse shells, or data exfiltration mechanisms were found.**

---

## Detailed Findings

### 1. External Network Connections

All external network calls in the codebase are **legitimate** and serve the application's purpose:

| Location | Purpose | Destination | Verdict |
|----------|---------|-------------|---------|
| SSH (asyncssh) in `v1/src/hardware/router_interface.py` | Collect WiFi CSI data from routers | User-configured local router IPs | ✅ SAFE |
| WebSocket in `v1/src/api/websocket/` | Stream pose data to connected UI clients | localhost (configurable) | ✅ SAFE |
| HTTP API (FastAPI) in `v1/src/api/` | Serve REST endpoints | localhost:8000 | ✅ SAFE |
| Serial port in `scripts/mmwave_fusion_bridge.py` | Read mmWave sensor data | Local COM ports | ✅ SAFE |
| HTTP in `scripts/esp32_wasm_test.py` | Test ESP32 WASM modules | User-specified device IP | ✅ SAFE |
| Redis/PostgreSQL in `v1/src/database/` | Data persistence | Configured database hosts | ✅ SAFE |

### 2. CDN Dependencies (External Script Loads)

The following external CDN scripts are loaded in the UI. These are **not data exfiltration** but represent a **supply chain risk** if the CDN is compromised. `crossorigin="anonymous"` has been added to prevent credential leakage to CDN origins.

| File | CDN URL | Library | Risk |
|------|---------|---------|------|
| `ui/components/SensingTab.js:149` | `cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js` | Three.js | ⚠️ Low |
| `ui/viz.html:88-91` | `unpkg.com/three@0.160.0/build/three.min.js` | Three.js | ⚠️ Low |
| `ui/viz.html:89` | `unpkg.com/three@0.160.0/examples/js/controls/OrbitControls.js` | OrbitControls | ⚠️ Low |
| `ui/viz.html:91` | `unpkg.com/stats.js@0.17.0/build/stats.min.js` | Stats.js | ⚠️ Low |
| `ui/observatory.html:332-333` | `unpkg.com/three@0.160.0/build/three.module.js` (importmap) | Three.js | ⚠️ Low |
| `ui/mobile/.../gaussian-splats.html:34-35` | `cdnjs.cloudflare.com/ajax/libs/three.js/r165/three.min.js` | Three.js | ⚠️ Low |

**Recommendation:** Add Subresource Integrity (SRI) `integrity` hashes to all CDN `<script>` tags before production deployment. See [Remediation](#remediation-actions) below.

### 3. External Images

| File | URL | Purpose | Verdict |
|------|-----|---------|---------|
| `ui/index.html:319` | `pplx-res.cloudinary.com/image/upload/...` | Architecture diagram | ✅ SAFE (static image) |
| `ui/index.html:357` | `pplx-res.cloudinary.com/image/upload/...` | Performance chart | ✅ SAFE (static image) |

These are documentation images hosted on Cloudinary. They do not execute code or transmit data.

### 4. Data Collection & Telemetry

| Category | Found | Details |
|----------|-------|---------|
| Third-party analytics (Google Analytics, Mixpanel, Segment, Amplitude) | ❌ None | No analytics SDKs |
| Tracking pixels / beacons | ❌ None | No `sendBeacon`, tracking pixels, or fingerprinting |
| Error reporting (Sentry, Bugsnag, Datadog, New Relic) | ❌ None | No third-party error reporting |
| Crypto mining (CoinHive, Stratum) | ❌ None | No mining code |

### 5. Code Execution Safety

| Pattern | Found | Context | Verdict |
|---------|-------|---------|---------|
| `eval()` / `.eval()` | Yes | PyTorch `model.eval()` — sets model to inference mode | ✅ SAFE |
| `exec()` | No | — | ✅ SAFE |
| `__import__()` | Yes | `v1/src/__init__.py` — dependency availability check | ✅ SAFE |
| `subprocess.*` | Yes | Hardcoded commands (netsh, iw, esptool, idf.py) with list args | ✅ SAFE |
| `Function()` | No (in app code) | Only in WASM runtime bindings | ✅ SAFE |
| `navigator.mediaDevices` | Yes | `ui/pose-fusion/js/video-capture.js` — webcam for pose estimation | ✅ SAFE (expected) |

### 6. Authentication & Authorization

| Feature | Status | Location |
|---------|--------|----------|
| JWT Authentication | ✅ Implemented | `v1/src/api/middleware/auth.py` |
| Rate Limiting | ✅ Implemented | `v1/src/api/middleware/rate_limit.py` |
| CORS Middleware | ✅ Implemented | `v1/src/api/main.py` |
| Security Headers (CSP, X-Frame-Options, etc.) | ✅ Implemented | `v1/src/api/middleware/auth.py` |
| TrustedHost Middleware | ✅ Available (production) | `v1/src/api/main.py` |

### 7. Secrets Management

| Item | Status | Details |
|------|--------|---------|
| Hardcoded API keys | ❌ None found | All secrets via environment variables |
| `.env` files committed | ❌ No | `.env` in `.gitignore`; only `example.env` template |
| `example.env` | ✅ Safe | Contains placeholder values with "change for production" warnings |
| GitHub Actions secrets | ✅ Properly scoped | Uses `${{ secrets.* }}` pattern |

### 8. Shell Scripts

All 12 shell scripts and 10 Python scripts were audited:

| Script | Purpose | External Calls | Verdict |
|--------|---------|---------------|---------|
| `deploy.sh` | AWS/K8s deployment | Standard cloud CLI tools | ✅ SAFE |
| `install.sh` | Installation wizard | Package managers only | ✅ SAFE |
| `verify` | Proof verification | None — local only | ✅ SAFE |
| `scripts/generate-witness-bundle.sh` | Audit bundle | None — local hashing | ✅ SAFE |
| `scripts/install-qemu.sh` | QEMU setup | `github.com/espressif/qemu.git` (official) | ✅ SAFE |
| `scripts/qemu-*.sh` (4 files) | Firmware testing | None — local QEMU | ✅ SAFE |
| `ui/start-ui.sh` | UI HTTP server | None — `python -m http.server` | ✅ SAFE |
| `ui/pose-fusion/build.sh` | WASM build | None — local wasm-pack | ✅ SAFE |
| `scripts/*.py` (10 files) | Utility scripts | Local files/sockets only | ✅ SAFE |

### 9. Docker Configuration

| Component | Base Image | Verdict |
|-----------|-----------|---------|
| `Dockerfile.python` | `python:3.11-slim-bookworm` (official) | ✅ SAFE |
| `Dockerfile.rust` | `rust:1.85-bookworm` → `debian:bookworm-slim` (multi-stage) | ✅ SAFE |
| `docker-compose.yml` | Only necessary ports exposed | ✅ SAFE |

### 10. GitHub Actions Workflows

All 8 workflows use verified/official actions:
- `actions/checkout@v4`, `actions/setup-python@v5` (GitHub official)
- `docker/setup-buildx-action@v3`, `docker/build-push-action@v5` (Docker official)
- `aquasecurity/trivy-action@master` (Aqua Security — trusted)
- `codecov/codecov-action@v4` (Codecov — trusted)
- `returntocorp/semgrep-action@v1` (Semgrep — trusted)

No secrets are leaked in logs. No data sent to untrusted third parties.

### 11. Dependencies

Python dependencies in `requirements.txt` and `pyproject.toml` are all **legitimate, well-known packages** from PyPI:
- numpy, scipy, torch, torchvision, fastapi, uvicorn, sqlalchemy, asyncssh, etc.
- No typosquatted or suspicious packages detected
- Security tools included: bandit, safety

---

## Remediation Actions

### Completed in This Audit

1. **Added `crossorigin="anonymous"` to CDN script tags** — Prevents browser from sending cookies/credentials to CDN origins:
   - `ui/viz.html` — Three.js, OrbitControls, Stats.js script tags
   - `ui/mobile/src/assets/webview/gaussian-splats.html` — Three.js, OrbitControls script tags
   - `ui/components/SensingTab.js` — Dynamic Three.js script element

### Recommended Before Production

1. **Add SRI hashes to CDN scripts** (**CodeQL: js/functionality-from-untrusted-source**) — Compute and add `integrity="sha384-..."` attributes to all CDN `<script>` tags. The `crossorigin="anonymous"` attribute has been added as a prerequisite. Generate hashes with:
   ```bash
   curl -s <CDN_URL> | openssl dgst -sha384 -binary | openssl base64 -A
   # Prepend "sha384-" to the result for the integrity attribute
   ```
   Files requiring SRI hashes:
   - `ui/viz.html` (3 scripts: Three.js, OrbitControls, Stats.js)
   - `ui/mobile/src/assets/webview/gaussian-splats.html` (2 scripts: Three.js, OrbitControls)
   - `ui/components/SensingTab.js` (1 dynamically loaded script: Three.js)
   - `ui/observatory.html` (importmap — note: SRI not yet supported for importmaps by browsers)

2. **Restrict development defaults for production**:
   - Set `ENVIRONMENT=production`
   - Set `DEBUG=false`
   - Restrict `CORS_ORIGINS` to specific domains
   - Enable `ENABLE_AUTHENTICATION=true`
   - Enable `ENABLE_RATE_LIMITING=true`
   - Generate strong `SECRET_KEY`

3. **Consider bundling Three.js locally** — Eliminates CDN dependency entirely for air-gapped or high-security deployments.

4. **Pin GitHub Actions to commit SHAs** — Instead of `@v4` tags, pin to specific commit hashes for supply chain hardening.

---

## Conclusion

The RuView codebase is a **legitimate WiFi-based human pose estimation system** with no evidence of malicious code, spyware, or unauthorized data exfiltration. The application collects WiFi Channel State Information (CSI) from local routers, processes it through neural networks for pose estimation, and serves results via a local API. All network communication is properly scoped to the local deployment environment. The codebase includes appropriate security controls (authentication, rate limiting, CORS, security headers) and comprehensive CI/CD security scanning.
