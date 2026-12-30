---
name: upgrade-hermes-agent-runtime
description: Upgrade Hermes Agent runtime versions consistently across a target project by identifying current release/image declarations, selecting a compatible target release, updating required references, and validating startup, persistent configuration, and representative runtime commands/requests.
---

# Upgrade Hermes Agent Runtime

Use this skill to upgrade the Hermes Agent runtime version in any project that runs or integrates with Hermes Agent.

## Inputs

- **Target project**: Path or repository containing Hermes Agent runtime declarations.
- **Target runtime version**: Specific Hermes Agent release tag (for example `v1.2.3`), or `latest-stable` to resolve the newest non-prerelease release.

## 1. Identify Current Hermes Agent Version

Scan the target project for all Hermes Agent runtime, package, dashboard, and configuration references:

- **Container / Devfile definitions**: `devfile.yaml`, `.devfile.yaml`, `Dockerfile*`, `Containerfile*`, `compose*.yml`, `docker-compose*.yml`, Kubernetes/Helm manifests.
- **Package / installer scripts**: `package.json`, `pyproject.toml`, `requirements*.txt`, `go.mod`, Makefiles, shell scripts, and CI workflows (`.github/workflows/**`).
- **Dashboard & endpoint configuration**: Startup commands, CLI flags, port/endpoint definitions, and health-check URLs.
- **Persistent configuration & mounts**: Volume mounts, config directories, environment variables, secrets/auth references, and state paths.

Record the currently pinned release/image tag, dashboard/API endpoints, persistent config paths, and deployment resource constraints.

## 2. Choose a Compatible Target Release

1. Confirm the target release exists as an official Hermes Agent release and container image tag (avoid floating tags such as `latest` when the project pins explicit versions).
2. Review release notes and changelogs between the current version and target version for:
   - Breaking CLI flag, subcommand, or dashboard command changes
   - HTTP/WebSocket endpoint or health-check path changes
   - Persistent configuration schema changes or migration steps
   - Updated CPU, memory, port, or permission/securityContext deployment constraints

## 3. Compatibility Checklist

Before editing files, verify each area:

- **Release or image version**: Confirm the target tag/package matches the project's architecture and base OS constraints.
- **Dashboard command and endpoint compatibility**: Verify any dashboard launch commands, exposed ports, liveness/readiness probes, and client endpoint URLs remain valid in the target release.
- **Persistent configuration**: Ensure mounted config files, environment variables, and state directories remain compatible and are preserved across restarts/upgrades.
- **Deployment constraints**: Check CPU/memory limits, non-root/UID requirements, and network/port bindings against the target release's requirements.

## 4. Apply Minimal, Consistent Updates

1. Update all Hermes Agent image or package version declarations consistently across the discovered files.
2. Update related configuration, dashboard commands, ports, deployment manifests, or project-mandated version metadata (for example, semantic stack versions required by the target repository's contributing guide) **only when required** by the runtime change.
3. Avoid unrelated edits to dependencies, formatting, or comments.
4. Review `git diff` to verify all target version references are consistent and no stale pinned versions remain.

## 5. Validate the Upgrade

Run validation against the project's updated deployment/runtime environment (deriving `$HERMES_URL` or command target from that deployment), plus project-specific checks:

1. **Startup & version verification**:
   - Start the project's updated deployment (for example, devfile workspace/container, Compose service, or Kubernetes pod).
   - Verify the runtime starts cleanly without crash loops and reports the expected version.
2. **Configuration retention**:
   - Confirm persistent configuration files, environment settings, and mounted state remain intact and are loaded by the upgraded runtime.
3. **Representative runtime commands & requests**:
   - Run representative CLI/dashboard commands and health/API requests against the updated deployment endpoint (for example `GET` on the configured health/dashboard endpoint and a representative agent command/request) and confirm expected responses.
4. **Project-specific checks**:
   - Run the repository's own validation, linting, schema checks, or test suites.

## 6. Report Results

Summarize:
- Files updated (with old and new versions)
- Any dashboard, endpoint, persistent config, or deployment constraint adjustments made (or confirmed unnecessary)
- Exact validation commands run against the updated deployment and their outcomes (startup, configuration retention, runtime commands/requests, and project checks)
