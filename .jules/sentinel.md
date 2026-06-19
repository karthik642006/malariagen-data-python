## 2024-05-24 - [CRITICAL] Prevent Insecure Deserialization in np.load
**Vulnerability:** Found `np.load()` usage without explicit `allow_pickle=False` in `malariagen_data/anoph/base.py` for reading legacy cached `.npz` files.
**Learning:** `numpy.load` with `allow_pickle=True` (default in older numpy versions, or easily overlooked) can execute arbitrary code during deserialization if a maliciously crafted or corrupted `.npz` file is provided via a compromised cache location.
**Prevention:** Always explicitly set `allow_pickle=False` when using `np.load()`, especially when loading cached or external data.
