---
kind: page
title: "Drawdown chart"
summary: "A dashboard chart of one symbol: its closes, the drawdown from the running peak, the deepest drawdown and the bars since the peak."
tags: [vth-community, dashboard, chart, risk]
license: MIT
support_url: https://github.com/kimnt93/vnf-summary-chart/issues
changelog:
  "1.0.1": "The code is in src/. It works as before."
  "1.0.0": "The first version: closes and drawdown from the running peak of one symbol, through host API 1 (market.read)."
---

Drawdown chart is a dashboard page for vth: for one symbol of a dataset on this machine, it draws
the closes and, under them, how far each close sits below the highest close before it.

## What it shows

- The last close, the drawdown now, the deepest drawdown and the number of bars since the last
  peak, as four figures at the top.
- A line of the closes, up to the last 500 bars.
- An area of the drawdown from the running peak: 0 at a new high, below 0 everywhere else.

Pick the dataset and the symbol at the top. With no dataset, the page says how to download one.

## What it reads and sends

It reads only through the host (host API 1, permission `market.read`): the list of datasets and
the bars of the symbol picked. Its manifest connects nowhere, so the page's content security
policy lets nothing leave the browser, and nothing leaves the machine. It reaches no host.

## Check it

`make install` once, then `make check`: the checker of the vth community catalog
(EquitySI/vth-community at the commit in `checker.txt`, with the core it pins) runs the core
checker, `python -m vector_trading.extensions.check --type page`, the tests in `tests/` with
`node --test`, and the page in the catalog's offline mock host. CI runs the same with no secret.

`docs/` holds the guides of this kind, and `.agents/skills/page-developer/SKILL.md` the contract
and the checks for an agent.
