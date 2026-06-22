## 2026-06-22 - Fix insecure deserialization in numpy.load
**Vulnerability:** `numpy.load()` was being called without explicitly setting `allow_pickle=False`.
**Learning:** By default in older numpy versions, or if not strictly enforced, loading numpy arrays with pickles allowed can lead to arbitrary code execution if the loaded file is compromised. In data pipelines relying on cached files, a compromised cache file could result in remote code execution (RCE).
**Prevention:** Always explicitly set `allow_pickle=False` when using `np.load` on any potentially untrusted or externally modifiable file, such as cached data files.
