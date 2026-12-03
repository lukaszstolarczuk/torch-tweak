<!--
Copyright (c) 2026 Intel Corporation
SPDX-License-Identifier: Apache-2.0
-->

# GPU CI image assurance

The image rebuild workflow builds on an ephemeral GitHub-hosted runner. It scans
the Dockerfile and the built image with Trivy on pull requests and before a
publish. The full reports, installed package versions, image ID, and source
revision are retained as workflow artifacts for 90 days. Copy evidence to
SDL-E when needed; GitHub artifacts are not an SDL-E submission.

The image scan blocks publication on High or Critical vulnerabilities,
including those without a fix. Investigate and disposition findings under the
project's SDL process; do not silently exclude unfixed vulnerabilities. Record
approved, time-limited exceptions in `vulnerability-exceptions.yaml` with the
CVE, affected package PURL where possible, expiry, and disposition reference.
The retained JSON report contains the unfiltered findings.
Configuration findings are reported, not gated: review and disposition them
for this CI image, including root use and APT recommendations.

The publish job receives the scanned image, checks its image ID, pushes a dated
tag, and creates a GitHub provenance attestation for the registry digest before
updating `latest`. The published digest and image ID are recorded in the run
summary and an artifact. Verify the attestation against that digest before
trusting an image, for example:

```shell
gh attestation verify oci://ghcr.io/intel/torch-tweak/ubuntu-26.04_gpu@sha256:<digest> --repo intel/torch-tweak
```

Weekly, the workflow also scans the currently published `latest` image and
records its digest. A failed rescan needs investigation even if the image passed
when built. Older published digests are not rescanned automatically; rescan
any that remain in use. Dated and `latest` tags can move; use a digest for
reproducibility.

The Ubuntu base is digest-pinned and Dependabot tracks updates. The Intel
graphics PPA and its packages are separate, mutable build inputs: review their
trust and updates, and consult the recorded package inventory. Trivy results are
not proof that all third-party PPA vulnerabilities are covered. Launchpad
describes the [Kobuk PPA](https://launchpad.net/~kobuk-team/+archive/ubuntu/intel-graphics)
as unsupported and untrusted; its signing key authenticates packages from that
PPA, not their suitability for this project. The image is for CI, not a
general-purpose application runtime.
