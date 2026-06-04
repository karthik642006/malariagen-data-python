## 2025-02-27 - pandas Query Code Injection
**Vulnerability:** pandas Query Code Injection via `f-strings` in `DataFrame.query()`.
**Learning:** The use of `f-strings` in `df.query(f"...")` enables dynamic code execution if variables are unsanitized. This is particularly critical because the repository forces `engine='python'` in its evaluations, expanding the evaluation scope and creating severe command execution vulnerabilities.
**Prevention:** Eliminate all uses of string interpolation (`f-strings`, `.format()`, `%s`) inside `pandas.DataFrame.query()`. Always use either safe boolean indexing (`df.loc[df["col"] == var]`) or proper variable binding (`df.query("col == @var")`).
