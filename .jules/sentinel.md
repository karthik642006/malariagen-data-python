## 2026-06-20 - Insecure Deserialization via np.load
**Vulnerability:** `np.load` was called without explicitly setting `allow_pickle=False` when loading cached results from `results.npz`.
**Learning:** Even though newer NumPy versions default `allow_pickle=False`, explicit configuration is required to prevent arbitrary code execution from maliciously crafted or compromised local cache files across all environments.
**Prevention:** Always pass `allow_pickle=False` explicitly to `np.load()`, especially when handling files from the filesystem.

## 2026-06-20 - Pandas eval engine injection risk
**Vulnerability:** Setting `engine="python"` in pandas DataFrame `.query()` and `.eval()` is explicitly done to support Float64 dtypes but this engine evaluates string expressions by calling Python's internal `eval()`. A local_dict and global_dict are passed, but standard pandas features are not perfectly isolated.
**Learning:** `pandas.DataFrame.eval()` with `engine='python'` uses Python `eval()` internally. Using this to process user input without sanitization could lead to Remote Code Execution, but within local data analysis contexts it is less likely to be an immediate risk.
**Prevention:** Always sanitize user inputs or ideally use standard boolean indexing where inputs might not be safe. When `query()` or `eval()` must be used, restricting `local_dict` and `global_dict` mitigates the problem.
