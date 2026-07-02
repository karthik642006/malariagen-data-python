## 2024-05-30 - Pandas Query Injection via f-strings
**Vulnerability:** Code injection vulnerability exists in multiple files due to string interpolation (f-strings) inside pandas DataFrame.query() expressions.
**Learning:** The default pandas query engine evaluates code as Python, meaning f-strings allow malicious user input (e.g. region names or inversion names) to execute arbitrary Python code or manipulate queries (SQL-injection style).
**Prevention:** Always use standard boolean indexing (e.g., df.loc[df["col"] == val]) or safe variable binding (e.g., df.query("col == @val")) instead of f-strings in queries.
