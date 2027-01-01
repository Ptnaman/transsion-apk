# Infinix HOT 70 (X6895B / OP) APK bundle

## Matching full firmware located
The Firmware Drive listing includes this full stock firmware package for the requested model and OP region:

- Device: Infinix HOT 70
- Model: X6895B
- Region: OP
- Build: 16.3.0.160SP11_OP004PF001AZ
- File: `Infinix_Hot_70_X6895B_MT6789_16.3.0.160SP11_OP004PF001AZ_MXML.zip`
- Listed size: 10.34 GB
- Listing date: 2026-12-09
- Download page: https://firmwaredrive.com/folders/55271

The listing page is a third-party archive, not an official Infinix download endpoint. Its page confirms the matching file listing, but a direct download URL has not yet been verified. Obtain the direct HTTPS download URL from the listing's Download action before running the workflow.

## Run the APK ZIP workflow
1. Open **Actions** in this repository.
2. Select **Build HOT 70 APK ZIP (OP)** and choose **Run workflow**.
3. Paste the direct HTTPS URL for the full firmware ZIP listed above.
4. Confirm model `X6895B` and region `OP`.
5. Download the `HOT70-X6895B-OP-APK-ZIP` artifact after the run succeeds.

The ZIP contains APKs grouped by source partition, `APK-LIST.txt`, package/version/signing metadata, source metadata and extraction report. A SHA-256 checksum is included. GitHub Actions artifacts are retained for 14 days; APK binaries are not committed to Git.

## Important: incremental OTA is not the full package
A separate 664.94 MB OTA for build `301600038` is an AB incremental update from source build `301500049`. It is recorded in `hot70-op-source.json` for reference only and must not be passed to this full-firmware workflow.

## Safety and compatibility
- This workflow extracts files only. It does not flash firmware or modify a phone.
- Use only the full package for exact X6895B OP.
- Do not substitute firmware for a different model or region.
- Do not install extracted system APKs blindly. Check package name, version and signer certificate first.
- Extraction success depends on archive format and supported partition/filesystem formats.
