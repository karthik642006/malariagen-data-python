## 2024-05-18 - Prevent Arbitrary Code Execution in NPZ Cache Loader
**Vulnerability:** `np.load()` was called without explicitly setting `allow_pickle=False` when loading legacy `.npz` cache files in `AnophelesBase.results_cache_get`.
**Learning:** If an attacker can inject malicious `.npz` files into the cache directory, they could execute arbitrary code when the cache is read because `np.load` might allow loading pickled Python objects.
**Prevention:** Always explicitly set `allow_pickle=False` in `np.load()` when reading files from disk/network, especially caching directories.
