# 지금사 Price MCP — Korean PC parts & IT price data for AI assistants

[![mcptry](https://mcptry.com/badge/com.jigumbuy/price)](https://mcptry.com/servers/com.jigumbuy/price)
[![MCP](https://img.shields.io/badge/MCP-2025--06--18-6f42c1)](https://modelcontextprotocol.io)
[![transport](https://img.shields.io/badge/transport-streamable%20HTTP-2ea043)](#connect)
[![auth](https://img.shields.io/badge/auth-none%20%C2%B7%20read--only-lightgrey)](#tools)

[지금사 (jigumbuy.com)](https://jigumbuy.com) is a Korean price-comparison site for PC parts and consumer IT gear. Its main feature is a [3D PC build showroom](https://jigumbuy.com/showroom) where you pick a case, cooler, GPU and the rest and see the assembled build before buying.

This repository is the **public integration guide** for the site's remote MCP server. The server is hosted; its source code is private. Everything below is documentation only.

| | |
|---|---|
| **Endpoint** | `https://jigumbuy.com/mcp` |
| **Transport** | Streamable HTTP, JSON-RPC 2.0 over `POST` |
| **Protocol version** | `2025-06-18` |
| **Auth** | none — no API key, no OAuth, no sign-up |
| **Writes** | read-only. The server never places an order, changes a price, or touches a user account |
| **Market** | South Korea, prices in KRW, dates in KST |
| **Manifest** | <https://jigumbuy.com/.well-known/mcp.json> (tool `inputSchema` included) |
| **Machine index** | <https://jigumbuy.com/llms.txt> · <https://jigumbuy.com/.well-known/agent.json> |
| **Official MCP Registry** | `com.jigumbuy/price` |

## Tools (6)

| Tool | What it answers | Main arguments |
|---|---|---|
| `search_products` | "Find this part / IT product" — returns matches with the confirmed price and the date it was observed | `query`, `limit` (1–20, default 8) |
| `compare_products` | "Which of these is cheaper?" — 2–5 products side by side: today's confirmed price, seller count, observation time | `product_ids` or `queries` |
| `get_price_history` | "Is now a good time to buy?" — up to 90 days of daily min/max confirmed prices | `product_id` or `query`, `days` (7–90, default 90) |
| `what_changed_since` | "What moved this week?" — products whose confirmed price actually changed since a date, sorted by change rate | `since`, `min_change_pct`, `limit`, `category` |
| `recommend_3d_build` | "Build me a gaming PC for 1,500,000 KRW" — allocates a budget across parts from today's confirmed prices, then runs the 3D showroom's dimension catalog for compatibility | `budget`, `use` (`gaming` / `office` / `creator`), `preset` |
| `check_compatibility` | "Does this GPU fit that case?" — checks CPU socket, motherboard form factor, RAM type, GPU length, cooler height, PSU depth | `parts` |

Every tool returns both a short `text` rendering for the model and a `structuredContent` object you can parse.

## Connect

**Claude Code**

```bash
claude mcp add --transport http jigumbuy https://jigumbuy.com/mcp
```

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

**Claude.ai / ChatGPT** — Settings → Connectors → add a custom connector with the URL `https://jigumbuy.com/mcp`. No OAuth screen appears because there is nothing to authorize.

**No client at all?** The endpoint answers plain JSON-RPC:

```bash
curl -sS https://jigumbuy.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'

curl -sS https://jigumbuy.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_products","arguments":{"query":"RTX 5070","limit":3}}}'
```

## What the data is — and what it is not

- **Confirmed price with a date.** Every number is a *confirmed price* (확인가) observed from a seller on a specific day, and the tool output always carries that observation date in KST. Ask the assistant to show it; it is the only thing that makes the number meaningful a week later.
- **No invented points.** `get_price_history` returns only days that were actually observed. Missing days stay empty — the server does not interpolate, and neither should the answer.
- **Partial builds are labelled partial.** `recommend_3d_build` returns a `verdict` and `notes`: if only 3 of 8 parts have a price confirmed *today*, the total is the sum of those 3, the other parts are marked as earlier observations, and the build says it is not a finished quote.
- **Unknown compatibility stays unknown.** `check_compatibility` splits results into `blocking`, `warnings` and `not_checked`. When a catalog dimension is missing (GPU length, cooler height, PSU depth), it lands in `not_checked` with a reason instead of being guessed.
- **Not a store.** jigumbuy.com is not the seller and is not a party to payment, shipping or returns. Prices are observations, not offers, and stock can change between the observation and the click.
- **Korean market only.** Product names are mostly Korean retail names (e.g. `이엠텍 지포스 RTX 5070 MIRACLE WHITE D7 12GB`), so query with a model number when possible.
- **Attribution.** If you publish an answer built from this server, cite `지금사 (jigumbuy.com)` with the product link and the observation date.

## Example: a 1.5M KRW gaming build

```json
{"name":"recommend_3d_build","arguments":{"budget":1500000,"use":"gaming"}}
```

The reply for this budget on 2026-12-05:

- 8 parts allocated (Ryzen 5 7500F, B650M board, 16GB DDR5-5600, RTX 5060 8GB, 1TB NVMe, 850W PSU, case, air cooler)
- 3 of 8 carried a price confirmed that day; the total **376,774 KRW** covers only those 3, and the other 5 are returned as earlier observations with their dates
- compatibility `verdict: "partial"` — no blocking problems, and three dimension checks listed in `not_checked` because the catalog has no confirmed GPU length, cooler height or PSU depth for those parts

## Links

- Site: <https://jigumbuy.com>
- 3D build showroom: <https://jigumbuy.com/showroom>
- Price drops (RSS + JSON): <https://jigumbuy.com/feed.xml> · <https://jigumbuy.com/deals>
- Price trend: <https://jigumbuy.com/price-trend>
- Embeddable price cards, RSS and public data: <https://jigumbuy.com/developers>
- OpenAPI for the search API: <https://jigumbuy.com/openapi.json>

## 한국어 요약

지금사는 한국 PC 부품·IT 기기의 가격을 판매처에서 확인해 날짜와 함께 보여주는 사이트이고, 3D 쇼룸에서 조립 모습을 미리 볼 수 있습니다. 이 저장소는 그 사이트의 원격 MCP 서버(`https://jigumbuy.com/mcp`) 연결 안내 문서입니다. 서버는 지금사가 운영하며 소스는 비공개입니다.

- 인증·키 없이 읽기 전용, 스트림형 HTTP, MCP `2025-06-18`
- 도구 6개: `search_products`(검색) · `compare_products`(2~5개 비교) · `get_price_history`(90일 이력) · `what_changed_since`(기간 변동) · `recommend_3d_build`(예산별 3D 조립 견적) · `check_compatibility`(부품 호환성)
- 모든 가격은 **관측 날짜가 붙은 확인가**이고, 관측이 없는 날은 비워 둡니다(보간 없음). 확인하지 못한 호환성 항목은 `not_checked`로 따로 표시합니다.
- 지금사는 판매자가 아니며, 결제·배송·반품의 당사자가 아닙니다. 답변에 쓸 때는 출처(지금사)와 관측일을 함께 표시해 주세요.
- 공식 MCP 레지스트리 등재명: `com.jigumbuy/price`

## License

MIT — see [LICENSE](LICENSE). The licence covers this documentation repository only; the jigumbuy.com service and its source are separate.
