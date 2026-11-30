# libre-bdobb

Run [Libre Terminal](https://github.com/samlazs/libre-terminal) in a container and use it as a
**BDOBB** backend, in place of an OpenBQ stack.

Libre Terminal brings the data: the OpenBB Platform with 1,000+ widgets, most of them keyless, plus
about 50 computed views of its own (comps, valuation bands, bond curves, CDS indices, policy paths,
option gamma). BDOBB brings the desktop: dashboards, Statement view, Pivot, linked tables and charts.

## Why a recipe is needed

Libre Terminal is built to answer only its own browser page on the same computer. Every request must
be addressed to `127.0.0.1` or `localhost` and carry either no `Origin` or Libre Terminal's own.
BDOBB's desktop app always sends its own origin (`tauri://localhost`, or `http://tauri.localhost` on
Windows), so Libre Terminal answers `403` to all of it.

This recipe puts a small **guard** in the same container. It applies the same kind of checks with
BDOBB's origins added to the allow-list, then forwards each request as a plain local client.

```
BDOBB ──► guard :7900 ──► Libre Terminal data backend  127.0.0.1:6900   (widgets.json, apps.json, /api/v1)
      └─► guard :7950 ──► Libre Terminal views server  127.0.0.1:6950   (widgets.json, /x/*)
```

## Start

Needs Docker with Compose, about 3 GB of disk and an internet connection.

```sh
docker compose up -d --build        # first build: 5 to 10 minutes
docker compose ps                   # wait for "healthy" (about a minute after the build)
```

Then in BDOBB open **Connections** and add two backends:

| Name | URL | What you get |
|---|---|---|
| Libre data | `http://127.0.0.1:7900` | The OpenBB widgets, including financial statements |
| Libre views | `http://127.0.0.1:7950` | Libre Terminal's computed views |

Test each, then Add. Widgets appear in the Widget Library. For a first statement, add
`equity_fundamental_income_yfinance_obb`, type a symbol, and switch the card's **View** to Statement.

Stop with `docker compose down`. Your Libre Terminal state and keys live in named volumes and
survive; `docker compose down -v` removes them.

## Optional settings

Copy `.env.example` to `.env`.

- **API keys.** Free keys from FRED, EIA, BLS and Congress.gov add more U.S. data. Copy
  `api_keys.example.env` to `api_keys.env`, fill it in, set `LIBRE_API_KEYS_FILE=./api_keys.env`,
  and restart. The file is mounted read-only and never built into the image.
- **A shared secret.** Set `LIBRE_GUARD_TOKEN`. In the BDOBB Connection set header name
  `X-Libre-Token` and the same value. Widgets that BDOBB shows in a frame cannot carry the header
  and will not load while a token is set.
- **Other devices, over Tailscale.** Copy `ts.env.example` to `ts.env` and add an auth key. Set
  `LIBRE_GUARD_EXTRA_HOSTS` to this node's tailnet name (for example `libre.your-tailnet.ts.net`),
  then `docker compose --profile tailnet up -d`. The Connections become
  `https://libre.your-tailnet.ts.net` (data) and `https://libre.your-tailnet.ts.net:8443` (views).
  Tailscale's proxy passes the caller's `Host` and `Origin` through untouched, which is why the
  guard has to know the tailnet name.

## What the guard does and does not do

It refuses a request when:

- the `Host` is not one it was told to answer for (stops DNS-rebinding pages);
- an `Origin` is present and is not a BDOBB desktop origin (stops other web pages);
- there is no `Origin` but the browser marked the request cross-site;
- a token is configured and the request does not carry it.

Otherwise it forwards the request with a local `Host` and without `Origin`, `Referer` or
`Sec-Fetch-*`. Change the allowed origins with `LIBRE_GUARD_ORIGINS` (comma-separated).

This widens who Libre Terminal will answer, on purpose. Keep the published ports on `127.0.0.1`
as shipped, or behind your tailnet. Do not publish them to the internet.

It is plain request/response HTTP. WebSockets and streaming responses are not forwarded.

## Known limits

- Libre Terminal's own 28 curated dashboards are not in `apps.json` form, so BDOBB cannot import
  them. `apps.json` on the data port offers OpenBB's stock example apps; some of their cards name
  widgets this install does not have.
- BDOBB v10 and later place Libre Terminal's Yahoo and SEC statement lines in sections natively.
  An older BDOBB files many of them under "Other".
- `newsfeed` widgets have no BDOBB renderer in the release this was tested against.
- Libre Terminal supports Windows officially and calls Linux experimental. This recipe runs it on
  Linux in a container.

## Without the guard (Libre Terminal 1.1 and later, same machine)

Libre Terminal 1.1 added a setting that admits extra page origins. When Libre Terminal runs directly
on the machine BDOBB runs on, start it with BDOBB's origins and point BDOBB at its own ports
(6900 and 6950); no guard is needed:

```sh
TERMINAL_EXTRA_ORIGINS="tauri://localhost http://tauri.localhost" sh start.sh
```

Checked against 1.2.0: both origins are served and an origin not listed is refused on the data
port. The guard is still what makes it reachable from a container, another machine or a tailnet,
because Libre Terminal accepts only `127.0.0.1` and `localhost` as its host.

## Updating Libre Terminal

This recipe pins 1.2.0. Its statement responses for the 36 requests (four companies, two providers)
BDOBB records were the same as those of 1.0.0.

The build is pinned to one commit. To move, change `LIBRE_VERSION` and `LIBRE_COMMIT` together in
the `Dockerfile` and rebuild. `guard/test_guard.py` runs offline:

```sh
cd guard && python -m unittest
```

## Credit

All market-data functionality here is [Libre Terminal](https://github.com/samlazs/libre-terminal),
used with its author's blessing. See [NOTICE](NOTICE). This recipe copies none of its code: the
image fetches it from its own repository at build time and runs its own installer and launcher.
