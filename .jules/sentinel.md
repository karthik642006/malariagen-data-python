## 2025-02-18 - Pandas Query Logic Bypass via String Interpolation
**Vulnerability:** String interpolation in `pandas.DataFrame.query()` expressions (e.g., `df.query(f"ID == '{region}'")`) allows attackers to inject logic bypasses such as `' or 1==1 or ID == '` to extract unauthorized data or match unintended rows.
**Learning:** Even though arbitrary code execution might be blocked by parser limits, SQL-injection-style logic bypasses remain a significant risk when using string interpolation in `.query()`.
**Prevention:** Always use standard boolean indexing (e.g., `df.loc[df["col"] == val]`) or safe parameter binding (`df.query("col == @val")`) instead of f-strings inside `.query()`.
