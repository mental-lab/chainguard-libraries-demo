# Black Duck and SCA Scanner Notes

## Current state (as of late 2026)

- **Chainguard Containers**: Black Duck SCA has explicit support (added in 2026.1.1). The knowledge base includes Chainguard component inventory and a security feed. Binary scanning uses the rpm database inside images rather than the embedded SBOM.

- **Chainguard Libraries**: Public documentation highlights scanner partners (Anchore, Grype, Trivy, AWS Inspector) that can consume OSV/VEX feeds to recognize remediated CVEs. Black Duck Libraries-specific native recognition is less mature than the container side. In practice, teams:
  1. Generate SBOMs from the Chainguard-built artifacts.
  2. Import those SBOMs into Black Duck, or
  3. Run binary/source scans and map findings using provenance metadata.

## How to demonstrate in this repo

1. Build the Java or Python sample (pointing at Chainguard endpoints).
2. Generate an SBOM (CycloneDX or SPDX) using standard tools (`mvn cyclonedx:makeAggregateBom`, `cyclonedx-bom`, Syft, etc.).
3. Import the SBOM into Black Duck and compare findings against an identical build resolved from Maven Central / PyPI.
4. Observe:
   - Reduction in malware-related noise (packages that never entered the Chainguard catalog).
   - Accurate attribution of CVE-remediated versions when the scanner understands the Chainguard provenance or VEX data.

## Enterprise tip

For financial-services environments already standardized on Black Duck, the practical evaluation is to run the same dependency graphs through both paths and measure:
- False-positive rate
- Time to accurate inventory
- Ability to enforce policy on Chainguard-sourced components

This demo provides the configuration skeleton; actual scanner accuracy depends on the Black Duck version and any custom knowledge-base entries.
