# nihil-retail

A small **retail data model** — stores, products, stock and sales — written in
[Nihil](https://nihil-lang.dev), a language built around fixed-width data tables.

No database, no dependencies: every table is a plain text file with one record
per line, plus an on-disk hash index for lookups by key.

## The model

```
STORE   = @[#code: INT(4); name: STRING(20); city: STRING(16)];
PRODUCT = @[#sku: STRING(8); name: STRING(28); category: STRING(12); cost: FLOAT(10); price: FLOAT(10)];
STOCK   = @[#key: STRING(14); store: INT(4); sku: STRING(8); qty: INT(8); min_qty: INT(8)];
SALE    = @[#+id: INT(8); day: STRING(10); store: INT(4); sku: STRING(8); qty: INT(6); unit_price: FLOAT(10); unit_cost: FLOAT(10)];
```

```
STORE 1 ──< STOCK >── 1 PRODUCT
  1                        1
  └──────<  SALE  >────────┘
```

| Feature | Where |
|---|---|
| Natural keys (`#sku`, `#code`) | `PRODUCT`, `STORE` |
| Composite key (`"<store>/<sku>"`) | `STOCK`, built by `stock_key()` |
| Auto-numbered key (`#+id`) | `SALE` |
| Methods on models | `PRODUCT.margin()`, `STOCK.is_low()`, `STOCK.to_reorder()`, `SALE.total()` |
| In-memory model (never saved) | `ROW` in `report.nihil` |
| Queries | `.where()`, `.sort()`, `.sum()` |
| Lookups / updates by key | `PRODUCT @{sku} PRODUCTS`, `@{}>> STOCKS, s;` |
| Business rules in one place | `lib/inventory.nihil`: `sell()` refuses unknown items and sales beyond stock |

A sale copies the product's price and cost at the time of the sale, so changing
a price later does not rewrite the history.

## Layout

```
models/        one file per model (+ its methods)
lib/db.nihil   table paths
lib/inventory.nihil   sell() and restock(): the only code that changes stock
lib/fmt.nihil  padding and money formatting for reports
seed.nihil     creates data/ with a sample chain (3 stores, 8 products, 1 week)
report.nihil   revenue by store / product / category / day, stock alerts
pos.nihil      interactive point of sale: sell, restock, look up
```

## Run

Requires Nihil 4.9+ on Linux. Run everything from the project root.

```sh
nihil run seed.nihil     # create sample data (resets data/)
nihil run report.nihil   # management reports
nihil run pos.nihil      # point of sale
```

Sample report:

```
1. REVENUE BY STORE
                               units         revenue          profit   margin
-----------------------------------------------------------------------------
2 Batel                          206      R$ 2869,85      R$ 1031,95    36.0%
1 Centro                         215      R$ 2842,81      R$ 1033,91    36.4%
3 Agua Verde                     188      R$ 2357,10       R$ 848,10    36.0%
-----------------------------------------------------------------------------
TOTAL                            609      R$ 8069,76      R$ 2913,96    36.1%
```

## Two Nihil gotchas this project runs into

1. **A name assigned at the top level is a global, and globals are shared with
   every method.** A top-level loop over `i` that calls a method which also
   loops over `i` breaks both. That is why `seed`, `report` and `pos` keep their
   code inside methods and only call `main()` at the top.
2. **Inside a query, a field name hides a variable of the same name.**
   `rows.where(store == store)` compares the field with itself (always true).
   Use another name: `rows.where(store == code)`.

## License

MIT
