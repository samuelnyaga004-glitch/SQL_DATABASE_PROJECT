# SQL_DATABASE_PROJECT

A relational SQL practice project covering schema creation, sample data insertion, analytical aggregations, window functions, and route graph data (`Database.sql`).

## Schema Overview

- **`Employee(eId, eName)`**: Stores employee IDs and names (`Matt`, `Tom`, `Drew`, `Russell`, `Julian`, `Joe`, `Kamara`, `Aaron`).
- **`Department(dId, dName)`**: Stores department IDs (`0`–`7`) and unique department names (`IT`, `BIO`, `H`, `PSY`, `CSE`, `BIS`, `LNG`, `PO`).
- **`worksIn(emp, dept)`**: Junction table mapping employees to departments (`PRIMARY KEY (emp, dept)`).
- **`Payroll(checkNumber, emp, year, amount)`**: Tracks payroll checks, years, and payout amounts per employee.
- **`EM(n, a)`**: View summarizing `2016` payroll amounts by employee.
- **`flight(Origin, Destination, Cost)`**: Directed route table with origin, destination, and ticket cost.

## Practice Queries Covered (1.1 – 1.4)

1. **Employees in at most two departments**: `LEFT JOIN` from `Employee` to `worksIn`, grouped by employee with `HAVING COUNT(w.dept) <= 2` so employees with zero departments are included.
2. **Loyal employees (paid in at least 3 distinct years)**: `JOIN` between `Employee` and `Payroll` using `HAVING COUNT(DISTINCT p.year) >= 3`.
3. **2016 total income per employee (`NULL` if none)**: `LEFT JOIN` with conditional aggregation (`SUM(CASE WHEN p.year = '2016' THEN p.amount ELSE NULL END)`) so employees without `2016` pay show `NULL` rather than `0`.
4. **Employees above department 2016 average income**: Pre-aggregates `2016` income (`COALESCE` to `0` for averages), computes per-department average via `AVG(...) OVER (PARTITION BY ...)`, and counts employees strictly above that average.

## Notes on `Database.sql`

- Contains repeated `CREATE TABLE` / `INSERT INTO` blocks if run all at once without resetting tables.
- Includes a `worksIn` insert `(4, 8)` referencing department `'8'`, which is outside the seeded `Department` rows (`'0'`–`'7'`).
