# Troubleshooting

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/azure-aks-kubernetes-masterclass`](https://github.com/rseshi1/azure-aks-kubernetes-masterclass)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:19 UTC

## Developer onboarding

1. **Setup:** clone `rseshi1/azure-aks-kubernetes-masterclass`; install prerequisites (see
   [Dependencies](dependencies.md)).
2. **Local development:** configure cloud credentials and run `terraform init`.
3. **Debugging:** use logging/print statements; there is no single obvious entry point.

## Common issues

| Symptom | Likely cause | Action |
| --- | --- | --- |
| Build fails on dependency install | Version mismatch / lockfile drift | Use the documented runtime version; reinstall from lockfile |
| Tests not found | Missing test deps or wrong CWD | Install dev dependencies; run from repo root |
| Deploy/apply errors | Missing cloud credentials or context | Configure provider/cluster credentials; re-run plan |

## Technical debt & risks

- **No CI/CD** — add build/test automation.
