# ThemBones s108 — dataset intake

User supplied two ZIPs on 2026-11-20 (not downloaded by GitHub Actions):

- `vgcc thembones milestone generators.zip`: 968 entries, 720 Python scripts, compressed ~7.7 MB, uncompressed ~22 MB. Manifest checks: **967/967 available entries valid**, one `dataset-metadata.json` listed but absent in ZIP (Kaggle metadata, not a generator).
- `vgcc thembones milestone set.zip`: 41 entries, compressed ~67.3 MB, uncompressed ~700 MB. `MANIFEST.sha256` covers 18 circuit/NPZ artifacts; **18/18 valid** when resolving paths relative to `set/`.

**Baseline:** ThemBones 31.67924, scoring ticket `r46zd20Aa`, no rerun. The full uploaded ZIPs are available only in the conversation sandbox and **are not yet stored in this GitHub repository**. Do not assume this folder contains the raw datasets. Do not commit 693 MB `dqi_fileA.kmb` to Git history. Use Git LFS or release artifacts if archival is needed.

**Source read:** `README.md` of generator archive says `invsqrt` can be rebuilt byte-for-byte; DQI file A **cannot** be rebuilt from the included generator package alone (missing `kv_unfused5` kit, zero-trace oracle, parent chain and wrappers); chemistry's 15 KMB loaders can be recreated byte-for-byte from the included KMX, but their KMX searches and fitted NPZ table are pinned, not deterministically rebuilt.

**Requirements not in archive:** official competition kickmix data and verifiers. Generator scripts contain literal `<HOME>` placeholders and author-specific paths. The upstream license is Apache-2.0, and original NOTICE/third-party credits must accompany redistributed code.

**32+ next steps:** exact invsqrt source analysis; chemistry loader compiler and fixed-table structural screen; only run official verifier on modified candidates. See `THEMBONES_3167924_AUDIT.md` and `IMPROVEMENT_PLAN.md`.
