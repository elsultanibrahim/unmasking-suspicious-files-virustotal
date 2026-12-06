# Unmasking Suspicious Files With VirusTotal

A plain-English look at putting suspicious files under the VirusTotal lens—spotting clues from file metadata, seeing how many URLs a sample reaches out to, and checking build timestamps safely.

## Safe Moves & What Each Tab Reveals
- **Think before uploading:** Paid users can download files uploaded to VirusTotal, so never upload anything that might hold private or sensitive data.
- **Detections & tags:** Shows how many security engines flag the sample, tags hinting at what is inside (like macros or obfuscated code), and how different vendors name it.
- **Details & history:** Shows basic file info, hashes, and past scan/submission dates—repeat or older sightings often point to wide campaigns rather than a custom hit.
- **Relations:** Shows linked domains, IPs, URLs, or files—keep in mind newer malware can dodge or behave differently across setups.
- **Behavior:** Lists actions the sample took, like network calls, DNS lookups, file/registry edits, or launched processes (if a C2 server is offline, older reports can still help).
- **Community notes:** Helpful context or discovery tips shared by other analysts.

## Clues Pulled From the Lab
- **File creation date (`415ba65e21e8de9196462b10dd17ab81d75b3e315759ecced5ea8f5812000c1b`):** `2020-08-20`
- **Contacted URLs count (from relations):** `14`
- **Compilation timestamp (`6c745b8c701574b32cce2cdec63de7e669127cc0aa6afa654165ebd46c4252b4`):** `2022-07-17 22:57:46 UTC`

## Disclaimer
Created for educational and hands-on security practice in a simulated environment.