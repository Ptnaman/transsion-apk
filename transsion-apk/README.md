# Infinix HOT 70 (X6895B / OP) APK bundle

This folder contains the on-demand workflow configuration and device-specific source notes for extracting APKs from the latest indexed OP OTA.

## Target OTA
- Device: Infinix HOT 70
- Model: X6895B
- Market: OP (Global)
- Target build: X6895B-16.3.0.160SP11 (OP004PF001AZ)
- Incremental: 301600038
- Android: 16 / SDK 36
- Security patch: 2026-10-05
- OTA package: https://android.googleapis.com/packages/ota-api/package/fef9ca50e325069f08ac5c7d66284ed52f9c1b34.zip
- OTA source build precondition: 301500049

The OTA is incremental. It can only be safely processed against the matching source build recorded in OTA metadata. The workflow deliberately refuses to run unless the operator confirms the phone/source firmware build is exactly 301500049. The model code alone (X6895B) is not enough to prove compatibility.

## Run
1. Open GitHub Actions in this repository.
2. Select **Build HOT 70 APK ZIP (OP)**.
3. Select **Run workflow**.
4. Enter current/source build `301500049` only if that is the exact build shown by the OTA precondition / your device's installed build.
5. Download the `HOT70-X6895B-OP-APK-ZIP` artifact from the completed run.

The artifact contains extracted APKs grouped by partition, an APK metadata/signature report, and the ingestion report. It is a GitHub Actions artifact, not a permanent public download URL; GitHub artifact retention is 14 days.

## Safety
- No firmware flashing or device modification is performed.
- APKs are extracted and archived only.
- APKs from different model codes or regions must not be mixed.
- Incremental OTA extraction may fail if the source build does not match or the OTA uses unsupported delta operations.
- APKs remain signed by their original publisher. Do not re-sign system apps or install system packages blindly.
