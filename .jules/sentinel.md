## 2024-05-15 - Insecure Deserialization in np.load
**Vulnerability:** Insecure deserialization via `np.load` in `malariagen_data/anoph/base.py` loading legacy `results.npz` cached files without explicitly disabling pickle.
**Learning:** `numpy.load` has historically defaulted to `allow_pickle=True` (changed in later versions but best to be explicit), which allows arbitrary code execution if an attacker can manipulate the cached `.npz` files or supply malicious files.
**Prevention:** Always explicitly set `allow_pickle=False` when using `np.load` on untrusted or locally cached data files.
