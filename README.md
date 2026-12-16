# kerogenix-data

Raw source data for the Kerogenix Digital Field Lab. The website repository (`moussamed06/Kerogenix`) never contains these files; its pipeline scripts download them from here and verify the checksum.

## `volve/raw.zip`: Volve extract (gate G1)

**Attribution.** Contains data from the Volve field data set, made available by Equinor and the former Volve licence partners (ExxonMobil E&P Norway AS, Bayerngas Norge AS) under the Equinor Open Data Licence: https://www.equinor.com/energy/volve-data-sharing.
- The files are unmodified; Kerogenix only repackaged them into one zip.
- Not for sale.
- No endorsement by Equinor or the partners is implied.

| | |
|---|---|
| File | `volve/raw.zip`, 102,124,737 bytes |
| SHA-256 | `808fe228dd28c4b174a11c103016712e0f2944631ab9e26373d1923a5f9c5ba0` |
| Per-file checksums | `volve/sha256-manifest.txt` (36 files, 138.9 MB unzipped) |

**Contents**
- Production data (`Volve production data.xlsx`).
- Well picks and perforations.
- Official fault sticks (TWT).
- Top and Base Hugin horizons (depth and TWT).
- EDM well database (definitive surveys).
- Standard survey report PDFs for F-1 C, F-4, F-5, F-11 (and its sidetracks A, B, T2), F-12, F-14, F-15 C and F-15 D.
- The Volve development plan (PUD).
- Readmes.

There is no seismic, reservoir model, log or WITSML data.

**Verify**

```sh
cd volve && sha256sum -c raw.zip.sha256
```

The validation of this extract is documented in `docs/field-lab/g1/G1-gate-report.md` in the Kerogenix repository.
