## 2024-05-15 - Prevent Code Injection in Pandas Query
**Vulnerability:** Code injection vulnerability caused by using Python f-strings inside `pandas.DataFrame.query()`, especially when using `engine='python'`, which evaluates arbitrary string expressions.
**Learning:** Even internal usages or semi-trusted data parameters shouldn't use f-strings to format query strings. It introduces subtle but serious code injection vulnerabilities and evaluation scope issues.
**Prevention:** Use standard boolean indexing (e.g., `df.loc[df["col"] == val]`) or explicit safe variable bindings (e.g., `df.query("col == @val")` with carefully restricted `local_dict`) instead of dynamically formatting query strings using f-strings.
