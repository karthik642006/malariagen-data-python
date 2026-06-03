## 2026-06-03 - [Insecure Deserialization in Caching]
**Vulnerability:** Arbitrary code execution risk from using `np.load()` without `allow_pickle=False` on cached `.npz` files.
**Learning:** Legacy caching mechanisms using numpy files can lead to critical remote code execution if a cache file is maliciously modified.
**Prevention:** Always set `allow_pickle=False` when using `np.load()` on numpy files.
