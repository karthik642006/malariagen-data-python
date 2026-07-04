## 2026-07-04 - [Insecure Deserialization in Cache Loading]
**Vulnerability:** Insecure deserialization via `np.load()` loading cache file results from the filesystem. If a malicious `.npz` file was somehow placed in the cache directory, arbitrary Python code could be executed when loaded.
**Learning:** `numpy.load` has `allow_pickle=True` as default behaviour in older versions, and may be left true unintentionally. It allows executing arbitrary code embedded in pickled objects. Always be explicit when deserializing from cache or files.
**Prevention:** Always explicitly set `allow_pickle=False` when using `np.load` on untrusted or potentially tampered sources.
