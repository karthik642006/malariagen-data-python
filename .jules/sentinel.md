## 2024-05-24 - [CRITICAL] Fix insecure np.load without allow_pickle=False
**Vulnerability:** `np.load` was being called without `allow_pickle=False` when reading legacy NPZ cache files (`legacy_results_path = cache_path / "results.npz"`).
**Learning:** By default, `np.load` in some older numpy versions (or depending on context) allows pickling, which can lead to arbitrary code execution if a maliciously crafted NPZ file is placed in the cache directory.
**Prevention:** Always explicitly pass `allow_pickle=False` when using `np.load` to load untrusted or locally cached data files.
