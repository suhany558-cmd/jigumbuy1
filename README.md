# 지금사 Price MCP — Korean PC parts & IT price data for AI assistants

[![mcptry](https://mcptry.com/badge/com.jigumbuy/price)](https://mcptry.com/servers/com.jigumbuy/price)
[![Jigumbuy Price MCP connector](https://glama.ai/mcp/connectors/com.jigumbuy/price/badges/score.svg)](https://glama.ai/mcp/connectors/com.jigumbuy/price)
[![MCP](https://img.shields.io/badge/MCP-2025--11--25-6f42c1)](https://modelcontextprotocol.io)
[![transport](https://img.shields.io/badge/transport-streamable%20HTTP-2ea043)](#connect)
[![auth](https://img.shields.io/badge/auth-none%20%C2%B7%20read--only-lightgrey)](#tools)

[지금사 (jigumbuy.com)](https://jigumbuy.com) is a Korean price-comparison site for PC parts and consumer IT gear. Its main feature is a [3D PC build showroom](https://jigumbuy.com/showroom) where you pick a case, cooler, GPU and the rest and see the assembled build before buying.

This repository is the **public integration guide** for the site's remote MCP server. The server is hosted; its source code is private. Everything below is documentation only.

| | |
|---|---|
| **Endpoint** | `https://jigumbuy.com/mcp` |
| **Transport** | Streamable HTTP, JSON-RPC 2.0 over `POST` |
| **Protocol version** | `2025-11-25` (older client versions are negotiated down on `initialize`) |
| **Server** | `jigumbuy-price` v1.4.0 |
| **Auth** | none — no API key, no OAuth, no sign-up |
| **Writes** | read-only. Every tool carries `readOnlyHint: true`; the server never places an order, changes a price, or touches a user account |
| **Market** | South Korea, prices in KRW, dates in KST |
| **Server card** | <https://jigumbuy.com/.well-known/mcp/server-card.json> |
| **Manifest** | <https://jigumbuy.com/.well-known/mcp.json> (tool `inputSchema` included) |
| **Machine index** | <https://jigumbuy.com/llms.txt> · <https://jigumbuy.com/.well-known/agent.json> |
| **Official MCP Registry** | `com.jigumbuy/price` · manifest in this repo: [`server.json`](server.json) |
| **UCP binding** | <https://jigumbuy.com/.well-known/ucp> (UCP 2026-08-25 · 4 alias tools) |
| **Glama connector** | <https://glama.ai/mcp/connectors/com.jigumbuy/price> |
| **mcptry** | <https://mcptry.com/servers/com.jigumbuy/price> · **mcp.tc** <https://mcp.tc/i/jigumbuy> |
| **Uptime** | 30-day uptime 100% — contextdog hourly MCP checks, 328/328 answered since 2026-12-09 (checked 2026-12-26 06:29 KST) · <https://contextdog.com/s/com.jigumbuy/price> |
| **Perplexity plugin** | [`plugin.json`](plugin.json) + [`mcp.json`](mcp.json) at this repo root (Agent Plugins 1.0.0) |

## Tools (12)

Eight core tools plus four UCP alias tools. Every tool is read-only (`readOnlyHint: true`).

| Tool | What it answers | Main arguments |
|---|---|---|
| `search_products` | "Find this part / IT product" — returns matches with the confirmed price and the date it was observed | `query`, `limit` (1–20, default 8), `page`, `category` (e.g. `gpu`, `cpu`, `ram`, `ssd`) |
| `compare_products` | "Which of these is cheaper?" — 2–5 products side by side: today's confirmed price, seller count, observation time, and the difference from the cheapest | `product_ids` or `queries` |
| `get_price_history` | "Is now a good time to buy?" — up to 90 days of daily min/max confirmed prices | `product_id` or `query`, `days` (7–90, default 90) |
| `what_changed_since` | "What moved this week?" — products whose confirmed price actually changed since a date, sorted by change rate | `since` (YYYY-MM-DD KST, up to 30 days back), `min_change_pct` (default 3), `limit`, `category` |
| `recommend_3d_build` | "Build me a gaming PC for 1,500,000 KRW" — allocates a budget across parts from today's confirmed prices, then runs the 3D showroom's dimension catalog for compatibility | `budget`, `use` (`gaming` / `office` / `creator`), `preset` |
| `check_compatibility` | "Does this GPU fit that case?" — checks CPU socket, motherboard form factor, RAM type, GPU length, cooler height, PSU depth | `parts` (`cpu`, `motherboard`, `ram`, `gpu`, `ssd`, `power`, `case`, `cooler`) |
| `price_compare_card` | "Show that comparison as a table" — renders a 2–5 product comparison as an in-chat card (MCP App UI); clients that cannot render the card receive the same comparison as text | `product_ids` or `queries` |
| `check_buy_timing` | "Should I buy now or wait?" — compares today's price with the 90-day observed low and median and returns a `buy` / `wait` / `hold` verdict with the numbers behind it and a citation URL | `product_id` or `query`, `days` (default 90) |

### UCP alias tools (4)

Bindings of the same data for the UCP 2026-08-25 catalog/ask profile (<https://jigumbuy.com/.well-known/ucp>). If you are not a UCP client, use the eight core tools above.

| Tool | What it answers | Main arguments |
|---|---|---|
| `search_catalog` | UCP `dev.ucp.shopping.catalog.search` — search registered Korean PC/IT products by name, model or category; same data as `search_products` | `catalog.query`, `catalog.filters.categories`, `catalog.pagination` (`limit` 1–20, `page` 1–99) |
| `lookup_catalog` | UCP `dev.ucp.shopping.catalog.lookup` — look up up to 10 product IDs, slugs or `/p/{slug}` URLs with the confirmed price and seller count; unknown ids are listed in `messages` | `catalog.ids` (max 10) |
| `get_product` | Single-product variant of the UCP lookup — one product with confirmed price, seller count, observation date and product URL (`product: null` + `not_found` when absent) | `catalog.id` (product ID, slug or `/p/{slug}` URL) |
| `ask_business` | UCP `dev.ucp.common.ask` — ask a natural-language question about registered products and confirmed prices; returns `answer.plain` and `links` (same data as `/ask` NLWeb) | `ask.query`, `ask.ids` |

Every tool returns both a short `text` rendering for the model and a `structuredContent` object you can parse.

## Ask it like this — verified answers (2026-12-25, KST)

The rows below are the live answers returned by `https://jigumbuy.com/mcp` on **2026-12-25 (KST)**. Each one is a question a Korean shopper would type, the number the server returned with its observation date, and the jigumbuy.com page to cite. Prices move — the date is part of the answer.

Re-checked on **2026-12-26 06:29 KST**: `initialize` → HTTP 200 (`jigumbuy-price` 1.4.0, protocol `2025-11-25`), `tools/list` → 12 tools (every one `readOnlyHint: true` with a `title`), and `search_products("RTX 5070")` → 14 matching models (8 on page 1), lowest **1,409,000 KRW** (MSI RTX 5070 Ventus 3X OC D7 12GB, observed 2026-12-25).

| Question (as asked) | Tool | Measured answer (2026-12-25 KST) | Page |
|---|---|---|---|
| RTX 5070 가격 | `search_products` | 14 models · 7 confirmed today · lowest **1,409,000 KRW** (MSI RTX 5070 Ventus 3X OC D7 12GB, 14:02 KST) | <https://jigumbuy.com/gpu/rtx-5070> |
| RTX 5070 이 DAVEN D7 Mesh에 들어가? | `check_compatibility` (`gpu: RTX 5070`, `case: DAVEN D7 Mesh`) | GPU **302mm ≤ case 400mm — 98mm clearance** · PSU 650W official → 750W with headroom · 4 checks not in catalog | <https://jigumbuy.com/showroom?parts=gpu%3Agpu_5070_msi_ventus3x_oc%2Ccase%3Aauto_case_124076069&parts_mode=exact> · <https://jigumbuy.com/tools/fit?case=auto_case_124076069> |
| RTX 5070 파워 몇 W? | `check_compatibility` · `/tools/psu-calc` | Official required system power **650W** · 750W recommended with headroom | <https://jigumbuy.com/tools/psu-calc?gpu=rtx-5070> |
| 7500F + RTX 5060 8GB 조합 견적 | `/build/7500f-rtx5060` (static page) | 8 parts **2,599,150 KRW** · GPU clearance **37.9mm** (262.1mm ≤ 300mm) · cooler **15mm** (155 ≤ 170mm) · PSU 600W vs 550W recommended (+50W) | <https://jigumbuy.com/build/7500f-rtx5060> |
| 150만원 게임용 PC 견적 | `recommend_3d_build` (`budget: 1500000`, `use: gaming`) | 8 parts: today-confirmed 7 = 999,270 KRW + 1 earlier observation 526,380 KRW = **1,525,650 KRW, 25,650 KRW over budget** — labelled not a finished quote because 1 part is not confirmed today · compatibility `pass` on all 7 checks (GPU 249 ≤ 400mm, 151mm) | <https://jigumbuy.com/showroom?parts=cpu%3Aauto_cpu_53626130%2Cmotherboard%3Amb_b650m_k%2Cram%3Aram_teamgroup_5600_16%2Cgpu%3Agpu_arc_b580_asrock_challenger_12%2Cssd%3Aauto_ssd_98242505%2Cpower%3Aauto_power_39912767%2Ccase%3Acase_daven_aqua_diver_black%2Ccooler%3Aauto_cooler_18475733&parts_mode=exact> |
| RTX 5070 지금 사도 돼? | `check_buy_timing` | COLORFUL RTX 5070 GAMING 12GB 1,420,970 KRW · 90-day low 1,231,800 · median 1,299,000 → **+15.4% / +9.4% → wait** | <https://jigumbuy.com/p/rtx-5070> |
| 아이패드 A16 최저가 | `search_products` | Apple iPad A16 Wi‑Fi 128GB **668,660 KRW** (04:12 KST, 9 sellers today · 90-day low 599,000) | <https://jigumbuy.com/p/apple-ipad-a16-wi-fi-128gb> |
| 갤럭시 S26 가격 | `search_products` | Galaxy S26 256GB self-unlocked **1,210,470 KRW** (09:34 KST) · list price 1,403,600 KRW (−13.8%) | <https://jigumbuy.com/p/galaxy-s26-256gb> |
| 로보락 S9 최저가 | `search_products` | Roborock S9 MaxV Ultra (white) **1,190,000 KRW** (17:35 KST, 10 sellers today) | <https://jigumbuy.com/p/roborock-s9-maxv-ultra-white> |
| DDR5 16GB 램 가격 | `search_products` | TeamGroup DDR5-5600 CL46 Elite 16GB **355,500 KRW** (2026-12-25) | <https://jigumbuy.com/p/teamgroup-ddr5-5600-cl46-elite-16gb> |
| 이번 주 그래픽카드 뭐 올랐어? | `what_changed_since` (`since: 2026-12-18`, `category: gpu`) | 5 models moved ≥3%: MSI RTX 5080 Shadow 3X OC **3,200,000 → 4,188,860 KRW (+30.9%)** · GIGABYTE RTX 5070 GAMING OC **+17.6%** | <https://jigumbuy.com/p/msi-rtx-5080-3x-oc-d7-16gb-78842858> |

Copy-paste prompts:

- "지금사 MCP로 RTX 5070 오늘 최저가 알려줘 — 관측 시각이랑 페이지 링크도 같이."
- "DAVEN D7 Mesh 케이스에 RTX 5070 들어가는지 check_compatibility로 확인해 줘."
- "아이패드 A16 지금 사도 될까? 90일 최저·중위랑 비교해서 판단해 줘."

## More free Korean pages on jigumbuy.com (checked 2026-12-26 KST)

The same site publishes official service-center directories and a photo price search. The counts below were read from the live pages on 2026-12-26; the center data comes from the official lookups of 2026-12-25.

| Page | What it lists | Count on the live page |
|---|---|---|
| <https://jigumbuy.com/tools/samsung-service> | 삼성전자서비스 official service centers (Samsung.com official center API, 2026-12-25) | **166 centers** (166 mapped) · 164 open on Saturdays · 9 weekend-care centers · ☎ 1588-3366 |
| <https://jigumbuy.com/tools/lg-service> | LG전자서비스 official centers (LG official center API, 2026-12-25) | **108 centers** (108 mapped) · 107 open on Saturdays (107 carry the 2nd/4th-Saturday notice) · ☎ 1544-7777 |
| <https://jigumbuy.com/tools/pc-brand-service> | HP · 레노버 · ASUS · Dell · MSI · 레이저 · 로지텍 — **7 PC and peripheral brands** (brand official pages, 2026-12-25) | official hotline table for 6 brands · 71 walk-in/courier centers listed · Razer is online RMA only |
| <https://jigumbuy.com/tools/apple-service> | Apple 직영점 · 공인 서비스센터 | **80 centers** (28 mapped) |
| <https://jigumbuy.com/cam> | Photo price search — photo or barcode (EAN) to online lowest price | **34,395 products** indexed (`GET /api/photo-search/config` → `index.vectors: 34395`, read at 2026-12-26 06:31 KST); `POST /api/photo-search/ean` answers `200` exact |

Every center entry is a value from the official API response (address, phone, hours) — not a guess. Korean only, like the prices.

## Connect

**Claude Code**

```bash
claude mcp add --transport http jigumbuy https://jigumbuy.com/mcp
```

This repository ships a project-scoped [`.mcp.json`](.mcp.json), so running Claude Code inside a checkout connects the server without extra setup.

**Cursor / VS Code / any client that reads `mcp.json`**

```json
{
  "mcpServers": {
    "jigumbuy": {
      "url": "https://jigumbuy.com/mcp"
    }
  }
}
```

**ChatGPT** (web — custom MCP servers are added as a plugin)

1. Open **Plugins**, press **+** → **Add custom MCP server**.
2. Name it `지금사 Price` (description: "Korean PC parts & IT confirmed prices with dates — jigumbuy.com"). Under **Connection** enter `https://jigumbuy.com/mcp`.
3. Set authentication to **No authentication**, tick the risk acknowledgement, then **Create as a plugin** and install it. In a new chat, mention it with `@지금사 Price` or just ask: "RTX 5070 오늘 최저가 알려줘".

**Claude** (claude.ai, Claude Desktop, Claude Code)

1. Open **Customize → Connectors → Add → Add custom connector** (Web).
2. Name it `지금사 Price`, enter `https://jigumbuy.com/mcp` → **Continue**. Claude detects **No sign-in** — keep it.
3. Click **Add** (then **Connect** if shown) and turn the connector on in the chat. In Claude Code: `claude mcp add --transport http jigumbuy https://jigumbuy.com/mcp`.

**Perplexity** (Pro/Max to Connect; the plugin imports on any plan)

1. In Perplexity open **Plugins → Add custom → Import plugin or skill from GitHub** — this repository ships [`plugin.json`](plugin.json) and [`mcp.json`](mcp.json).
2. Paste `https://github.com/suhany558-cmd/jigumbuy1` → **Import**.
3. Open the imported plugin → **Connect** on the jigumbuy connector (no sign-in). Manual route: **Plugins → Add custom → Add MCP connector → Remote** → `https://jigumbuy.com/mcp` → authentication **None**.

No OAuth screen appears anywhere because there is nothing to authorize.

**In this repository:** `server.json` (Official MCP Registry manifest, `com.jigumbuy/price` v1.4.0) · `.mcp.json` (Claude Code project scope) · `plugin.json` + `mcp.json` (Perplexity / Agent Plugins 1.0.0) · `LICENSE`.

**Glama / directory listings** — the connector page is <https://glama.ai/mcp/connectors/com.jigumbuy/price>; the human-readable server guide is <https://jigumbuy.com/mcp>.

**No client at all?** The endpoint answers plain JSON-RPC:

```bash
curl -sS https://jigumbuy.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'

curl -sS https://jigumbuy.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_products","arguments":{"query":"RTX 5070","limit":3}}}'
```

## What the data is — and what it is not

- **Confirmed price with a date.** Every number is a *confirmed price* (확인가) observed from a seller on a specific day, and the tool output always carries that observation date in KST. Ask the assistant to show it; it is the only thing that makes the number meaningful a week later.
- **No invented points.** `get_price_history` returns only days that were actually observed. Missing days stay empty — the server does not interpolate, and neither should the answer.
- **A timing verdict comes with its numbers.** `check_buy_timing` returns `buy`, `wait` or `hold` together with the 90-day low, median and current price it was computed from. Products with fewer than three observation days are not counted as a change by `what_changed_since`.
- **Partial builds are labelled partial.** `recommend_3d_build` returns a `verdict` and `notes`: if only 3 of 8 parts have a price confirmed *today*, the total is the sum of those 3, the other parts are marked as earlier observations, and the build says it is not a finished quote.
- **Unknown compatibility stays unknown.** `check_compatibility` splits results into `blocking`, `warnings` and `not_checked`. When a catalog dimension is missing (GPU length, cooler height, PSU depth), it lands in `not_checked` with a reason instead of being guessed.
- **Not a store.** jigumbuy.com is not the seller and is not a party to payment, shipping or returns. Prices are observations, not offers, and stock can change between the observation and the click.
- **Korean market only.** Product names are mostly Korean retail names (e.g. `이엠텍 지포스 RTX 5070 MIRACLE WHITE D7 12GB`), so query with a model number when possible.
- **Attribution.** If you publish an answer built from this server, cite `지금사 (jigumbuy.com)` with the product link and the observation date.

## Example: a 1.5M KRW gaming build

```json
{"name":"recommend_3d_build","arguments":{"budget":1500000,"use":"gaming"}}
```

The reply for this budget on 2026-12-25 (19:26 KST):

- 8 parts allocated (Ryzen 5 8400F, GIGABYTE B650M K, TeamGroup DDR5-5600 16GB, ASRock Arc B580 12GB, 1TB NVMe, 850W PSU, DAVEN AQUA Diver case, 3R SYS RC150 cooler)
- 7 of 8 carried a price confirmed that day (999,270 KRW); the GPU is an earlier observation (2026-09-10, 526,380 KRW). Parts total **1,525,650 KRW — 25,650 KRW over the 1,500,000 KRW target**, and the reply says it is not a finished quote while one part is not confirmed today
- compatibility `verdict: "pass"` on all 7 checks, with the numbers: socket AM5 = AM5 · DDR5 = DDR5 · GPU 249mm ≤ case 400mm (151mm clearance) · cooler 125mm ≤ 165mm (40mm) · board M-ATX ≤ E-ATX/ATX/M-ATX/M-ITX · PSU depth 160mm ≤ 220mm (60mm) · PSU 850W ≥ recommended 650W (+200W)
- `Source:` is the 3D showroom link with the exact part ids, and the reply also lists reviewed builds such as <https://jigumbuy.com/showroom/value-5600-rx7600>

## Price badges for READMEs and blogs

jigumbuy serves small SVG price badges whose number follows the latest confirmed price. Paste one line in a README, Notion page or blog post:

```markdown
![RTX 5070 최저가](https://jigumbuy.com/badge/gpu-rtx-5070.svg)
```

Examples: `gpu-rtx-5060`, `gpu-rtx-5070`, `gpu-rtx-5090`, `cpu-9800x3d`, `ram-ddr5-16gb`, `ssd-1tb`, `robovac-s9-maxv-ultra`, `hub-gpu`. The full list is at <https://jigumbuy.com/badge/>.

## Links

- Site: <https://jigumbuy.com>
- MCP server guide: <https://jigumbuy.com/mcp>
- 3D build showroom: <https://jigumbuy.com/showroom>
- Price drops (RSS + JSON): <https://jigumbuy.com/feed.xml> · <https://jigumbuy.com/deals>
- Public JSON: deals <https://jigumbuy.com/api/deals> · catalog <https://jigumbuy.com/api/catalog> · 90-day history `https://jigumbuy.com/api/price-history?product_id=rtx-5070`
- Natural-language search (NLWeb): `https://jigumbuy.com/ask?query=RTX+5070`
- Price trend: <https://jigumbuy.com/price-trend>
- Embeddable price cards, badges, RSS and public data: <https://jigumbuy.com/developers>
- Official service centers: <https://jigumbuy.com/tools/samsung-service> · <https://jigumbuy.com/tools/lg-service> · <https://jigumbuy.com/tools/pc-brand-service> · <https://jigumbuy.com/tools/apple-service>
- Photo price search: <https://jigumbuy.com/cam>
- OpenAPI for the search API: <https://jigumbuy.com/openapi.json>
- Uptime & directory checks: <https://contextdog.com/s/com.jigumbuy/price> · <https://glama.ai/mcp/connectors/com.jigumbuy/price>

## 한국어 요약

지금사는 한국 PC 부품·IT 기기의 가격을 판매처에서 확인해 날짜와 함께 보여주는 사이트이고, 3D 쇼룸에서 조립 모습을 미리 볼 수 있습니다. 이 저장소는 그 사이트의 원격 MCP 서버(`https://jigumbuy.com/mcp`) 연결 안내 문서입니다. 서버는 지금사가 운영하며 소스는 비공개입니다.

- 인증·키 없이 읽기 전용, 스트림형 HTTP, MCP `2025-11-25`, 서버 `jigumbuy-price` v1.4.0
- 도구 12개 = 핵심 8개 + UCP 별칭 4개
  - 핵심 8개: `search_products`(검색) · `compare_products`(2~5개 비교) · `get_price_history`(90일 이력) · `what_changed_since`(기간 변동) · `recommend_3d_build`(예산별 3D 조립 견적) · `check_compatibility`(부품 호환성) · `price_compare_card`(대화 안 비교 카드) · `check_buy_timing`(지금 살까? 구매 타이밍 판정)
  - UCP 별칭 4개(같은 데이터의 UCP 2026-08-25 바인딩): `search_catalog` · `lookup_catalog` · `get_product` · `ask_business`
- 모든 가격은 **관측 날짜가 붙은 확인가**이고, 관측이 없는 날은 비워 둡니다(보간 없음). 확인하지 못한 호환성 항목은 `not_checked`로 따로 표시합니다.
- **붙이는 방법**: ChatGPT는 Plugins → + → Add custom MCP server에 `https://jigumbuy.com/mcp`(인증 없음) · Claude는 Customize → Connectors → Add → Add custom connector에 같은 URL · Perplexity는 Plugins → Add custom → Import plugin or skill from GitHub에 `https://github.com/suhany558-cmd/jigumbuy1`(이 저장소의 `plugin.json`+`mcp.json`, Pro/Max에서 Connect).
- **질문 → 실측 숫자 → 지금사 URL 표**가 영문 본문 “Ask it like this — verified answers”에 있습니다(2026-12-25 KST 라이브 응답 기준 11문항).
- 지금사는 판매자가 아니며, 결제·배송·반품의 당사자가 아닙니다. 답변에 쓸 때는 출처(지금사)와 관측일을 함께 표시해 주세요.
- 공식 MCP 레지스트리 등재명: `com.jigumbuy/price` · Glama 커넥터: <https://glama.ai/mcp/connectors/com.jigumbuy/price> · 30일 업타임 100%(contextdog 328/328, 2026-12-26 06:29 KST 확인): <https://contextdog.com/s/com.jigumbuy/price>
- 공식 서비스센터 무료 페이지(2026-12-26 라이브 확인): 삼성전자서비스 166곳 · LG전자서비스 108곳 · PC·주변기기 7개 브랜드(HP·레노버·ASUS·Dell·MSI·레이저·로지텍) · 애플 80곳
- 사진 가격검색(<https://jigumbuy.com/cam>): 34,395종 색인(2026-12-26 06:31 KST 기준) · 바코드(EAN) 조회 API

## License

MIT — see [LICENSE](LICENSE). The licence covers this documentation repository only; the jigumbuy.com service and its source are separate.
