## 2024-05-24 - [CRITICAL] Arbitrary code execution vulnerability in `numpy.load`
**Vulnerability:** `np.load()` was used without `allow_pickle=False` in `malariagen_data/anoph/base.py` when loading cached `.npz` files.
**Learning:** `numpy.load` defaults to `allow_pickle=False` since version 1.16.3, however, relying on defaults without explicit definition is risky in systems that rely on caching objects from the file system. Untrusted data loaded from `.npz` or `.npy` using `numpy.load(..., allow_pickle=True)` can lead to arbitrary code execution due to pickle.
**Prevention:** Always explicitly set `allow_pickle=False` when calling `numpy.load()`.
