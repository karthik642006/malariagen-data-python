## 2025-01-16 - Prevent Pandas Query Injection with f-strings
**Vulnerability:** Pandas `query()` method combined with Python `f-strings` allows for code injection if user-supplied input is used.
**Learning:** Developers used `f-strings` in `DataFrame.query()` calls, which is extremely dangerous when `engine='python'` is used because the query string is evaluated in an unrestricted environment, leading to arbitrary code execution if inputs aren't completely sanitized.
**Prevention:** Avoid using f-strings inside `.query()`. Instead, prefer boolean indexing (`df.loc[df["col"] == val]`) or parameterized binding (`df.query("col == @val")`) for safe query filtering.
