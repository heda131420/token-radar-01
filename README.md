# Token Radar

A token launch radar for make.fun's `token-radar-01` bounty: it reads a sealed DefiLlama
snapshot of every tracked protocol, ranks the protocols that record no token by what their
launch would be worth, and hands in a static dashboard with the board, a detail view for
each protocol, and the steps to farm it.

## The model (radar-2)

Each protocol's implied value is one function of the snapshot's own figures:

```
implied = round(tvl_usd x category_multiple
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + 0.02 x min(chains, 5)))
```

The category multiple is the median market-cap-to-TVL ratio of the live-token protocols in
that category, read from the same snapshot (categories with fewer than 3 live protocols use
the global median; every multiple is clamped to [0.05, 1.25]). No protocol name is
special-cased. The board covers all 40 watchlist protocols plus every other rankable
pre-token protocol below the floor, and live-token protocols are set aside at their market
caps. Implied value is a model, never a price and never a prediction that a token will
be issued.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

`main.ts` (Node 22, standard library only) reads the snapshot, writes `board.json`,
`data.js`, `dashboard/` and `screenshots/` to the output directory, and writes
`dossier.json` with the vendored make.fun library. The dashboard is a static page that
renders with no network.

## Layout

- `main.ts` — the entrypoint
- `lib/model.ts` — the radar-2 model, the farm plans and the board builder
- `dashboard/` — the static page (`index.html`, `app.css`, `app.js`)
- `screenshots/` — the board, a protocol's detail view and a filtered view
- `vendor/makefun-board.ts` — the kit's dossier library, byte for byte

## License

MIT — see `LICENSE`.
