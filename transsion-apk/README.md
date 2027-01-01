# Infinix HOT 70 (X6895B / OP) APK bundle

This folder contains an on-demand APK extraction workflow for the Infinix HOT 70 Open Market variant.

## Target firmware record
- Device: Infinix HOT 70
- Model: X6895B
- Market: OP (Global)
- Latest indexed target: X6895B-16.3.0.160SP11 (OP004PF001AZ)
- Incremental build: 301600038
- Android: 16
- Security patch: 2026-10-05
- Build date: 2026-11-05
- OTA source URL (incremental): https://android.googleapis.com/packages/ota-api/package/fef9ca50e325069f08ac5c7d66284ed52f9c1b34.zip

The indexed OTA is an **incremental** update from build 301500049 (also listed with other source builds). Incremental packages require the matching base partition images. The current repository extractor does not reconstruct delta partitions from a phone backup, so the incremental URL above is recorded as metadata only and must not be treated as a full firmware package.

## Run the APK ZIP workflow
1. Open **Actions** in this repository.
2. Select **Build HOT 70 APK ZIP (OP)** and choose **Run workflow**.
3. Provide a direct HTTPS URL to a FULL X6895B OP firmware package or full OTA (not the incremental URL above).
4. Confirm model `X6895B` and region `OP`.
5. Download the `HOT70-X6895B-OP-APK-ZIP` artifact after the run succeeds.

The ZIP contains APKs grouped by source partition, `APK-LIST.txt`, package/version/signing metadata, the source metadata and extraction report. A checksum file is included. GitHub Actions artifacts are retained for 14 days; APK binaries are not committed to Git.

## Safety and compatibility
- This workflow extracts files only. It does not flash firmware or modify a phone.
- Use only a full package for the exact X6895B OP variant.
- Do not substitute firmware for a different model or region.
- Do not attempt to install system APKs blindly. Package name, version and signer certificate must be checked before any update.
- A successful extraction depends on the supplied package format and the extractor's supported partition/filesystem formats.
