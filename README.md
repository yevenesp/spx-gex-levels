# SPX gamma levels (public market data)

`levels.json` holds the latest SPX gamma flip, call wall and put wall (in ES and SPX terms), net GEX, and the
date/time they were computed. It is updated by a script once per trading day (around 8:06 AM CT) and read by a
private Chrome extension that draws the levels on a Tradovate chart. `archive/` keeps one copy per day.

If a day's run fails nothing is published, so the `date` field always tells you how old the levels are.
Computed from tastytrade option data (read-only); not investment advice.
