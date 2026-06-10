## 2024-06-10 - Code Injection via f-strings in pandas query
**Vulnerability:** Use of string interpolation (f-strings) with `pandas.DataFrame.query()` (e.g., `df.query(f"ID == '{region}'")`), which defaults to `engine='python'`, allowing arbitrary code execution when untrusted inputs like `region` are provided.
**Learning:** `pandas.DataFrame.query()` parses and evaluates string expressions. Injecting untrusted data directly into the query string circumvents evaluation boundaries and can lead to code injection.
**Prevention:** Avoid f-strings in `query()`. Use direct boolean indexing (e.g., `df.loc[df["col"] == val]`) or parameterized query variables (e.g., `df.query("col == @val")`) for safe evaluation.
