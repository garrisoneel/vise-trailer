# Trailer price cut — REPORT

Branch: `feature/price-cut` (from `main`, package layout)
Version: 0.4.4 → 0.4.5

## Change

Purchase prices are now **one third of the 0.4.4 list prices**, in whole dollars:

```
price = floor(list_price / Core.PRICE_DIVISOR)   -- Core.PRICE_DIVISOR = 3
```

`Core.CATALOG` keeps each entry's `list_price` and derives `price` once from that rule, so the
shop display, the purchase charge and the sell-back all use the same reduced number.
`Core.SELL_SHARE` remains `0.8`; refunds are `floor(price * 0.8)` of the **new** price.

## Prices

| Model | Name (DE) | 0.4.4 price | 0.4.5 price | Sell-back (80 %) |
|---|---|---:|---:|---:|
| trailersmall | Kleiner Anhänger | 15,000 | 5,000 | 4,000 |
| trailermotorbike | Motorradanhänger | 25,000 | 8,333 | 6,666 |
| trailerboats1 | Bootsanhänger | 35,000 | 11,666 | 9,332 |
| trailersmoker | Grillanhänger | 45,000 | 15,000 | 12,000 |
| trailerfood | Imbissanhänger | 60,000 | 20,000 | 16,000 |
| trailerlivestock | Viehanhänger | 70,000 | 23,333 | 18,666 |
| trailerbox | Kofferauflieger | 80,000 | 26,666 | 21,332 |
| trailergooseneck | Schwanenhalsanhänger | 90,000 | 30,000 | 24,000 |
| trailertip | Kippauflieger | 95,000 | 31,666 | 25,332 |
| trailerfuel | Tankauflieger | 100,000 | 33,333 | 26,666 |
| trailercar | Autotransporter | 120,000 | 40,000 | 32,000 |

Non-multiples of three are rounded down, so the result is always at most one third and a whole
dollar amount.

## Files changed

- `packages/vise_trailer/scripts/lib/core.luau` — added `list_price`, `Core.PRICE_DIVISOR`
  and the derived `price`; bumped `Core.VERSION` to 0.4.5. `SELL_SHARE` unchanged.
- `packages/vise_trailer/vise.mod.json` — version 0.4.5.
- `tests/core_test.luau` — checks every catalog price equals `floor(list_price / 3)` and pins
  the boat trailer at $11,666.
- `tests/flow_test.luau` — price/refund expectations now use `Core.CATALOG` values and
  `Core.format_price`; account-limit scenario adjusted so the sale still crosses the limit with
  the smaller refund.
- `README.md`, `README.de.md` — price history, sell example ($4,000) and version examples.
- `REPORT-price.md` — this report.

No game-layer files or package layout were changed. `main.luau` already charges
`entry.price` and refunds via `Core.sell_price`, so no edit was needed there.

## Tests

The Windows runner (`tests/run-tests.cmd`) needs Visual Studio and was not used. An equivalent
Linux build of `tests/luau_runner.cpp` was linked against the Luau libraries built from
`third_party/luau`:

```
g++ -std=c++20 -O2 -I third_party/luau/VM/include -I third_party/luau/Compiler/include \
    tests/luau_runner.cpp -Wl,--start-group \
    /tmp/luau-cli/libLuau.Ast.a /tmp/luau-cli/libLuau.Bytecode.a \
    /tmp/luau-cli/libLuau.CodeGen.a /tmp/luau-cli/libLuau.Common.a \
    /tmp/luau-cli/libLuau.Compiler.a /tmp/luau-cli/libLuau.Config.a \
    /tmp/luau-cli/libLuau.Inliner.a /tmp/luau-cli/libLuau.Require.a \
    /tmp/luau-cli/libLuau.VM.a -Wl,--end-group -o /tmp/luau_runner
/tmp/luau_runner tests/core_test.luau --package packages/vise_trailer tests/lib
/tmp/luau_runner tests/flow_test.luau --package packages/vise_trailer tests/lib
```

Results:

- `core_test.luau`: **607 passed, 0 failed**
- `flow_test.luau`: **234 passed, 0 failed**
- Additional catalog smoke check: all 11 entries satisfy `price == floor(list_price / 3)` and
  `sell_price == floor(price * 0.8)`.

Not run:

- `tests/run-tests.cmd` itself (Windows/Visual Studio only).
- Any in-game test against GTA VI / VISE; the flow test uses the existing fake game layer.
