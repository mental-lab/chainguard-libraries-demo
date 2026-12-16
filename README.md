# Chainguard Libraries Demo: Dependabot, GitHub Advanced Security, and Scanner Support

This repository demonstrates how Chainguard Libraries can be used as a malware-resistant, source-rebuilt replacement for public registries (Maven Central, PyPI, npm) while remaining compatible with existing GitHub Advanced Security (GHAS) tooling and enterprise SCA scanners such as Black Duck.

## What this shows

- **Dependabot**: Configuration that works with Chainguard Libraries endpoints so dependency updates can still be proposed.
- **GitHub Advanced Security**: Dependency Review, Code Scanning, and SBOM consumption in GitHub Actions.
- **Black Duck / SCA compatibility**: Notes on how Chainguard-built artifacts (with SBOMs and provenance) are consumable by Black Duck and other scanners, plus current maturity of native recognition.

## Key concepts

Chainguard Libraries rebuild supported packages from verified upstream source in a SLSA-certified factory. Malware that lacks attributable source (the majority of known PyPI/npm malware) is blocked by construction. CVE-remediated versions can be served, and optional upstream fallback with cooldown/malware scanning is available.

Point your package managers at `https://libraries.cgr.dev/` (or the ecosystem-specific path) instead of the public registry.

## Quick start

1. Configure your build tools to use Chainguard endpoints (see `java/` and `python/` examples).
2. Enable GitHub Advanced Security features on the repository (Dependency Graph, Dependabot, Code Scanning).
3. Review the Dependabot config and the sample workflow.
4. For Black Duck: import the generated SBOM or run a binary scan; Chainguard Containers have dedicated support, Libraries rely on standard SBOM/provenance consumption today.

## Repository structure

- `java/` — Maven example configured for Chainguard Libraries for Java
- `python/` — pip/requirements example
- `.github/dependabot.yml` — Dependabot configuration
- `.github/workflows/ghas.yml` — Sample GHAS workflow (dependency review + code scanning)
- `docs/blackduck-notes.md` — Notes on Black Duck scanner support

## Next steps for a real evaluation

- Authenticate to Chainguard Libraries (chainctl or token).
- Run the sample apps and capture SBOMs.
- Feed SBOMs into Black Duck and observe finding accuracy versus public-registry baselines.
- Measure Dependabot PR behavior against the Chainguard endpoint.

This is a demonstration skeleton. Real coverage and remediation behavior depend on your Chainguard entitlement and the specific packages in use.
