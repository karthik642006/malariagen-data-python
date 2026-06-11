
## 2024-05-18 - Pandas Query Injection Vulnerability
**Vulnerability:** Multiple instances of `pandas.DataFrame.query()` were using f-strings to inject variables directly into the query string (e.g. `df.query(f"ID == '{region}'")`). Since `malariagen_data` uses `engine='python'` by default for query evaluation to support extension dtypes, this acts similarly to `eval()` and permits arbitrary Python code execution if the variables are user-controlled.
**Learning:** Even internal API utilities and dataset loaders must guard against code injection when filtering dataframes. F-strings completely bypass pandas' intended binding mechanisms (`@var`) and variable scoping.
**Prevention:** Never use f-strings or string concatenation for `pandas.DataFrame.query()`. Always use either strict boolean indexing (`df.loc[df["col"] == val]`) or the safe `@` variable binding syntax (`df.query("col == @val")`), ensuring evaluation scopes are restricted.
