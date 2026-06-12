## 2024-05-30 - Insecure np.load execution
**Vulnerability:** `numpy.load()` allows arbitrary code execution via object serialization when loading `.npy` or `.npz` files if `allow_pickle=True` (the default in some older numpy versions, but still best practice to explicitly disable). If cache files are tampered with, this can lead to code execution.
**Learning:** In order to mitigate this, `allow_pickle=False` must be explicitly provided to `np.load` to prevent code execution via pickle data in cached arrays.
**Prevention:** Use `allow_pickle=False` on all `np.load` calls on potentially untrusted data or cache files.
