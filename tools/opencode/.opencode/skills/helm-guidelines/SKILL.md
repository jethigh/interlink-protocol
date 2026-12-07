---
name: helm-guidelines
description: Helm chart conventions, Go template safety, Kubernetes least-privilege security defaults, and verification commands (helm lint, helm template, kubeconform). Load before creating or editing Chart.yaml, values*.yaml, values.schema.json, or templates/*.
metadata:
  opencode/slash: false
---

# Helm Chart Guidelines

## Verification Commands
Unless root `AGENTS.md` defines different project-specific commands, run from the repository root after editing any chart file (replace `<chart-dir>` with the chart path):
- Lint: `helm lint --strict <chart-dir>`
- Render default values: `helm template test-release <chart-dir> >/dev/null`
- Inspect modified templates (especially after changing `{{-` whitespace trimming): `helm template test-release <chart-dir> -s templates/<file>.yaml`
- Render non-default branches: when adding/changing conditional blocks (`if`), also run `helm template test-release <chart-dir> --set <flag>=true >/dev/null`
- Validate K8s schemas (if `kubeconform` is installed): `helm template test-release <chart-dir> | kubeconform -strict -summary`

## Template Idioms & Safety
- Serialize nested maps/lists with `toYaml ... | nindent N` instead of manually iterating and hardcoding spaces; always inspect rendered YAML after changing `{{-` whitespace trimming.
- Centralize naming, standard Kubernetes labels (`app.kubernetes.io/*`), and selector labels in `templates/_helpers.tpl`.
- Never alter `spec.selector.matchLabels` on existing Deployments, StatefulSets, or DaemonSets without warning — Kubernetes selectors are immutable and break `helm upgrade`.
- Use `required "message" .Values.x` for mandatory values with no safe default instead of silently rendering empty strings.
- When a Pod depends on a templated ConfigMap or Secret that should trigger a rollout on change, add a checksum annotation pointing to the actual template file (e.g., `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}`), wrapped in the same conditional guard if that template is optional.

## Values, Schema & Security Defaults
- Document every new key in `values.yaml` with a concise comment and update `values.schema.json` if the chart uses one.
- Never hand-edit `Chart.lock`; update chart dependencies via `helm dependency update`.
- Never embed plaintext secrets, tokens, or default passwords in `values.yaml` or templates; support referencing an existing Kubernetes Secret (`existingSecret`).
- Never default image tags to `latest`; default to `.Chart.AppVersion` or an explicit pinned tag in `values.yaml`.
- Expose configurable `resources`, `podSecurityContext`, and `securityContext` in `values.yaml`, defaulting to least privilege (`runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, dropping `ALL` capabilities) where compatible with the workload.
