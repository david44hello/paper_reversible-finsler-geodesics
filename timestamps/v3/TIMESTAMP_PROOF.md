# Cryptographic Timestamp Proof — paper_reversible-finsler-geodesics (v3)

This document certifies the exact cryptographic SHA-256 fingerprint(s) of the artifact(s) listed below
at the stated UTC time(s), using zero-trust, independently verifiable third-party timestamping protocols.
Only 32-byte SHA-256 hashes left the author's workstation to obtain these proofs.

## Timestamp Status at a Glance
- **Certified Artifact / Version:** `paper_reversible-finsler-geodesics (v3)`
- **Proof Package Generated:** `2026-12-20 12:55:30 UTC`
- **Manifest (`SHA256SUMS.txt`) SHA-256:** `d0b02bf1542e8ffbf2bf0f94b8cc5771a86899fa5c31db3302c06552dfab5328`
- **RFC 3161 Trusted Timestamp (Instant UTC):** **VERIFIED — 2026-12-20 12:55:24 UTC** (signed by DigiCert, serial `0xA1E6506943CA9064A1BF7B3C9631C94D`; verified locally with OpenSSL against system CA root bundle)
- **OpenTimestamps (Bitcoin Blockchain):** **Pending Bitcoin confirmation — submitted 2026-12-20 12:55 UTC** (4 public Bitcoin calendar(s) committed; Bitcoin block inclusion typically completes in 1–2 hours; not yet Bitcoin-confirmed)

## Certified Files & Exact SHA-256 Fingerprints
| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `reversible_finsler_geodesics_v3.pdf` | 891,993 | `7fa04357b9cd669f2c43f6bddba49e973455967ac2c355733e5ea928fb350479` |
| `reversible_finsler_geodesics_v3_source.zip` | 50,189 | `c2b1850a639334c2eb67786b36919360fb01d98f917b8f10df2f4132ceddce55` |

## Cryptographic Proof Files in This Folder
- **RFC 3161 (`.tsr`):** `SHA256SUMS.txt.tsr` certifies `SHA256SUMS.txt` (SHA-256 `d0b02bf1542e8ffbf2bf0f94b8cc5771a86899fa5c31db3302c06552dfab5328`) at **`2026-12-20 12:55:24 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **RFC 3161 (`.tsr`):** `reversible_finsler_geodesics_v3.pdf.tsr` certifies `reversible_finsler_geodesics_v3.pdf` (SHA-256 `7fa04357b9cd669f2c43f6bddba49e973455967ac2c355733e5ea928fb350479`) at **`2026-12-20 12:55:24 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **OpenTimestamps (`.ots`):** `SHA256SUMS.txt.ots` certifies `SHA256SUMS.txt` (SHA-256 `d0b02bf1542e8ffbf2bf0f94b8cc5771a86899fa5c31db3302c06552dfab5328`) — **Pending Bitcoin confirmation — submitted 2026-12-20 12:55 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).
- **OpenTimestamps (`.ots`):** `reversible_finsler_geodesics_v3.pdf.ots` certifies `reversible_finsler_geodesics_v3.pdf` (SHA-256 `7fa04357b9cd669f2c43f6bddba49e973455967ac2c355733e5ea928fb350479`) — **Pending Bitcoin confirmation — submitted 2026-12-20 12:55 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).

## Public Links & Third-Party Web Archives
- **Zenodo:** https://doi.org/10.5281/zenodo.25450853
- **GitHub:** https://github.com/david44hello/paper_reversible-finsler-geodesics/tree/v3
- **Wayback Machine** (`https://doi.org/10.5281/zenodo.25450853`): `unavailable` (Best-effort ping did not complete within 6s (TimeoutError: The read operation timed out))
- **Wayback Machine** (`https://github.com/david44hello/paper_reversible-finsler-geodesics/tree/v3`): `unavailable` (Best-effort ping did not complete within 6s (TimeoutError: The read operation timed out))
- **Software Heritage** (`https://github.com/david44hello/paper_reversible-finsler-geodesics`): `accepted` -> https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https%3A%2F%2Fgithub.com%2Fdavid44hello%2Fpaper_reversible-finsler-geodesics (Save request status: accepted)

## How Anyone Can Independently Verify This Proof

1. **Check that the artifact files match the signed manifest:**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
2. **Verify the OpenTimestamps Bitcoin proof (no installation required):**
   - Drag and drop `SHA256SUMS.txt` and `SHA256SUMS.txt.ots` onto **https://opentimestamps.org**
   - Or drag and drop `reversible_finsler_geodesics_v3.pdf` and `reversible_finsler_geodesics_v3.pdf.ots` directly onto **https://opentimestamps.org**
   - Or from the command line (`opentimestamps-client`):
     ```bash
     ots verify SHA256SUMS.txt.ots
     ```
3. **Verify the instant RFC 3161 UTC timestamp with standard OpenSSL:**
   ```bash
   openssl ts -verify -in SHA256SUMS.txt.tsr -data SHA256SUMS.txt -CAfile /etc/ssl/certs/ca-certificates.crt
   openssl ts -reply -in SHA256SUMS.txt.tsr -text
   ```
