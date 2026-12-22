---
name: upgrade-ollama-runtime
description: Upgrade Ollama runtime versions consistently across a target project by discovering current server/client/model declarations, selecting a supported target version, updating required references, and validating startup, model loading, inference, and project checks.
---

# Upgrade Ollama Runtime

Use this skill to upgrade the Ollama runtime version in any project that runs or integrates with Ollama.

## Inputs

- **Target project**: Path or repository containing Ollama runtime declarations.
- **Target runtime version**: Specific Ollama version tag (for example `0.6.5`), or `latest-stable` to resolve the newest non-prerelease release.

## 1. Discover Current Runtime Declarations

Scan the target project for all Ollama runtime, client, model, and configuration references:

- **Container / Devfile definitions**: `devfile.yaml`, `.devfile.yaml`, `Dockerfile*`, `Containerfile*`, `compose*.yml`, `docker-compose*.yml`, Kubernetes/Helm manifests (`image:.*ollama/ollama`).
- **System / script installers**: Shell scripts, Makefiles, CI workflows (`.github/workflows/**`), or package manifests installing the `ollama` binary or service.
- **Client SDKs and integrations**: `package.json` (`ollama`, `@continuedev/*`), `pyproject.toml` / `requirements*.txt` (`ollama`), `go.mod` (`github.com/ollama/ollama`), or IDE/assistant configs (for example `continue-config.json`).
- **Model commands and environment variables**: `ollama pull ...`, `ollama run ...`, `OLLAMA_HOST`, `OLLAMA_MODELS`, `OLLAMA_ORIGINS`, `OLLAMA_KEEP_ALIVE`, volume mounts (such as `/.ollama` or `/root/.ollama`).

Record the currently pinned server version(s), client library versions, configured model tags, and endpoint URLs.

## 2. Select and Verify the Target Version

1. Confirm the target version exists as an official Ollama release and container image tag (`docker.io/ollama/ollama:<version>` or `-rocm` if GPU-specific).
2. Avoid floating tags (`latest`) when the project pins explicit versions; prefer an exact semver tag.
3. Review release notes between the current version and target version for:
   - Breaking CLI flag or environment variable changes
   - Minimum hardware, CUDA/ROCm, or OS requirements
   - Model format or minimum-version requirements for the project's pinned models
   - HTTP API changes (`/api/generate`, `/api/chat`, `/api/pull`, `/api/tags`, `/v1/*`)

## 3. Compatibility Checklist

Before editing files, verify each layer:

- **Server image or package**: Ensure the base image/variant matches the project's architecture and accelerator setup (CPU, NVIDIA CUDA, AMD ROCm) and preserves persistent model storage mounts (`/.ollama` or equivalent).
- **Client compatibility**: Check whether client SDKs or integrations (such as Continue, LangChain, or OpenAI-compatible clients) require a minimum/maximum Ollama server version or client package bump.
- **Model requirements**: Verify every model tag in `ollama pull` / `ollama run` / config files is supported by the target Ollama version and fits within the declared CPU/memory/GPU resource limits.
- **API and endpoint assumptions**: Confirm port (`11434` by default), bind address (`OLLAMA_HOST`), TLS/proxy settings, and endpoint paths (`/api/*` vs `/v1/*`) remain valid.

## 4. Apply Minimal, Consistent Updates

1. Update all Ollama server version declarations consistently across the discovered files.
2. Update client SDKs, lockfiles, stack/chart versions, or generated files **only if required** by the runtime upgrade (for example, a breaking API change or a documented stack version bump policy).
3. Do not modify unrelated dependencies, formatting, or comments.
4. Inspect `git diff` to confirm every changed reference matches the target version and no stale pinned references remain.

## 5. Validate the Upgrade

Run both runtime checks and project-specific checks:

1. **Server startup**:
   - Start the project's updated deployment or runtime environment (for example, devfile workspace/container, Compose service, or Kubernetes pod) and derive the validation endpoint (`$OLLAMA_URL`, defaulting to `http://127.0.0.1:11434` for local deployments) from that deployment. Use a standalone `ollama serve` only when the project runs Ollama directly on the host or as a supplementary check.
   - Verify the target server responds and reports the expected version:
     ```sh
     ollama --version
     curl -fsS "${OLLAMA_URL:-http://127.0.0.1:11434}/api/version"
     curl -fsS "${OLLAMA_URL:-http://127.0.0.1:11434}/api/tags"
     ```
2. **Model loading**:
   - Pull and inspect at least one representative model configured by the project inside the updated deployment:
     ```sh
     ollama pull <model-tag>
     ollama list
     ollama show <model-tag>
     ```
3. **Representative inference request**:
   - Verify non-empty, valid output from the updated deployment's API (using `/api/generate` or `/api/chat`, matching the project's usage):
     ```sh
     curl -fsS "${OLLAMA_URL:-http://127.0.0.1:11434}/api/generate" \
       -H "Content-Type: application/json" \
       -d '{"model":"<model-tag>","prompt":"Reply with OK.","stream":false}'
     ```
4. **Project-specific checks**:
   - Run the repository's own validation, linting, schema checks, or test suites (for example `devfile` schema/registry validation or CI test scripts).

## 6. Report Results

Summarize:
- Files updated (with old and new versions)
- Any client, model, or endpoint compatibility adjustments made (or confirmed unnecessary)
- Exact validation commands run and their outcomes (startup, model load, inference, and project checks)
