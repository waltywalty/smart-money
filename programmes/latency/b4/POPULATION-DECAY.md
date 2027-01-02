# B4 - population decay log

One row per run, appended, never edited. `resolving` requires 2xx **and** a separating
control on that host. Rows are comparable **only within a vantage**, and a url counts as
**decayed only when it fails from both**.

## Prior readings, preserved - they predate the vantage-comparison format

| run | when | from | resolving | note |
|---|---|---|---:|---|
| #1 | 2026-08-20T07:36Z | vm | 125 / 125 | manual, seeding the series |
| #2 | 2026-08-20T08:22Z | **ci** | **119 / 125** | committed `e4e37b7` by `github-actions[bot]` |

**Run #2's six "failures" all returned 200 or 206 from the VM minutes later** -
`bloomberg.com/billionaires/` 403 -> 206 (52 markets), `kenpom.com/index.php` 403 -> 200
(43), `hitsdailydouble.com/charts/hits-top-50` transport-fail -> 200 (3),
`defillama.com/stablecoins` 403 -> 200 (1), `gov.il/.../central-elections-committee/...`
403 -> 206 (1), `hitsdailydouble.com/sales_plus_streaming` transport-fail -> 200 (1).
**None of it was decay.** That is why the format changed: the two readings now travel
together, with the age of the other vantage's reading stated, so a comparison against a
stale baseline is visible as one.

## The series

| run (UTC) | from | urls | resolving | not 2xx | control void | vs other vantage | DECAYED (both) | markets resolving |
|---|---|---:|---:|---:|---:|---|---:|---:|
| 2026-08-20T09:17Z | vm | 125 | **125** | 0 | 0 | no ci reading yet | **0** | 5274 |

```b4state
{"vantage": "vm", "stamp": "2026-08-20T09:17Z", "epoch": 1787217456, "resolving": 125, "failed": []}
```
| 2026-08-21T06:03Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 20.8h old) | **0** | 5177 |

<details><summary>2026-08-21T06:03Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640085-CHI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a2e76e9ae8a36abb-MSP server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a2e76eaf9a7fa1d1-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a2e76edcedc56abb-MSP server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-21T06:03Z", "epoch": 1787292198, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-08-22T05:59Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 44.7h old) | **0** | 4801 |

<details><summary>2026-08-22T05:59Z [ci] - not 2xx (6)</summary>

- `0` https://pythdata.app/explore  (370 markets, $148,059)  `-`
- `0` https://nces.ed.gov/nationsreportcard/  (6 markets, $42,169)  `-`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kiad7000044-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a2efa5c2be9ec971-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a2efa5cf9ab1b8b1-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a2efa6005a3073f7-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-22T05:59Z", "epoch": 1787378353, "resolving": 119, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://nces.ed.gov/nationsreportcard/", "https://pythdata.app/explore", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-08-23T05:59Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 68.7h old) | **0** | 4944 |

<details><summary>2026-08-23T05:59Z [ci] - not 2xx (8)</summary>

- `403` https://www.ice.com/report-center  (10 markets, $2,915,972)  `cf-ray=a2f7e4777c584624-DFW server=cloudflare`
- `403` https://www.theice.com/products/213/WTI-Crude-Futures  (152 markets, $500,391)  `cf-ray=a2f7e4840807f0c2-DFW server=cloudflare`
- `403` https://www.theice.com/index  (23 markets, $104,934)  `cf-ray=a2f7e4840f4d6c5b-DFW server=cloudflare`
- `403` https://www.ice.com/report/10  (48 markets, $24,618)  `cf-ray=a2f7e47778fc42f9-DFW server=cloudflare`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120046-DFW`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a2f7e429bd7a2145-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a2f7e434fa8c4ff4-ATL server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a2f7e476d821d83b-DFW server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-23T05:59Z", "epoch": 1787464783, "resolving": 117, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.ice.com/report-center", "https://www.ice.com/report/10", "https://www.theice.com/index", "https://www.theice.com/products/213/WTI-Crude-Futures"]}
```
| 2026-08-24T06:08Z | ci | 125 | **118** | 7 | 0 | 0 both, 7 ci-only, 0 vm-only (vm 92.8h old) | **0** | 5157 |

<details><summary>2026-08-24T06:08Z [ci] - not 2xx (7)</summary>

- `0` https://international.tse.jus.br/en  (16 markets, $26,156)  `-`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-hhr-khhr2060021-HHR`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3002d3f0e1f08ab-LAX server=cloudflare`
- `0` https://hitsdailydouble.com/sales_plus_streaming  (1 markets, $0)  `-`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3002d52684f14a7-LAX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3002d8fac0df835-LAX server=cloudflare`
- `0` https://www.hitsdailydouble.com/charts/hits-top-50  (3 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-24T06:08Z", "epoch": 1787551684, "resolving": 118, "failed": ["https://defillama.com/stablecoins", "https://hitsdailydouble.com/sales_plus_streaming", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.hitsdailydouble.com/charts/hits-top-50"]}
```
| 2026-08-25T06:03Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 116.8h old) | **0** | 5175 |

<details><summary>2026-08-25T06:03Z [ci] - not 2xx (6)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bur-kbur8200064-BUR`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a308635d4b4c2adf-LAX server=cloudflare`
- `301` https://hitsdailydouble.com/sales_plus_streaming  (1 markets, $0)  `server=Netlify`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a308636b0bd0490e-LAX server=cloudflare`
- `0` https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?n=PET&s=WCSSTUS1&f=W  (1 markets, $0)  `-`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a30863bbff738c16-LAX server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-25T06:03Z", "epoch": 1787637786, "resolving": 119, "failed": ["https://defillama.com/stablecoins", "https://hitsdailydouble.com/sales_plus_streaming", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?n=PET&s=WCSSTUS1&f=W", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-08-26T06:04Z | ci | 125 | **120** | 5 | 0 | 0 both, 5 ci-only, 0 vm-only (vm 140.8h old) | **0** | 5167 |

<details><summary>2026-08-26T06:04Z [ci] - not 2xx (5)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200171-IAD`
- `0` https://portwatch.imf.org/pages/chokepoint4  (10 markets, $2,729)  `-`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a310a38def7d81f4-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a310a398fd059c54-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a310a3babea4780e-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-26T06:04Z", "epoch": 1787724286, "resolving": 120, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://portwatch.imf.org/pages/chokepoint4", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-08-27T16:48Z | ci | 125 | **120** | 5 | 0 | 0 both, 5 ci-only, 0 vm-only (vm 175.5h old) | **0** | 5176 |

<details><summary>2026-08-27T16:48Z [ci] - not 2xx (5)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-sjc1000142-SJC`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a31c8f6b7e2fdcfe-SJC server=cloudflare`
- `308` https://hitsdailydouble.com/sales_plus_streaming  (1 markets, $0)  `server=Netlify`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a31c8f7afe7aeb26-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a31c8fe26a67cefe-SJC server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-27T16:48Z", "epoch": 1787849297, "resolving": 120, "failed": ["https://defillama.com/stablecoins", "https://hitsdailydouble.com/sales_plus_streaming", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-08-28T17:42Z | ci | 125 | **113** | 12 | 0 | 0 both, 12 ci-only, 0 vm-only (vm 200.4h old) | **0** | 4908 |

<details><summary>2026-08-28T17:42Z [ci] - not 2xx (12)</summary>

- `403` https://www.ice.com/report-center  (10 markets, $2,915,972)  `cf-ray=a3251c9658e26e66-DFW server=cloudflare`
- `403` https://www.theice.com/products/213/WTI-Crude-Futures  (152 markets, $500,391)  `cf-ray=a3251cb23b10a9f5-DFW server=cloudflare`
- `403` https://www.theice.com/index  (23 markets, $104,934)  `cf-ray=a3251cb10868e95a-DFW server=cloudflare`
- `0` https://international.tse.jus.br/en  (16 markets, $26,156)  `-`
- `403` https://www.ice.com/report/10  (48 markets, $24,618)  `cf-ray=a3251c9708986c66-DFW server=cloudflare`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210079-DFW`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3251c0e4b77eb02-DFW server=cloudflare`
- `0` https://hitsdailydouble.com/sales_plus_streaming  (1 markets, $0)  `-`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3251c22dc38b6f4-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3251c942d475cf4-DFW server=cloudflare`
- `0` https://www.hitsdailydouble.com/charts/hits-top-50  (3 markets, $0)  `-`
- `0` https://www.un.org/dgacm/en/content/protocol/hshgnfa  (16 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-28T17:42Z", "epoch": 1787938966, "resolving": 113, "failed": ["https://defillama.com/stablecoins", "https://hitsdailydouble.com/sales_plus_streaming", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.hitsdailydouble.com/charts/hits-top-50", "https://www.ice.com/report-center", "https://www.ice.com/report/10", "https://www.theice.com/index", "https://www.theice.com/products/213/WTI-Crude-Futures", "https://www.un.org/dgacm/en/content/protocol/hshgnfa"]}
```
| 2026-08-29T11:47Z | ci | 125 | **118** | 7 | 0 | 0 both, 7 ci-only, 0 vm-only (vm 218.5h old) | **0** | 5133 |

<details><summary>2026-08-29T11:47Z [ci] - not 2xx (7)</summary>

- `0` https://www.whitehouse.gov/administration/executive-office-of-the-president/  (37 markets, $43,018,413)  `-`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120057-DFW`
- `403` https://app.rwa.xyz/treasuries  (6 markets, $1,032)  `cf-ray=a32b51ee2bebad26-MSP server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a32b51f18ad64c92-MSP server=cloudflare`
- `301` https://hitsdailydouble.com/sales_plus_streaming  (1 markets, $0)  `server=Netlify`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a32b5200a8a6a203-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a32b5240ad11a1fa-MSP server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-29T11:47Z", "epoch": 1788004063, "resolving": 118, "failed": ["https://app.rwa.xyz/treasuries", "https://defillama.com/stablecoins", "https://hitsdailydouble.com/sales_plus_streaming", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.whitehouse.gov/administration/executive-office-of-the-president/"]}
```
| 2026-08-30T10:40Z | ci | 125 | **118** | 7 | 0 | 0 both, 7 ci-only, 0 vm-only (vm 241.4h old) | **0** | 5167 |

<details><summary>2026-08-30T10:40Z [ci] - not 2xx (7)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210141-DFW`
- `403` https://app.rwa.xyz/treasuries  (6 markets, $1,032)  `cf-ray=a3332ca29ff819ca-MSP server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3332ca58b23acf6-MSP server=cloudflare`
- `0` https://hitsdailydouble.com/sales_plus_streaming  (1 markets, $0)  `-`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3332cb4bc03acd8-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3332cff9af5acf3-MSP server=cloudflare`
- `0` https://www.hitsdailydouble.com/charts/hits-top-50  (3 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-30T10:40Z", "epoch": 1788086435, "resolving": 118, "failed": ["https://app.rwa.xyz/treasuries", "https://defillama.com/stablecoins", "https://hitsdailydouble.com/sales_plus_streaming", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.hitsdailydouble.com/charts/hits-top-50"]}
```
| 2026-08-31T11:50Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 266.5h old) | **0** | 5170 |

<details><summary>2026-08-31T11:50Z [ci] - not 2xx (6)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-sjc1000141-SJC`
- `403` https://app.rwa.xyz/treasuries  (6 markets, $1,032)  `cf-ray=a33bd02bfc726803-SJC server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a33bd02e781f8123-SJC server=cloudflare`
- `0` https://hitsdailydouble.com/sales_plus_streaming  (1 markets, $0)  `-`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a33bd03b2a7ce612-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a33bd0987b52042c-SJC server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-08-31T11:50Z", "epoch": 1788177010, "resolving": 119, "failed": ["https://app.rwa.xyz/treasuries", "https://defillama.com/stablecoins", "https://hitsdailydouble.com/sales_plus_streaming", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-01T10:26Z | ci | 125 | **120** | 5 | 0 | 0 both, 5 ci-only, 0 vm-only (vm 289.1h old) | **0** | 5174 |

<details><summary>2026-09-01T10:26Z [ci] - not 2xx (5)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120135-DFW`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3439263dcdee895-MSP server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a343926f98bea1c4-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a343929a39b3e02b-MSP server=cloudflare`
- `0` https://www.hitsdailydouble.com/charts/hits-top-50  (3 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-01T10:26Z", "epoch": 1788258369, "resolving": 120, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.hitsdailydouble.com/charts/hits-top-50"]}
```
| 2026-09-02T09:54Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 312.6h old) | **0** | 4940 |

<details><summary>2026-09-02T09:54Z [ci] - not 2xx (10)</summary>

- `403` https://www.ice.com/report-center  (10 markets, $2,915,972)  `cf-ray=a34ba1231fa91151-ORD server=cloudflare`
- `403` https://www.theice.com/products/213/WTI-Crude-Futures  (152 markets, $500,391)  `cf-ray=a34ba155e933cc6e-ORD server=cloudflare`
- `403` https://www.theice.com/index  (23 markets, $104,934)  `cf-ray=a34ba1556b221151-ORD server=cloudflare`
- `403` https://www.ice.com/report/10  (48 markets, $24,618)  `cf-ray=a34ba123691ac959-ORD server=cloudflare`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640025-CHI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a34ba0e56db0b4c1-ORD server=cloudflare`
- `0` https://hitsdailydouble.com/sales_plus_streaming  (1 markets, $0)  `-`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a34ba0f1cdb538bd-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a34ba121bc1d0ea2-ORD server=cloudflare`
- `0` https://www.hitsdailydouble.com/charts/hits-top-50  (3 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-02T09:54Z", "epoch": 1788342850, "resolving": 115, "failed": ["https://defillama.com/stablecoins", "https://hitsdailydouble.com/sales_plus_streaming", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.hitsdailydouble.com/charts/hits-top-50", "https://www.ice.com/report-center", "https://www.ice.com/report/10", "https://www.theice.com/index", "https://www.theice.com/products/213/WTI-Crude-Futures"]}
```
| 2026-09-03T10:04Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 336.8h old) | **0** | 5177 |

<details><summary>2026-09-03T10:04Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kiad7000132-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a353ee42f91782c9-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a353ee4eb9f0208e-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a353ee711df37ce6-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-03T10:04Z", "epoch": 1788429892, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-04T09:55Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 360.6h old) | **0** | 5177 |

<details><summary>2026-09-04T09:55Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200081-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a35c1e62bacae670-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a35c1e6d2e1b094f-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a35c1e9d8d70eb77-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-04T09:55Z", "epoch": 1788515748, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-05T09:19Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 384.0h old) | **0** | 5177 |

<details><summary>2026-09-05T09:19Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pao-kpao1770022-PAO`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a36426ca0a3933fc-SJC server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a36426d77fa14fd0-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a364270f0ddd1643-SJC server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-05T09:19Z", "epoch": 1788599985, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-06T09:39Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 408.4h old) | **0** | 4944 |

<details><summary>2026-09-06T09:39Z [ci] - not 2xx (8)</summary>

- `403` https://www.ice.com/report-center  (10 markets, $2,915,972)  `cf-ray=a36c81c24ede1762-IAD server=cloudflare`
- `403` https://www.theice.com/products/213/WTI-Crude-Futures  (152 markets, $500,391)  `cf-ray=a36c81d25ce9fe3b-IAD server=cloudflare`
- `403` https://www.theice.com/index  (23 markets, $104,934)  `cf-ray=a36c81d1d984c0d6-IAD server=cloudflare`
- `403` https://www.ice.com/report/10  (48 markets, $24,618)  `cf-ray=a36c81c28d73d64b-IAD server=cloudflare`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kiad7000059-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a36c818b2a575316-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a36c8196dbe4c979-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a36c81c00917cd88-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-06T09:39Z", "epoch": 1788687582, "resolving": 117, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.ice.com/report-center", "https://www.ice.com/report/10", "https://www.theice.com/index", "https://www.theice.com/products/213/WTI-Crude-Futures"]}
```
| 2026-09-07T10:42Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 433.4h old) | **0** | 5177 |

<details><summary>2026-09-07T10:42Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200101-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3751b3a5921c940-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3751b44bd4a34a5-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3751b68afe51216-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-07T10:42Z", "epoch": 1788777772, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-08T10:04Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 456.8h old) | **0** | 5177 |

<details><summary>2026-09-08T10:04Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300076-BFI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a37d20f0ec726813-SEA server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a37d21008e83fcac-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a37d2131cae2b999-SEA server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-08T10:04Z", "epoch": 1788861883, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-09T10:05Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 480.8h old) | **0** | 5177 |

<details><summary>2026-09-09T10:05Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300086-BFI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3855fda7c32b9e2-SEA server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3855fe609350d2e-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a385601f0d0b17fe-SEA server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-09T10:05Z", "epoch": 1788948345, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-10T10:02Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 504.7h old) | **0** | 5177 |

<details><summary>2026-09-10T10:02Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200073-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a38d97c52aa68c9d-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a38d97cf2f3a9c37-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a38d97f39f1e883c-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-10T10:02Z", "epoch": 1789034522, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-11T09:59Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 528.7h old) | **0** | 5177 |

<details><summary>2026-09-11T09:59Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pao-kpao1770039-PAO`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a395d1fd2a2b156b-SJC server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a395d2078e54e8c2-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a395d241d9c9938c-SJC server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-11T09:59Z", "epoch": 1789120791, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-12T09:34Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 552.3h old) | **0** | 5177 |

<details><summary>2026-09-12T09:34Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-sjc10039-SJC`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a39deac53ac937c1-SJC server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a39dead11dfcac07-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a39deb00ce1beb21-SJC server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-12T09:34Z", "epoch": 1789205694, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-13T10:36Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 577.3h old) | **0** | 5177 |

<details><summary>2026-09-13T10:36Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200052-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3a682680d19e643-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3a682734b87cba9-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3a682a7aa31205e-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-13T10:36Z", "epoch": 1789295794, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-14T10:58Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 601.7h old) | **0** | 5177 |

<details><summary>2026-09-14T10:58Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300060-BFI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3aedf48ae3175d9-SEA server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3aedf546d1ae2da-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3aedf87194f9692-SEA server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-14T10:58Z", "epoch": 1789383482, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-15T10:25Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 625.1h old) | **0** | 5177 |

<details><summary>2026-09-15T10:25Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pao-kpao1770029-PAO`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3b6ecf40944ed40-SJC server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3b6ecfeb9332511-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3b6ed333ae25f13-SJC server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-15T10:25Z", "epoch": 1789467928, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-16T10:16Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 649.0h old) | **0** | 4944 |

<details><summary>2026-09-16T10:16Z [ci] - not 2xx (8)</summary>

- `403` https://www.ice.com/report-center  (10 markets, $2,915,972)  `cf-ray=a3bf1dd9de22b2dc-ORD server=cloudflare`
- `403` https://www.theice.com/products/213/WTI-Crude-Futures  (152 markets, $500,391)  `cf-ray=a3bf1df26ebac959-ORD server=cloudflare`
- `403` https://www.theice.com/index  (23 markets, $104,934)  `cf-ray=a3bf1df1ec46fa1d-ORD server=cloudflare`
- `403` https://www.ice.com/report/10  (48 markets, $24,618)  `cf-ray=a3bf1dda1d3fc9f2-ORD server=cloudflare`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640040-CHI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3bf1daacb57d300-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3bf1db65e52e82e-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3bf1dd6cb69cc6e-ORD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-16T10:16Z", "epoch": 1789553810, "resolving": 117, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.ice.com/report-center", "https://www.ice.com/report/10", "https://www.theice.com/index", "https://www.theice.com/products/213/WTI-Crude-Futures"]}
```
| 2026-09-17T10:24Z | ci | 125 | **120** | 5 | 0 | 0 both, 5 ci-only, 0 vm-only (vm 673.1h old) | **0** | 5173 |

<details><summary>2026-09-17T10:24Z [ci] - not 2xx (5)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200111-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3c7666e0c2cc9bd-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3c76678ec8557fc-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3c766a22810d600-IAD server=cloudflare`
- `403` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-17T10:24Z", "epoch": 1789640676, "resolving": 120, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-09-18T10:02Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 696.7h old) | **0** | 5177 |

<details><summary>2026-09-18T10:02Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-phx1710100-PHX`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3cf834dfb160c4e-LAX server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3cf8359fc96475b-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3cf838c9c3629ab-LAX server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-18T10:02Z", "epoch": 1789725745, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-19T09:43Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 720.4h old) | **0** | 5141 |

<details><summary>2026-09-19T09:43Z [ci] - not 2xx (6)</summary>

- `0` https://www.maine.gov/sos  (3 markets, $34,894)  `-`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210143-DFW`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3d7a480fa467c57-DFW server=cloudflare`
- `0` https://gol.gg/esports/home  (33 markets, $0)  `-`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3d7a48e384b9d60-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3d7a4e38ea99abe-DFW server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-19T09:43Z", "epoch": 1789811013, "resolving": 119, "failed": ["https://defillama.com/stablecoins", "https://gol.gg/esports/home", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos"]}
```
| 2026-09-20T10:05Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 744.8h old) | **0** | 4940 |

<details><summary>2026-09-20T10:05Z [ci] - not 2xx (9)</summary>

- `403` https://www.ice.com/report-center  (10 markets, $2,915,972)  `cf-ray=a3e002bddda3e172-LAX server=cloudflare`
- `403` https://www.theice.com/products/213/WTI-Crude-Futures  (152 markets, $500,391)  `cf-ray=a3e002f0dcd6196e-LAX server=cloudflare`
- `403` https://www.theice.com/index  (23 markets, $104,934)  `cf-ray=a3e002f00961b103-LAX server=cloudflare`
- `403` https://www.ice.com/report/10  (48 markets, $24,618)  `cf-ray=a3e002be4e782ae9-LAX server=cloudflare`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-hhr-khhr2060041-HHR`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3e002750bfa502d-LAX server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3e00280cbc9d498-LAX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3e002b949bb1172-LAX server=cloudflare`
- `403` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-20T10:05Z", "epoch": 1789898725, "resolving": 116, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.ice.com/report-center", "https://www.ice.com/report/10", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.theice.com/index", "https://www.theice.com/products/213/WTI-Crude-Futures"]}
```
| 2026-09-21T11:05Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 769.8h old) | **0** | 5177 |

<details><summary>2026-09-21T11:05Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kiad7000120-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3e8972dd923ea3a-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3e89737db7d0db7-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3e8975e1f4e0571-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-21T11:05Z", "epoch": 1789988703, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-22T10:18Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 793.0h old) | **0** | 5177 |

<details><summary>2026-09-22T10:18Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640069-CHI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3f090272ec5e80c-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3f09036db3922f7-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3f09060bce4863e-ORD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-22T10:18Z", "epoch": 1790072301, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-23T10:16Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 817.0h old) | **0** | 5177 |

<details><summary>2026-09-23T10:16Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640080-CHI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a3f8cadb0833b6b1-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a3f8cae6ce1eb7cd-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a3f8cb09e873b2dc-ORD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-23T10:16Z", "epoch": 1790158590, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-24T10:30Z | ci | 125 | **120** | 5 | 0 | 0 both, 5 ci-only, 0 vm-only (vm 841.2h old) | **0** | 5173 |

<details><summary>2026-09-24T10:30Z [ci] - not 2xx (5)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pao-kpao1770073-PAO`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4011c17f88146f8-SJC server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4011c235cf8ed3e-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4011c5fae09cff5-SJC server=cloudflare`
- `403` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-24T10:30Z", "epoch": 1790245806, "resolving": 120, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-09-25T10:32Z | ci | 125 | **121** | 4 | 0 | 0 both, 4 ci-only, 0 vm-only (vm 865.2h old) | **0** | 5177 |

<details><summary>2026-09-25T10:32Z [ci] - not 2xx (4)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640027-CHI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4095d178a678243-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4095d21fdc8c9c1-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4095d42999e61a6-ORD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-25T10:32Z", "epoch": 1790332352, "resolving": 121, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-26T10:13Z | ci | 125 | **120** | 5 | 0 | 0 both, 5 ci-only, 0 vm-only (vm 888.9h old) | **0** | 5173 |

<details><summary>2026-09-26T10:13Z [ci] - not 2xx (5)</summary>

- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640081-CHI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4117f28adc1b837-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4117f365c7d803a-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4117f5b5ec3eaef-ORD server=cloudflare`
- `403` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-26T10:13Z", "epoch": 1790417633, "resolving": 120, "failed": ["https://defillama.com/stablecoins", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-09-27T10:43Z | ci | 125 | **120** | 5 | 0 | 0 both, 5 ci-only, 0 vm-only (vm 913.4h old) | **0** | 5161 |

<details><summary>2026-09-27T10:43Z [ci] - not 2xx (5)</summary>

- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kiad7000184-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a419e87c3faa98aa-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a419e88629bdd643-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a419e8aadc87b4a7-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-27T10:43Z", "epoch": 1790505839, "resolving": 120, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-28T11:58Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 938.7h old) | **0** | 5124 |

<details><summary>2026-09-28T11:58Z [ci] - not 2xx (6)</summary>

- `403` https://www.whitehouse.gov/administration/executive-office-of-the-president/  (37 markets, $43,018,413)  `server=nginx`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640061-CHI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a42293b7f81a9a31-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a42293c4a8997317-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a42293ef8c9358ee-ORD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-28T11:58Z", "epoch": 1790596734, "resolving": 119, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.whitehouse.gov/administration/executive-office-of-the-president/"]}
```
| 2026-09-29T11:33Z | ci | 125 | **120** | 5 | 0 | 0 both, 5 ci-only, 0 vm-only (vm 962.3h old) | **0** | 5161 |

<details><summary>2026-09-29T11:33Z [ci] - not 2xx (5)</summary>

- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200139-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a42aabec883a2d14-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a42aabf6fe24d633-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a42aac169c18a5ff-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-29T11:33Z", "epoch": 1790681612, "resolving": 120, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-09-30T11:21Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 986.1h old) | **0** | 5157 |

<details><summary>2026-09-30T11:21Z [ci] - not 2xx (6)</summary>

- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bur-kbur8200080-BUR`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a432d77aad4414ef-DFW server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a432d785cc91e93a-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a432d7ba1f578ad4-LAX server=cloudflare`
- `403` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-09-30T11:21Z", "epoch": 1790767283, "resolving": 119, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-10-01T11:48Z | ci | 125 | **120** | 5 | 0 | 0 both, 5 ci-only, 0 vm-only (vm 1010.5h old) | **0** | 5161 |

<details><summary>2026-10-01T11:48Z [ci] - not 2xx (5)</summary>

- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640066-CHI`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a43b3c2a2d11eace-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a43b3c382f51d836-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a43b3c680ac5511c-MSP server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-01T11:48Z", "epoch": 1790855292, "resolving": 120, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-10-02T11:20Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 1034.0h old) | **0** | 5157 |

<details><summary>2026-10-02T11:20Z [ci] - not 2xx (6)</summary>

- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kiad7000122-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a44350e47cdb170d-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a44350efe8d95668-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a443511b1fda12f2-IAD server=cloudflare`
- `403` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-02T11:20Z", "epoch": 1790940028, "resolving": 119, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-10-03T10:35Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 1057.3h old) | **0** | 5157 |

<details><summary>2026-10-03T10:35Z [ci] - not 2xx (6)</summary>

- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pao-kpao1770077-PAO`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a44b4ce36feceb21-SJC server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a44b4ceebbc4f2cb-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a44b4d23b982e19d-SJC server=cloudflare`
- `403` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-03T10:35Z", "epoch": 1791023747, "resolving": 119, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-10-04T11:16Z | ci | 125 | **120** | 5 | 0 | 0 both, 5 ci-only, 0 vm-only (vm 1082.0h old) | **0** | 5161 |

<details><summary>2026-10-04T11:16Z [ci] - not 2xx (5)</summary>

- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200086-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a453c669f905a6be-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a453c6743a64500d-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a453c68fef2c658c-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-04T11:16Z", "epoch": 1791112612, "resolving": 120, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-10-05T12:36Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 1107.3h old) | **0** | 5155 |

<details><summary>2026-10-05T12:36Z [ci] - not 2xx (6)</summary>

- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-phx1710094-PHX`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a45c783d089c5150-LAX server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a45c784968b3f7c5-LAX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a45c7875fa862b6f-LAX server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-05T12:36Z", "epoch": 1791203783, "resolving": 119, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://secure.actblue.com/directory", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-10-06T12:13Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 1130.9h old) | **0** | 5155 |

<details><summary>2026-10-06T12:13Z [ci] - not 2xx (6)</summary>

- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200047-IAD`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a464936e0e8ef36e-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a464937b0f044a43-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a464939e1834fb02-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-06T12:13Z", "epoch": 1791288781, "resolving": 119, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://secure.actblue.com/directory", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-10-07T11:59Z | ci | 125 | **119** | 6 | 0 | 0 both, 6 ci-only, 0 vm-only (vm 1154.7h old) | **0** | 5155 |

<details><summary>2026-10-07T11:59Z [ci] - not 2xx (6)</summary>

- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210154-DFW`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a46cbccd7b393596-DFW server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a46cbcd62e6e067b-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a46cbd145fdd2be4-DFW server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-07T11:59Z", "epoch": 1791374364, "resolving": 119, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://secure.actblue.com/directory", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-10-08T12:14Z | ci | 125 | **113** | 12 | 0 | 0 both, 12 ci-only, 0 vm-only (vm 1178.9h old) | **0** | 4894 |

<details><summary>2026-10-08T12:14Z [ci] - not 2xx (12)</summary>

- `403` https://www.ice.com/report-center  (10 markets, $2,915,972)  `cf-ray=a47510009e3c51b1-DFW server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4750fd5be98e552-DFW server=cloudflare`
- `403` https://www.theice.com/products/213/WTI-Crude-Futures  (152 markets, $500,391)  `cf-ray=a475103488edf03a-DFW server=cloudflare`
- `403` https://www.theice.com/index  (23 markets, $104,934)  `cf-ray=a4751033fbce477f-DFW server=cloudflare`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.ice.com/report/10  (48 markets, $24,618)  `cf-ray=a47510010bc98b33-DFW server=cloudflare`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210117-DFW`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `0` https://portwatch.imf.org/pages/chokepoint2  (10 markets, $420)  `-`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4750fae8c776c3d-DFW server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4750fbd1d805136-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4750fffa9fe474c-DFW server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-08T12:14Z", "epoch": 1791461653, "resolving": 113, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://portwatch.imf.org/pages/chokepoint2", "https://secure.actblue.com/directory", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.ice.com/report-center", "https://www.ice.com/report/10", "https://www.theice.com/index", "https://www.theice.com/products/213/WTI-Crude-Futures"]}
```
| 2026-10-09T12:05Z | ci | 125 | **118** | 7 | 0 | 0 both, 7 ci-only, 0 vm-only (vm 1202.8h old) | **0** | 5137 |

<details><summary>2026-10-09T12:05Z [ci] - not 2xx (7)</summary>

- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a47d40d4296cbd10-LAX server=cloudflare`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-phx1710063-PHX`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a47d40857a3bde63-LAX server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a47d40944aa12f08-LAX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a47d40ef7e7fdc36-LAX server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-09T12:05Z", "epoch": 1791547536, "resolving": 118, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://secure.actblue.com/directory", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-10-10T11:21Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 1226.1h old) | **0** | 5136 |

<details><summary>2026-10-10T11:21Z [ci] - not 2xx (8)</summary>

- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4853e0a68e7a606-IAD server=cloudflare`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200040-IAD`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4853def39657c67-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4853dfbb9ec38e8-IAD server=cloudflare`
- `0` https://portwatch.imf.org/pages/6b1814d64903461b98144a6cc25eb79c  (3 markets, $0)  `-`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4853e1b0967ea88-IAD server=cloudflare`
- `403` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-10T11:21Z", "epoch": 1791631311, "resolving": 117, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://portwatch.imf.org/pages/6b1814d64903461b98144a6cc25eb79c", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-10-11T11:35Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 1250.3h old) | **0** | 5101 |

<details><summary>2026-10-11T11:35Z [ci] - not 2xx (8)</summary>

- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a48d8ff2cafb27e0-DFW server=cloudflare`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-qro-mmqt1070056-QRO`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiGHost`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a48d8fabaf264642-DFW server=cloudflare`
- `301` https://gol.gg/esports/home  (33 markets, $0)  `server=Apache/2.4.62 (Ubuntu)`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a48d8fcacb4ef887-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a48d902cc878030e-DFW server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-11T11:35Z", "epoch": 1791718554, "resolving": 117, "failed": ["https://defillama.com/stablecoins", "https://gol.gg/esports/home", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.senate.gov/legislative/TieVotes.htm"]}
```
| 2026-10-12T13:32Z | ci | 125 | **118** | 7 | 0 | 0 both, 7 ci-only, 0 vm-only (vm 1276.3h old) | **0** | 5139 |

<details><summary>2026-10-12T13:32Z [ci] - not 2xx (7)</summary>

- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a49678970d6be16d-SJC server=cloudflare`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pao-kpao1770082-PAO`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a49678776cd22519-SJC server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4967880fd4f720c-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a49678aefbaff497-SJC server=cloudflare`
- `403` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-12T13:32Z", "epoch": 1791811965, "resolving": 118, "failed": ["https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-10-13T12:56Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 1299.6h old) | **0** | 5056 |

<details><summary>2026-10-13T12:56Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a49e80a0d879e9b1-DFW server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a49e80b0cc37c3bc-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a49e8089ca9df098-DFW server=cloudflare`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120145-DFW`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a49e8089da74bd3d-DFW server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a49e808bf8ecfbb1-DFW server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a49e809fca755130-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a49e80d8efaa4662-DFW server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-13T12:56Z", "epoch": 1791896185, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-10-14T10:34Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 1321.3h old) | **0** | 5056 |

<details><summary>2026-10-14T10:34Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4a5eec2afe417ee-SJC server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4a5eed82d0aed35-SJC server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4a5eeb51bc938c7-SJC server=cloudflare`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pao-kpao1770042-PAO`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4a5eeb539680793-SJC server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4a5eeb619915c21-SJC server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4a5eec22f0941ce-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4a5eef249682a0c-SJC server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-14T10:34Z", "epoch": 1791974097, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-10-15T10:17Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 1345.0h old) | **0** | 5056 |

<details><summary>2026-10-15T10:17Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4ae127e691145ff-DFW server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4ae12a1483fd0c2-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4ae12670ece468f-DFW server=cloudflare`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210151-DFW`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4ae1267099c4c1c-DFW server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4ae12690d5437fa-DFW server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4ae127d6f4346d4-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4ae12bbb9642b15-DFW server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-15T10:17Z", "epoch": 1792059447, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page"]}
```
| 2026-10-16T10:06Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 1368.8h old) | **0** | 5050 |

<details><summary>2026-10-16T10:06Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4b63ebe7dae1974-DFW server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4b63ecec8ad6287-DFW server=cloudflare`
- `0` https://www.who.int/emergencies/situations  (3 markets, $758,217)  `-`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4b63eb108606be6-DFW server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120100-DFW`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4b63eb0ecfe6b59-DFW server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4b63eb2d81869de-DFW server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4b63ebdaf8d6b6a-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4b63ee7b9156bae-DFW server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-16T10:06Z", "epoch": 1792145168, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.who.int/emergencies/situations"]}
```
| 2026-10-17T09:39Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 1392.4h old) | **0** | 5049 |

<details><summary>2026-10-17T09:39Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4be55c0cc3ba21b-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4be55db0e384c97-MSP server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4be55afcefce895-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640070-CHI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4be55afcf334c97-MSP server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4be55b1fc267816-MSP server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4be55c04feafc89-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4be55ef7836accc-MSP server=cloudflare`
- `403` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-17T09:39Z", "epoch": 1792229986, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-10-18T09:52Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 1416.6h old) | **0** | 5053 |

<details><summary>2026-10-18T09:52Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4c6a63ab8bfc274-SEA server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4c6a6572f460da3-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4c6a62abbf8f328-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300089-BFI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4c6a62ad92a6cc2-SEA server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4c6a62ccc86dcfb-SEA server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4c6a63a1d05065f-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4c6a6725c3e76da-SEA server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-18T09:52Z", "epoch": 1792317155, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos"]}
```
| 2026-10-19T11:13Z | ci | 125 | **111** | 14 | 0 | 0 both, 14 ci-only, 0 vm-only (vm 1441.9h old) | **0** | 4820 |

<details><summary>2026-10-19T11:13Z [ci] - not 2xx (14)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4cf5ac83e452030-IAD server=cloudflare`
- `403` https://www.ice.com/report-center  (10 markets, $2,915,972)  `cf-ray=a4cf5affccc9c99c-IAD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4cf5add386be6c7-IAD server=cloudflare`
- `403` https://www.theice.com/products/213/WTI-Crude-Futures  (152 markets, $500,391)  `cf-ray=a4cf5b1fdf1be72b-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4cf5abc8ccfc946-IAD server=cloudflare`
- `403` https://www.theice.com/index  (23 markets, $104,934)  `cf-ray=a4cf5b1f4a622913-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.ice.com/report/10  (48 markets, $24,618)  `cf-ray=a4cf5b000be937bb-IAD server=cloudflare`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kiad7000086-IAD`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4cf5abc8bd2f2d1-IAD server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4cf5abe0bd889b6-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4cf5ac7bc187bb6-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4cf5afee9bc9b21-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-19T11:13Z", "epoch": 1792408438, "resolving": 111, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.ice.com/report-center", "https://www.ice.com/report/10", "https://www.maine.gov/sos", "https://www.theice.com/index", "https://www.theice.com/products/213/WTI-Crude-Futures"]}
```
| 2026-10-20T10:24Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 1465.1h old) | **0** | 5051 |

<details><summary>2026-10-20T10:24Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4d74fa15e906e2c-LAX server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4d74fc17f1c2f11-LAX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4d74f87899b1bcd-LAX server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `0` https://www.epa.gov/ghgemissions/inventory-us-greenhouse-gas-emissions-and-sinks  (2 markets, $9,264)  `-`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bur-kbur8200104-BUR`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4d74f87ae10c89a-LAX server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4d74f89bb1423ba-LAX server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4d74fa0b9dea143-LAX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4d74fdcb90fdbaa-LAX server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-20T10:24Z", "epoch": 1792491867, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.epa.gov/ghgemissions/inventory-us-greenhouse-gas-emissions-and-sinks", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos"]}
```
| 2026-10-21T10:33Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 1489.3h old) | **0** | 5053 |

<details><summary>2026-10-21T10:33Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4df9abeae99ad9e-IAD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4df9ad83e953019-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4df9aae28a3c06c-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-khef600048-IAD`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4df9aae2b497c74-IAD server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4df9aafdd32aa3a-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4df9abe082ecd01-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4df9af97be84fca-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-21T10:33Z", "epoch": 1792578829, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos"]}
```
| 2026-10-22T10:37Z | ci | 125 | **112** | 13 | 0 | 0 both, 13 ci-only, 0 vm-only (vm 1513.3h old) | **0** | 5045 |

<details><summary>2026-10-22T10:37Z [ci] - not 2xx (13)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4e7dcfc2a3975bf-SEA server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4e7dd2bb80d0a5e-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4e7dce44a97eb43-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `503` https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/global/time-series  (1 markets, $34,817)  `server=Apache`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `503` https://www.ncdc.noaa.gov/cag/global/time-series  (6 markets, $9,939)  `server=Apache`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300041-BFI`
- `0` https://data.worldbank.org/indicator/SI.POV.GINI?locations=US  (1 markets, $6,208)  `-`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4e7dce4595a75b4-SEA server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4e7dce6cd9debcf-SEA server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4e7dcfb78db908e-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4e7dd500e3fad72-SEA server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-22T10:37Z", "epoch": 1792665433, "resolving": 112, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://data.worldbank.org/indicator/SI.POV.GINI?locations=US", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.ncdc.noaa.gov/cag/global/time-series", "https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/global/time-series"]}
```
| 2026-10-23T10:29Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 1537.2h old) | **0** | 5053 |

<details><summary>2026-10-23T10:29Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4f00f463f2d2b03-SEA server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4f00f644ff277a3-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4f00f36e85aeb7b-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300050-BFI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4f00f36fd26a377-SEA server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4f00f389c58e7f7-SEA server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4f00f459ba47684-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4f00f7c9ae66a40-SEA server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-23T10:29Z", "epoch": 1792751375, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos"]}
```
| 2026-10-24T09:46Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 1560.5h old) | **0** | 5044 |

<details><summary>2026-10-24T09:46Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a4f80e1a7a4afa23-ORD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a4f80e288fe8e74c-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a4f80e0cdb73feda-ORD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640052-CHI`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a4f80e0cd85ae450-ORD server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a4f80e0e7c042964-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a4f80e19d82efc26-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a4f80e396c0f2688-ORD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-24T09:46Z", "epoch": 1792835212, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm"]}
```
| 2026-10-25T10:07Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 1584.8h old) | **0** | 5044 |

<details><summary>2026-10-25T10:07Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a50069c24da1a21b-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a50069d0eca3fb43-MSP server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a50069b2b960ad0e-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120107-DFW`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a50069b2cf46a1ca-MSP server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a50069b4f898072c-MSP server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a50069c1acc2a1c7-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a50069e5d8806a43-MSP server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-25T10:07Z", "epoch": 1792922852, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm"]}
```
| 2026-10-26T11:31Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 1610.2h old) | **0** | 5044 |

<details><summary>2026-10-26T11:31Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a50922258bff91e9-LAX server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5092239cdbf2f64-LAX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a50922150c5fdcfa-LAX server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-phx1710060-PHX`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a50922151a932ec7-LAX server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a50922173f2bbf9e-LAX server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a5092224c9ca90fe-LAX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5092254eb45e1ee-LAX server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-26T11:31Z", "epoch": 1793014290, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm"]}
```
| 2026-10-27T10:56Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 1633.7h old) | **0** | 5044 |

<details><summary>2026-10-27T10:56Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5112c9c2a9a2996-IAD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5112ca51df592aa-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5112c883f165666-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-khef600066-IAD`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5112c883ec8e61b-IAD server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a5112c89cc7b05cc-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a5112c9bacd19b2e-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5112cbf4b33c99c-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-27T10:56Z", "epoch": 1793098607, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm"]}
```
| 2026-10-28T11:36Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 1658.3h old) | **0** | 5044 |

<details><summary>2026-10-28T11:36Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a519a4a87b93cf82-SJC server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a519a4bfcd4c5cfb-SJC server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a519a4993c25ebe7-SJC server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pao-kpao1770062-PAO`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a519a49939a28e9b-SJC server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a519a49acb27faec-SJC server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a519a4a7fe19545f-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a519a4dcbd4d1f07-SJC server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-28T11:36Z", "epoch": 1793187409, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm"]}
```
| 2026-10-29T11:44Z | ci | 125 | **112** | 13 | 0 | 0 both, 13 ci-only, 0 vm-only (vm 1682.4h old) | **0** | 5009 |

<details><summary>2026-10-29T11:44Z [ci] - not 2xx (13)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a521eca06e7f981a-SJC server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a521ecc12d05c8ce-SJC server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a521ec8dcd00fa22-SJC server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pao-kpao1770072-PAO`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a521ec8dd929168c-SJC server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a521ec8fcd197b83-SJC server=cloudflare`
- `0` https://gol.gg/esports/home  (33 markets, $0)  `-`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a521ec9ffd62c65e-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a521eceb9959ed40-SJC server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-29T11:44Z", "epoch": 1793274247, "resolving": 112, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://gol.gg/esports/home", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-10-30T11:36Z | ci | 125 | **112** | 13 | 0 | 0 both, 13 ci-only, 0 vm-only (vm 1706.3h old) | **0** | 5039 |

<details><summary>2026-10-30T11:36Z [ci] - not 2xx (13)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a52a1e6caea99181-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a52a1e851adf7816-MSP server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a52a1e5b7a44acea-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640096-CHI`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a52a1e5b8df2ad05-MSP server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a52a1e5dae19f310-MSP server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a52a1e6b9e2c1345-MSP server=cloudflare`
- `0` https://portwatch.imf.org/pages/6b1814d64903461b98144a6cc25eb79c  (3 markets, $0)  `-`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a52a1ea82e3807d1-MSP server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-30T11:36Z", "epoch": 1793360176, "resolving": 112, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://portwatch.imf.org/pages/6b1814d64903461b98144a6cc25eb79c", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-10-31T11:12Z | ci | 125 | **112** | 13 | 0 | 0 both, 13 ci-only, 0 vm-only (vm 1729.9h old) | **0** | 5036 |

<details><summary>2026-10-31T11:12Z [ci] - not 2xx (13)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a53238bba942aef5-ORD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a53238cce952e82c-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a53238adc89ed8ab-ORD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640094-CHI`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a53238adceaa7073-ORD server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a53238af28c4a0d5-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a53238bb39ea52dc-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a53238e1daceae82-ORD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-10-31T11:12Z", "epoch": 1793445131, "resolving": 112, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://secure.actblue.com/directory", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-01T12:00Z | ci | 125 | **112** | 13 | 0 | 0 both, 13 ci-only, 0 vm-only (vm 1754.7h old) | **0** | 5036 |

<details><summary>2026-11-01T12:00Z [ci] - not 2xx (13)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a53abd439e06e892-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a53abd58d87c812b-MSP server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a53abd30781ee895-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210071-DFW`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a53abd308be9a1f1-MSP server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a53abd324f9ca1e5-MSP server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a53abd435a324cbe-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a53abd76abf7511c-MSP server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-01T12:00Z", "epoch": 1793534447, "resolving": 112, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://secure.actblue.com/directory", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-02T13:49Z | ci | 125 | **112** | 13 | 0 | 0 both, 13 ci-only, 0 vm-only (vm 1780.5h old) | **0** | 5036 |

<details><summary>2026-11-02T13:49Z [ci] - not 2xx (13)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a54399a32b90a201-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a54399b13bd245d7-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a54399915fe729c6-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210053-DFW`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a54399913de28596-MSP server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a5439993d8da69dd-ORD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a54399a26ff7eb5a-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a54399d6f9aef6da-MSP server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-02T13:49Z", "epoch": 1793627359, "resolving": 112, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://secure.actblue.com/directory", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-03T12:59Z | ci | 125 | **111** | 14 | 0 | 0 both, 14 ci-only, 0 vm-only (vm 1803.7h old) | **0** | 5026 |

<details><summary>2026-11-03T12:59Z [ci] - not 2xx (14)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a54b8dce0e2fc95a-IAD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a54b8dd6d8464fca-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a54b8dc02f3cd65f-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kiad7000035-IAD`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `0` https://portwatch.imf.org/pages/chokepoint1  (10 markets, $960)  `-`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a54b8dc01a750891-IAD server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a54b8dc17d175836-IAD server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a54b8dcd8ea167e0-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a54b8e041f8e43cc-IAD server=cloudflare`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-03T12:59Z", "epoch": 1793710768, "resolving": 111, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://portwatch.imf.org/pages/chokepoint1", "https://secure.actblue.com/directory", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-04T13:15Z | ci | 125 | **111** | 14 | 0 | 0 both, 14 ci-only, 0 vm-only (vm 1828.0h old) | **0** | 5032 |

<details><summary>2026-11-04T13:15Z [ci] - not 2xx (14)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a553e3174856ad81-SJC server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a553e3270d607ac2-SJC server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a553e3075d04fbec-SJC server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-sjc1000097-SJC`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a553e3076a5efb34-SJC server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a553e3086bd37851-SJC server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a553e316cd403354-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a553e34299e85527-SJC server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-04T13:15Z", "epoch": 1793798139, "resolving": 111, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://secure.actblue.com/directory", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-05T13:29Z | ci | 125 | **110** | 15 | 0 | 0 both, 15 ci-only, 0 vm-only (vm 1852.2h old) | **0** | 5030 |

<details><summary>2026-11-05T13:29Z [ci] - not 2xx (15)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a55c33ca28cba1d0-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a55c33de4e0f9200-MSP server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a55c33b76dd2a1e9-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210153-DFW`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a55c33b76a2b1ccd-MSP server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a55c33b9ab3f5113-MSP server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a55c33c93aea072c-MSP server=cloudflare`
- `0` https://www.conmebol.com/sudamericana/  (2 markets, $0)  `-`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a55c3408ee94a22d-MSP server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-05T13:29Z", "epoch": 1793885345, "resolving": 110, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://secure.actblue.com/directory", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.conmebol.com/sudamericana/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-06T13:12Z | ci | 125 | **111** | 14 | 0 | 0 both, 14 ci-only, 0 vm-only (vm 1875.9h old) | **0** | 5032 |

<details><summary>2026-11-06T13:12Z [ci] - not 2xx (14)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a56459d81b935e58-SEA server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a56459f3cf505580-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a56459c73a3bb455-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300076-BFI`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://secure.actblue.com/directory  (6 markets, $2,644)  `retry-after=0`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a56459c73c961d77-SEA server=cloudflare`
- `403` https://defillama.com/stablecoins  (1 markets, $0)  `cf-ray=a56459c8bde5c4dd-SEA server=cloudflare`
- `403` https://kenpom.com/index.php  (43 markets, $0)  `cf-ray=a56459d77b73c96d-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5645a107bceec50-SEA server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-06T13:12Z", "epoch": 1793970777, "resolving": 111, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://defillama.com/stablecoins", "https://international.tse.jus.br/en", "https://kenpom.com/index.php", "https://lmarena.ai/leaderboard", "https://secure.actblue.com/directory", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-07T11:55Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 1898.6h old) | **0** | 5082 |

<details><summary>2026-11-07T11:55Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a56c251a7e9e3588-DFW server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a56c252f8c0e6786-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a56c250a8cb16b5f-DFW server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120034-DFW`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a56c250a89771647-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a56c25477d35ca89-DFW server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-07T11:55Z", "epoch": 1794052503, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-08T12:10Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 1922.9h old) | **0** | 5082 |

<details><summary>2026-11-08T12:10Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a57479790dcb9652-ORD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a57479858b59866c-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a574796b5be9b7cd-ORD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640072-CHI`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://www.senate.gov/legislative/TieVotes.htm  (9 markets, $1,195)  `server=AkamaiNetStorage`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a574796b4b087815-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5747994490c871c-ORD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-08T12:10Z", "epoch": 1794139845, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.senate.gov/legislative/TieVotes.htm", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-09T14:19Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 1949.0h old) | **0** | 5091 |

<details><summary>2026-11-09T14:19Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a57d72bf6f6635c8-LAX server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a57d72d51d2ca2e0-LAX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a57d72aaee88cb85-LAX server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bur-kbur8200106-BUR`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a57d72aadd9f52af-LAX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a57d72ed9e216049-LAX server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-09T14:19Z", "epoch": 1794233941, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-10T13:45Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 1972.5h old) | **0** | 5091 |

<details><summary>2026-11-10T13:45Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5857e875ef4a1ee-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5857e956ebb442f-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5857e76fb82ad12-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210120-DFW`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5857e770d8c78e1-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5857eb48c6e9b4f-MSP server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-10T13:45Z", "epoch": 1794318310, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-11T12:56Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 1995.7h old) | **0** | 5091 |

<details><summary>2026-11-11T12:56Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a58d74c33a0fa922-DFW server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a58d74d5292ff09e-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a58d74af79a510c5-DFW server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210149-DFW`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a58d74af8aacf2f0-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a58d74ef4a8ee7ff-DFW server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-11T12:56Z", "epoch": 1794401796, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-12T13:58Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2020.7h old) | **0** | 5091 |

<details><summary>2026-11-12T13:58Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5960cfeac557664-SEA server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5960d24bf0ee945-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5960cec5a50f30e-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300055-BFI`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5960cec5e8effeb-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5960d41e916cdf7-SEA server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-12T13:58Z", "epoch": 1794491918, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-13T13:25Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2044.1h old) | **0** | 5091 |

<details><summary>2026-11-13T13:25Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a59e19bb9c999007-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a59e19cfbe7a1413-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a59e19a939cf6a42-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640057-CHI`
- `403` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=AmazonS3`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a59e19a93d7a5113-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a59e19e93e079181-MSP server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-13T13:25Z", "epoch": 1794576324, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-14T12:29Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 2067.2h old) | **0** | 5069 |

<details><summary>2026-11-14T12:29Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5a605080ff9acc9-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5a6051358c2a1c7-MSP server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5a604f6afc74bce-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `503` https://www.eia.gov/petroleum/supply/weekly/  (22 markets, $23,012)  `server=Microsoft-IIS/10.0`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120058-DFW`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5a604f6a854ad24-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5a6052ffed7acdc-MSP server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-14T12:29Z", "epoch": 1794659362, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.eia.gov/petroleum/supply/weekly/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-15T12:57Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2091.7h old) | **0** | 5091 |

<details><summary>2026-11-15T12:57Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5ae6b641b6d2973-LAX server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5ae6b7a7a358f62-LAX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5ae6b5089035f80-LAX server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bur-kbur8200151-BUR`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5ae6b508ceb4896-LAX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5ae6b93fcdc5578-LAX server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-15T12:57Z", "epoch": 1794747440, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-16T13:58Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2116.7h old) | **0** | 5091 |

<details><summary>2026-11-16T13:58Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5b702bc2d88acdb-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5b702d0ec361137-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5b702a9f8aec75d-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120048-DFW`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5b702aa0b52acca-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5b702efcd8329c6-MSP server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-16T13:58Z", "epoch": 1794837528, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-17T14:52Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2141.6h old) | **0** | 5091 |

<details><summary>2026-11-17T14:52Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5bf8edc8e767af0-IAD server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5bf8eef7cb61671-EWR server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5bf8eb6fd1adda4-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-khef600084-IAD`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5bf8eb6fce305c3-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5bf8f16a86ce5b8-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-17T14:52Z", "epoch": 1794927154, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-18T14:31Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2165.2h old) | **0** | 5091 |

<details><summary>2026-11-18T14:31Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5c7ae1c0dc8ea36-IAD server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5c7ae27ae328009-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5c7ae072e292f1e-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-khef600078-IAD`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5c7ae072952bafc-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5c7ae3fce1ddda5-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-18T14:31Z", "epoch": 1795012319, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-19T14:40Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 2189.4h old) | **0** | 5086 |

<details><summary>2026-11-19T14:40Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5cff829abc7d90f-SEA server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5cff83eebf35fe0-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5cff815beb5ec7c-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `429` https://commission.europa.eu/index_en  (5 markets, $19,291)  `retry-after=0.000`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300102-BFI`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5cff815bb765719-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5cff85c7b426acc-SEA server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-19T14:40Z", "epoch": 1795099238, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://commission.europa.eu/index_en", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-20T14:20Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2213.0h old) | **0** | 5091 |

<details><summary>2026-11-20T14:20Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5d817d81e3c090a-LAX server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5d817fadbcd78d7-LAX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5d817c479adda59-LAX server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-hhr-khhr2060033-HHR`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5d817c478b097da-LAX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5d8181f49ad2f7a-LAX server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-20T14:20Z", "epoch": 1795184424, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-21T13:42Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2236.4h old) | **0** | 5091 |

<details><summary>2026-11-21T13:42Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5e01d5dbcd881a0-IAD server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5e01d6a0c2a172c-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5e01d4abcaa3958-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-khef600050-IAD`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5e01d4abc5d7d68-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5e01d7c8ee5411a-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-21T13:42Z", "epoch": 1795268533, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-22T13:35Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2260.3h old) | **0** | 5091 |

<details><summary>2026-11-22T13:35Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5e850fede8849a7-ORD server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5e85111aada843b-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5e850f17e3cc0f3-ORD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640044-CHI`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5e850f17d0637be-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5e851274f1ee852-ORD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-22T13:35Z", "epoch": 1795354533, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-23T16:27Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2287.2h old) | **0** | 5091 |

<details><summary>2026-11-23T16:27Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5f18a062acdf0b6-DFW server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5f18a1f8e12144c-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5f189f62d96d7d9-DFW server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210152-DFW`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5f189f618424656-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5f18a4408c8b264-DFW server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-23T16:27Z", "epoch": 1795451243, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-24T16:21Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2311.1h old) | **0** | 5091 |

<details><summary>2026-11-24T16:21Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a5f9be60da041adc-SJC server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a5f9be74f91fe57a-SJC server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a5f9be502edc1df7-SJC server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pao-kpao1770038-PAO`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a5f9be501a9ece5c-SJC server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a5f9be8d1fdcad81-SJC server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-24T16:21Z", "epoch": 1795537285, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-26T15:45Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2358.5h old) | **0** | 5091 |

<details><summary>2026-11-26T15:45Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a60a040fcbd506ac-SEA server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a60a0429ccd0c0d1-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a60a0400897fa341-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300099-BFI`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a60a04008ced2411-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a60a04482ae0752a-SEA server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-26T15:45Z", "epoch": 1795707901, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-27T15:33Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2382.3h old) | **0** | 5091 |

<details><summary>2026-11-27T15:33Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a612311dfb267e57-DFW server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a612312e0d77cc0d-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a612310c38278c79-DFW server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210097-DFW`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a612310c49841850-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a6123152ca56dd6b-DFW server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-27T15:33Z", "epoch": 1795793633, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-28T14:30Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2405.2h old) | **0** | 5091 |

<details><summary>2026-11-28T14:30Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a61a112888f6b268-IAD server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a61a1132fb355aec-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a61a11168ee5fc40-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kiad7000079-IAD`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a61a11168a75add9-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a61a115daf4e2539-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-28T14:30Z", "epoch": 1795876208, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-29T14:31Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2429.2h old) | **0** | 5091 |

<details><summary>2026-11-29T14:31Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6225146ecc9486e-DFW server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6225157bd538803-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6225136cf433b84-DFW server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdfw8210056-DFW`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6225136ddcb6b94-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a622516fc99cf0bc-DFW server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-29T14:31Z", "epoch": 1795962719, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-11-30T17:24Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2456.1h old) | **0** | 5091 |

<details><summary>2026-11-30T17:24Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a62b8b641bd3fb43-MSP server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a62b8b7178b14a77-STL server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a62b8b52cf23926b-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120099-DFW`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a62b8b52bad5ae26-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a62b8b868b0f5122-MSP server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-11-30T17:24Z", "epoch": 1796059472, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-12-02T00:18Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2487.0h old) | **0** | 5091 |

<details><summary>2026-12-02T00:18Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a63626a42d8f7e38-ORD server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a63626a8a90f118b-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6362698aa70c4bb-ORD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640059-CHI`
- `405` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `server=CloudFront`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a63626989b5213e7-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a63626b2bcf1a5d2-ORD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-02T00:18Z", "epoch": 1796170683, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-12-03T05:34Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 2516.3h old) | **0** | 5086 |

<details><summary>2026-12-03T05:34Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a64032e75dd05e46-SEA server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a64032f08e1348ee-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a64032db0ecd88f9-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `503` https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/global/time-series  (1 markets, $34,817)  `server=Apache`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `503` https://www.ncdc.noaa.gov/cag/global/time-series  (6 markets, $9,939)  `server=Apache`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300108-BFI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a64032dafe887484-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a64032fe8aba584e-SEA server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-03T05:34Z", "epoch": 1796276059, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.ncdc.noaa.gov/cag/global/time-series", "https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/global/time-series"]}
```
| 2026-12-04T06:19Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 2541.0h old) | **0** | 5093 |

<details><summary>2026-12-04T06:19Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a648b31f39af3127-DFW server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a648b3276a9018f0-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a648b311699c1d1e-DFW server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120135-DFW`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a648b3115ca6e9b9-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a648b3361b604c0d-DFW server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-04T06:19Z", "epoch": 1796365182, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-05T14:41Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 2573.4h old) | **0** | 5091 |

<details><summary>2026-12-05T14:41Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a653cf927c06b57f-PDX server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a653cfa2eb600ccf-PDX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a653cf882841dfd2-PDX server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `302` https://www.imf.org/external/np/fin/data/rms_rep.aspx  (1 markets, $13,629)  `-`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-kbfi7400032-BFI`
- `403` https://data.worldbank.org/indicator/SI.POV.GINI?locations=US  (1 markets, $6,208)  `cf-ray=a653cf897e6c302c-PDX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a653cf883e7820eb-PDX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a653cfb228d08864-PDX server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-05T14:41Z", "epoch": 1796481707, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://data.worldbank.org/indicator/SI.POV.GINI?locations=US", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.imf.org/external/np/fin/data/rms_rep.aspx", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-06T14:40Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2597.4h old) | **0** | 5090 |

<details><summary>2026-12-06T14:40Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a65c0bbf3e5a1d4c-IAD server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a65c0bc39f341f62-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a65c0baf0a7dc285-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200132-IAD`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a65c0baf091f8982-IAD server=cloudflare`
- `0` https://portwatch.imf.org/pages/6b1814d64903461b98144a6cc25eb79c  (3 markets, $0)  `-`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a65c0bcc7d302f89-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-06T14:40Z", "epoch": 1796568040, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://portwatch.imf.org/pages/6b1814d64903461b98144a6cc25eb79c", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-07T17:30Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 2624.2h old) | **0** | 5093 |

<details><summary>2026-12-07T17:30Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a66541faabaeca27-DFW server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a66542064eab4f40-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a66541ef79e3c39a-DFW server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120076-DFW`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a66541ef6b284605-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a6654216586c2d47-DFW server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-07T17:30Z", "epoch": 1796664636, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-08T17:09Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 2647.9h old) | **0** | 5086 |

<details><summary>2026-12-08T17:09Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a66d5f7dbdb43ab8-DFW server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a66d5f893cca5aba-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a66d5f6ecdbb488b-DFW server=cloudflare`
- `0` https://www.nber.org/research/business-cycle-dating/business-cycle-dating-committee-announcements  (6 markets, $179,247)  `-`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120141-DFW`
- `0` https://data.worldbank.org/indicator/SI.POV.GINI?locations=US  (1 markets, $6,208)  `-`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a66d5f6ecb9058c5-DFW server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a66d5f96ac6f592e-DFW server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-08T17:09Z", "epoch": 1796749746, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://data.worldbank.org/indicator/SI.POV.GINI?locations=US", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.nber.org/research/business-cycle-dating/business-cycle-dating-committee-announcements"]}
```
| 2026-12-09T19:24Z | ci | 125 | **114** | 11 | 0 | 0 both, 11 ci-only, 0 vm-only (vm 2674.1h old) | **0** | 5086 |

<details><summary>2026-12-09T19:24Z [ci] - not 2xx (11)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a676638faffa9bf9-PDX server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a676639c0ed1cb5f-PDX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a67663830fba0024-PDX server=cloudflare`
- `0` https://www.nber.org/research/business-cycle-dating/business-cycle-dating-committee-announcements  (6 markets, $179,247)  `-`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-kbfi7400115-BFI`
- `403` https://data.worldbank.org/indicator/SI.POV.GINI?locations=US  (1 markets, $6,208)  `cf-ray=a67663842ebeef73-PDX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a67663830ec0c153-PDX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a67663afef98583c-PDX server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-09T19:24Z", "epoch": 1796844286, "resolving": 114, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://data.worldbank.org/indicator/SI.POV.GINI?locations=US", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.nber.org/research/business-cycle-dating/business-cycle-dating-committee-announcements"]}
```
| 2026-12-10T21:19Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2700.0h old) | **0** | 5083 |

<details><summary>2026-12-10T21:19Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a67f48f27df369e8-SEA server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a67f48fc4ae41f64-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a67f48e5ed757e58-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300037-BFI`
- `0` https://portwatch.imf.org/pages/chokepoint1  (10 markets, $960)  `-`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a67f48e5cafa277d-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a67f49095b5eba2a-SEA server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-10T21:19Z", "epoch": 1796937549, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://portwatch.imf.org/pages/chokepoint1", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-11T22:22Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2725.1h old) | **0** | 5087 |

<details><summary>2026-12-11T22:22Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a687e2a4facb5122-MSP server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a687e2b12f418596-MSP server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a687e299be228605-MSP server=cloudflare`
- `0` https://www.nber.org/research/business-cycle-dating/business-cycle-dating-committee-announcements  (6 markets, $179,247)  `-`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640038-CHI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a687e299b9c5a22d-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a687e2bd8ff0a1be-MSP server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-11T22:22Z", "epoch": 1797027747, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.nber.org/research/business-cycle-dating/business-cycle-dating-committee-announcements"]}
```
| 2026-12-12T21:00Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 2747.7h old) | **0** | 5093 |

<details><summary>2026-12-12T21:00Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a68fa8d4bfb81116-ORD server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a68fa8db3bd7c176-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a68fa8ca199f113f-ORD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640020-CHI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a68fa8ca18699946-ORD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a68fa8e97b9014ce-ORD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-12T21:00Z", "epoch": 1797109247, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-13T20:19Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2771.0h old) | **0** | 5092 |

<details><summary>2026-12-13T20:19Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a697a912f8b078b1-IAD server=cloudflare`
- `403` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a697a9188e299b36-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a697a90b1f621039-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200123-IAD`
- `403` https://data.worldbank.org/indicator/SI.POV.GINI?locations=US  (1 markets, $6,208)  `cf-ray=a697a90bba30489c-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a697a90b1beb8275-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a697a9203d08dbb8-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-13T20:19Z", "epoch": 1797193155, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://data.worldbank.org/indicator/SI.POV.GINI?locations=US", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-14T23:20Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 2798.1h old) | **0** | 5093 |

<details><summary>2026-12-14T23:20Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6a0f0d91853926b-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6a0f0e08c5b9bd0-MSP server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6a0f0cdcd12a600-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640052-CHI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6a0f0cdcd31a600-MSP server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a6a0f0edbdaca22b-MSP server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-14T23:20Z", "epoch": 1797290457, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-16T01:30Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 2824.2h old) | **0** | 5093 |

<details><summary>2026-12-16T01:30Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6a9ecad9d784513-ATL server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6a9ecb5c8814f2c-ATL server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6a9eca40f1b12cf-ATL server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pdk-kpdk2140042-PDK`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6a9eca40dcf4202-ATL server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a6a9ecbf4ea08cd2-ATL server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-16T01:30Z", "epoch": 1797384655, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-16T16:18Z | ci | 125 | **115** | 10 | 0 | 0 both, 10 ci-only, 0 vm-only (vm 2839.0h old) | **0** | 5092 |

<details><summary>2026-12-16T16:18Z [ci] - not 2xx (10)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6af002facedf08e-DFW server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6af00390ec7925c-DFW server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6af0021ca968179-DFW server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-dfw-kdal2120129-DFW`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6af0021c88e6bd8-DFW server=cloudflare`
- `0` https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?n=PET&s=WCSSTUS1&f=W  (1 markets, $0)  `-`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a6af004adb811444-DFW server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-16T16:18Z", "epoch": 1797437901, "resolving": 115, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?n=PET&s=WCSSTUS1&f=W", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-17T11:54Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 2858.6h old) | **0** | 5093 |

<details><summary>2026-12-17T11:54Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6b5bb2edef60d62-SEA server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6b5bb398d34a2ed-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6b5bb215d8e753c-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300052-BFI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6b5bb215a9a2304-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a6b5bb49ee135a4c-SEA server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-17T11:54Z", "epoch": 1797508459, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-18T11:36Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 2882.3h old) | **0** | 5093 |

<details><summary>2026-12-18T11:36Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6bdddf36e3f3146-SEA server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6bdddfecd64c4cf-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6bddde92eab5907-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300077-BFI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6bddde919d7b455-SEA server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a6bdde0ddeb068f2-SEA server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-18T11:36Z", "epoch": 1797593770, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-19T10:59Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 2905.7h old) | **0** | 5093 |

<details><summary>2026-12-19T10:59Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6c5e50ccb71e5b6-IAD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6c5e511cd2b7bb6-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6c5e5048972c991-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-khef600049-IAD`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6c5e5048e506d0d-IAD server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a6c5e518cd490dd9-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-19T10:59Z", "epoch": 1797677944, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-20T11:07Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 2929.8h old) | **0** | 5093 |

<details><summary>2026-12-20T11:07Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6ce2e53ef77f7d6-LAX server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6ce2e605f5c7407-LAX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6ce2e48c959c3a8-LAX server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-phx1710097-PHX`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6ce2e48c81e4965-LAX server=cloudflare`
- `403` https://www.gov.il/en/departments/central-elections-committee/govil-landing-page  (1 markets, $0)  `cf-ray=a6ce2e6ead119a68-LAX server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-20T11:07Z", "epoch": 1797764835, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.gov.il/en/departments/central-elections-committee/govil-landing-page", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-21T13:30Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 2956.2h old) | **0** | 5086 |

<details><summary>2026-12-21T13:30Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6d73d0d8cbdd6d3-IAD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6d73d1419560737-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6d73d04b93ab7d4-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-khef600089-IAD`
- `0` https://www.usbr.gov/lc/region/g4000/hourly/mead-elv.html  (8 markets, $6,419)  `-`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6d73d04ce838017-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-21T13:30Z", "epoch": 1797859826, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.usbr.gov/lc/region/g4000/hourly/mead-elv.html"]}
```
| 2026-12-22T12:57Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 2979.7h old) | **0** | 5094 |

<details><summary>2026-12-22T12:57Z [ci] - not 2xx (8)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6df4ac1fdeec4bb-ORD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6df4ac79f09aefd-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6df4ab9de28e100-ORD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640024-CHI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6df4ab9cbd51173-ORD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-22T12:57Z", "epoch": 1797944256, "resolving": 117, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-23T12:40Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 3003.4h old) | **0** | 5094 |

<details><summary>2026-12-23T12:40Z [ci] - not 2xx (8)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6e76e625c1b319e-IAD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6e76e65ee873ff8-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6e76e58adfa411a-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-khef600032-IAD`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6e76e589bc124ca-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-23T12:40Z", "epoch": 1798029601, "resolving": 117, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-24T12:46Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 3027.5h old) | **0** | 5086 |

<details><summary>2026-12-24T12:46Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6efb560bcad3b62-ORD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6efb567f8e87e38-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6efb557ae433d0a-ORD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640052-CHI`
- `0` https://www.usbr.gov/lc/region/g4000/hourly/mead-elv.html  (8 markets, $6,419)  `-`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6efb55798dfeb08-ORD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-24T12:46Z", "epoch": 1798116417, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.usbr.gov/lc/region/g4000/hourly/mead-elv.html"]}
```
| 2026-12-25T12:35Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 3051.3h old) | **0** | 5094 |

<details><summary>2026-12-25T12:35Z [ci] - not 2xx (8)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6f7e240fcfb1e08-LAX server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6f7e24a3fcfff84-LAX server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6f7e236e8a716df-LAX server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bur-kbur8200156-BUR`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6f7e236fb4a8773-LAX server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-25T12:35Z", "epoch": 1798202119, "resolving": 117, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-26T11:55Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 3074.6h old) | **0** | 5086 |

<details><summary>2026-12-26T11:55Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a6ffe4df2b0b8a2d-IAD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a6ffe4e50b526e5f-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a6ffe4d60b34192e-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200092-IAD`
- `0` https://www.usbr.gov/lc/region/g4000/hourly/mead-elv.html  (8 markets, $6,419)  `-`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a6ffe4d60ddec651-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-26T11:55Z", "epoch": 1798286131, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.usbr.gov/lc/region/g4000/hourly/mead-elv.html"]}
```
| 2026-12-27T12:03Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 3098.8h old) | **0** | 5094 |

<details><summary>2026-12-27T12:03Z [ci] - not 2xx (8)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a7082e6e8a3dacdf-SEA server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a7082e7aca46e681-SEA server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a7082e65ba480d0f-SEA server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-bfi-krnt7300025-BFI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a7082e65bb3ac723-SEA server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-27T12:03Z", "epoch": 1798373014, "resolving": 117, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-28T14:49Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 3125.5h old) | **0** | 5091 |

<details><summary>2026-12-28T14:49Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a7115e0a2a5c9007-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a7115e0fdf758312-MSP server=cloudflare`
- `0` https://www.who.int/emergencies/situations  (3 markets, $758,217)  `-`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a7115dfdab52a201-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640095-CHI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a7115dfdae1a9200-MSP server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-28T14:49Z", "epoch": 1798469351, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.who.int/emergencies/situations"]}
```
| 2026-12-29T13:56Z | ci | 125 | **116** | 9 | 0 | 0 both, 9 ci-only, 0 vm-only (vm 3148.7h old) | **0** | 5092 |

<details><summary>2026-12-29T13:56Z [ci] - not 2xx (9)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a7194ec999c0b16e-ORD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a7194ecf5c108243-ORD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a7194ec0dd7735af-ORD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640092-CHI`
- `0` https://www.sos.state.tx.us/elections/historical/index.shtml  (2 markets, $6,254)  `-`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a7194ec0c93272e5-ORD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-29T13:56Z", "epoch": 1798552612, "resolving": 116, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/", "https://www.sos.state.tx.us/elections/historical/index.shtml"]}
```
| 2026-12-30T13:07Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 3171.8h old) | **0** | 5094 |

<details><summary>2026-12-30T13:07Z [ci] - not 2xx (8)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a72144fef9aed62d-IAD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a72145043833a16b-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a72144f8d81e4709-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200090-IAD`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a72144f8d8c3faf2-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-30T13:07Z", "epoch": 1798636078, "resolving": 117, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2026-12-31T13:27Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 3196.2h old) | **0** | 5094 |

<details><summary>2026-12-31T13:27Z [ci] - not 2xx (8)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a7299fab1a67f012-IAD server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a7299fb02b62f749-IAD server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a7299fa4ceebf697-IAD server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-iad-kcgs7200103-IAD`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a7299fa4cda0c97d-IAD server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2026-12-31T13:27Z", "epoch": 1798723677, "resolving": 117, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2027-01-01T13:56Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 3220.6h old) | **0** | 5094 |

<details><summary>2027-01-01T13:56Z [ci] - not 2xx (8)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a73206a0dfda510a-MSP server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a73206a9d8195108-MSP server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a7320696185b9200-MSP server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-chi-kmdw8640055-CHI`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a73206961948510e-MSP server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2027-01-01T13:56Z", "epoch": 1798811784, "resolving": 117, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
| 2027-01-02T12:37Z | ci | 125 | **117** | 8 | 0 | 0 both, 8 ci-only, 0 vm-only (vm 3243.3h old) | **0** | 5094 |

<details><summary>2027-01-02T12:37Z [ci] - not 2xx (8)</summary>

- `403` https://lmarena.ai/leaderboard  (8 markets, $5,536,045)  `cf-ray=a739d069981ef4ce-ATL server=cloudflare`
- `404` https://thegameawards.com/nominees/game-of-the-year  (18 markets, $1,013,211)  `cf-ray=a739d070a8f6bfb3-ATL server=cloudflare`
- `403` https://arena.ai/leaderboard/text/overall-no-style-control  (78 markets, $292,361)  `cf-ray=a739d0612981bf66-ATL server=cloudflare`
- `403` https://www.maine.gov/sos  (3 markets, $34,894)  `server=CloudFront`
- `403` https://international.tse.jus.br/en  (16 markets, $26,156)  `server=AkamaiGHost`
- `403` https://www.bloomberg.com/billionaires/  (52 markets, $8,090)  `retry-after=0 server=Varnish x-served-by=cache-pdk-kpdk2140020-PDK`
- `403` https://arena.ai/leaderboard/text/coding-no-style-control  (1 markets, $0)  `cf-ray=a739d0612a0d0a45-ATL server=cloudflare`
- `404` https://www.nass.usda.gov/Publications/Reports_By_Title/  (4 markets, $0)  `-`

</details>

```b4state
{"vantage": "ci", "stamp": "2027-01-02T12:37Z", "epoch": 1798893448, "resolving": 117, "failed": ["https://arena.ai/leaderboard/text/coding-no-style-control", "https://arena.ai/leaderboard/text/overall-no-style-control", "https://international.tse.jus.br/en", "https://lmarena.ai/leaderboard", "https://thegameawards.com/nominees/game-of-the-year", "https://www.bloomberg.com/billionaires/", "https://www.maine.gov/sos", "https://www.nass.usda.gov/Publications/Reports_By_Title/"]}
```
