## 2024-03-21 - Insecure np.load() Execution Risk
**Vulnerability:** The legacy results caching code in `malariagen_data/anoph/base.py` used `np.load()` without explicitly setting `allow_pickle=False`.
**Learning:** `np.load()` is vulnerable to arbitrary code execution if it loads an untrusted `.npz` or `.npy` file that contains pickled objects, especially in the context of loading cached user/remote data.
**Prevention:** Always explicitly set `allow_pickle=False` when calling `np.load()` to safely load `.npz` arrays and prevent remote execution risks when accessing cached files.
