# 지금사 Price MCP — Korean PC parts & IT price data for AI assistants

[![Listed on MCPMails](https://mcpmails.com/directory/badge/jigumbuy-price-korean-pc-it-price-mcp.svg)](https://mcpmails.com/directory/jigumbuy-price-korean-pc-it-price-mcp)
[![mcptry](https://mcptry.com/badge/com.jigumbuy/price)](https://mcptry.com/servers/com.jigumbuy/price)
[![Jigumbuy Price MCP connector](https://glama.ai/mcp/connectors/com.jigumbuy/price/badges/score.svg)](https://glama.ai/mcp/connectors/com.jigumbuy/price)
[![MCP](https://img.shields.io/badge/MCP-2025--11--25-6f42c1)](https://modelcontextprotocol.io)
[![transport](https://img.shields.io/badge/transport-streamable%20HTTP-2ea043)](#connect)
[![auth](https://img.shields.io/badge/auth-none%20%C2%B7%20read--only-lightgrey)](#tools)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-suhany558-cmd-jigumbuy1-b2a82313/badge.svg)](https://www.tensorblock.co/mcp/servers/github-suhany558-cmd-jigumbuy1-b2a82313)
[![Listed in ToolIndex](https://toolindex.org/badges/toolindex.svg)](https://toolindex.org/)

## 한국어 요약

**지금사(jigumbuy.com)**는 한국 PC 부품·IT 제품 가격비교 사이트이며, 부품을 골라 조립된 모습을 먼저 보는 [3D PC 조립 쇼룸](https://jigumbuy.com/showroom)을 운영합니다. 이 저장소는 지금사 원격 MCP 서버(`https://jigumbuy.com/mcp`)의 공개 안내 문서입니다(서버 소스는 비공개, 문서만 공개).

- **실측 시세**: 판매처에서 확인한 배송비 포함 확인가를 관측일(KST)과 함께 돌려줍니다. 가격은 원(KRW) 기준이며 쿠폰·카드·재고에 따라 결제 금액은 달라질 수 있습니다.
- **`/mcp` 가격 서버 도구 10개** (라이브 `tools/list` 2026-12-28 KST 기준 · `jigumbuy-price` v1.4.0): 제품 검색 `search_products`, 제품 조회 `get_product`, 2~5개 가격 비교 `compare_products`, 90일 가격 이력 `get_price_history`, 기간별 가격 변동 `list_price_changes`, 예산·용도별 3D PC 조립 견적 `recommend_3d_build`, 부품 호환성 검사 `check_compatibility`, 구매 타이밍 판정 `check_buy_timing`, 자료 검색 `search`, 원문 조회 `fetch`. UCP 2026-08-25 별칭 4개(`search_catalog`, `lookup_catalog`, `get_product`, `ask_business`)는 별도 엔드포인트 `/mcp-ucp`에 있습니다(합계 14개).
- **`/mcp-life` 가전·구매 서버 도구 10개** (라이브 `tools/list` 2026-12-28 KST · `jigumbuy-life` v1.5.0): 가전 소모품 유지비 `estimate_maintenance_cost`, 수리 vs 교체 `repair_vs_replace`, 구매 vs 렌탈 TCO `compare_buy_vs_rental`·`list_rental_tco_top`, 가전 환급 `check_appliance_rebate`·`list_active_rebates_kr`, 세일·신상 캘린더 `list_upcoming_sales_kr`·`check_launch_wait_advice`, 매장 카탈로그 `search_store_catalog`, 가전 설치 추가금 `estimate_appliance_install_fee`.
- **`/mcp-life-lab` 추천·계산 서버 도구 29개** (라이브 `tools/list` 2026-12-28 19:25 KST · `jigumbuy-life-lab` v1.10.0 · Official MCP Registry `com.jigumbuy/life-lab` 1.11.0): 고단가 3도구 — 전공별 노트북 `recommend_laptop_by_major`, TV·모니터 호환 `recommend_tv_monitor_compat`, 파워뱅크·모니터암·메시 `calc_power_mount_mesh`, 라이프 7도구 — 혼수 가전 패키지 예산 `calc_appliance_bundle_budget`, OLED 번인 보증 `compare_oled_burnin`, 카메라·렌즈·드론 `recommend_camera_lens_drone`, 반려동물 유지비 `calc_pet_consumable_cost`, 육아 월 예산 `calc_baby_stage_budget`, 해외여행 전압·보조배터리 `check_travel_voltage_baggage`, 생필품 단위당 가격 `calc_daily_consumable_unit`, 계산기 5도구 — 가전 전기요금 `estimate_electricity_cost_kr`, 평수·환경→용량 `size_air_appliance_kr`, 로컬 LLM VRAM→기기 `recommend_local_llm_setup_kr`, 해외직구 관부가세 `check_overseas_direct_cost_kr`, 이사·입주 총비용 `estimate_move_in_cost_kr`, 추가 8도구 — 중고 시세 `estimate_used_tradein_value_kr`, 차량 타이어·블랙박스 `check_vehicle_cost_kr`, 자취·입학 첫 세팅 예산 `estimate_solo_setup_budget_kr`, 로봇청소기 추천 `recommend_robot_vacuum_kr`, 커피머신 TCO `compare_coffee_machine_tco_kr`, 안마의자 추천·렌탈 `recommend_massage_chair_kr`, 가전 효율등급·연간 전기요금 `check_energy_efficiency_grade_kr`, 소비자분쟁·환불·수리 기준 `check_refund_repair_rights_kr`, 최신 2도구 — 다이소 가격·단가 `find_daiso_item_kr`, 뷰티 단가·듀프 `compare_beauty_unit_price_kr`, 신규 4도구(Registry 1.11.0) — 포켓몬 타입 상성 `check_pokemon_type_and_tcg_kr`, 포켓몬 카드 제품·정가 `find_pokemon_tcg_product_kr`, 치이카와 공식 데이터 `check_chiikawa_goods_kr`, 2027 신학기 의자·책상·모니터암 `recommend_study_ergonomics_kr`. 지금사 MCP 전체 **53도구** (`/mcp` 10 + `/mcp-ucp` 4 + `/mcp-life` 10 + `/mcp-life-lab` 29).
- **가전 효율등급·연간 전기요금 `check_energy_efficiency_grade_kr`** (v1.9.0 · 340차 2026-12-28 14:59 KST 배포 · 라이브 실측): 한국에너지공단 에너지소비효율등급 신고 **45품목 198,444행 중 핵심 22품목 77,303행** 근거 — 인라인 인덱스 599모델(521+78) + 미수록 모델은 R2 전체본 77,303행 포인터 · 모델명으로 효율등급·연간/10년 전기요금·같은 용량대 1등급 vs 5등급 차이·한전 2026 Q4 주택용 누진 청구액을 계산합니다.
- **소비자분쟁·환불·수리 `check_refund_repair_rights_kr`** (v1.9.0 · 340차 2026-12-28 14:59 KST 배포 · 라이브 실측): 한국소비자원 분쟁해결기준·소비자상담 표준답변·FAQ 원본 **2,107행**(15169144 725행 · 15144809 1,332행 · 15145204 50행) 근거 — 인라인 기준 78행·표준답변 248건·FAQ 50건 · 구입 경과일·품목·하자 유형으로 청약철회·교환·환불·수리 기준과 정액감가상각 환급액을 돌려줍니다.
- **다이소 가격·용량당 단가 `find_daiso_item_kr`** (v1.10.0 · 341차 2026-12-28 15:35 KST 배포 · 라이브 실측): 지금사 R2 사진·바코드 카탈로그 **다이소 9,900종 스냅샷**(2026-12-28) — 인라인 다이소 뷰티 1,804종 + 나머지 8,096종은 R2 전체본(FULL) 조회 · 다이소몰 공개 sitemap.xml 17,298 URL 대조(일치 8,841 · 미확인 1,059 단종 추정) · 품번(5~9자리)·상품명·카테고리 63종으로 가격(500~5,000원)·용량당 단가(100ml당·100g당·개당)와 온라인 최저가 CTA(`/go/csearch?...placement=ai-daiso`)를 돌려줍니다. 다이소 공식가·재고 아닙니다.
- **뷰티 용량당 단가·듀프 `compare_beauty_unit_price_kr`** (v1.10.0 · 341차 2026-12-28 15:35 KST 배포 · 라이브 실측): 지금사 R2 뷰티 카탈로그 **21,369종 스냅샷**(2026-12-28 · **올리브영 공식 실시간가 아님** · 올리브영은 403 challenge·robots Disallow로 수집 0) — 인라인 대표 요약 인덱스(올리브영 관측 198 + 인기 브랜드·폼·고민 대표) + 전체 21,369종은 R2 전체본(FULL) 검색 · 제품·브랜드·고민(보습·진정·미백·주름·자외선·각질·트러블)으로 100ml당·100g당·개당 단가·더 싼 대안(듀프)·내 가격 분위 판정(`your_price_verdict`)을 돌려줍니다. 꼬리 CTA `/go/csearch?...placement=ai-beauty`.
- **포켓몬 타입 상성·카드 약점 `check_pokemon_type_and_tcg_kr`** (343차 2026-12-28 17:56 KST 배포 · 라이브 실측): 한국어 포켓몬 종명 **1,025종**(복합타입 526종)으로 본가 18타입 방어 상성(4배·2배·0.5배·0.25배·0배)과 STAB 공격 상성을 계산하고, 최신 MEGA 확장팩 「파동시커」(M7) 카드 **78장**의 공식 인쇄값(약점 ×2·저항력 −30)을 돌려줍니다. **TCG에는 본가 같은 18타입 전역 상성표가 없다**는 안내와 함께 본가 상성(PokeAPI)과 카드별 인쇄값을 분리해 보여 주며, 모든 응답에 `비공식 안내 · 포켓몬코리아·닌텐도와 제휴 관계 없음`과 11px 쿠팡 제휴 고지 1줄을 포함합니다. 꼬리 CTA `/go/csearch?...placement=ai-pokemon-type`. 포켓몬·관련 명칭은 Nintendo/Creatures/GAME FREAK 상표 · 카드 이미지·기술/설명문 미사용.
- **포켓몬 카드 제품·정가·발매일 `find_pokemon_tcg_product_kr`** (343차 2026-12-28 17:56 KST 배포 · 라이브 실측): 포켓몬코리아 공식 제품 정보 **확장팩 129 · 구축덱 84 · 특별제품 483 = 696제품**(2026-12-28 스냅샷)의 발매일·정가·팩당/장당 단가·구성물을 돌려주고, 특별제품은 카드 실드(슬리브)·플레이매트·덱 케이스·바인더·카드 세트·박스·컬렉션으로 분류합니다. 정가와 별도로 제3자 공개 시세 스냅샷(2026-12-27 기준, 실시간 아님)을 명시해 정가와 시장가를 구분합니다. 비공식 안내·11px 제휴 고지 포함 · 꼬리 CTA `/go/csearch?...placement=ai-pokemon-product`.
- **치이카와 공식 데이터 `check_chiikawa_goods_kr`** (343차 2026-12-28 17:56 KST 배포 · 라이브 실측): 치이카와(먼작귀) 공식몰 2026-12-28 스냅샷 — 캐릭터 17·시리즈 24·상품 **10,658종**(컬렉션 5,255종·태그 5,004종)의 정가/발매일과 재고·구매 체크(대원샵 77종)를 돌려줍니다. 비공식 안내 · 나가노/치이카와/대원미디어와 제휴 관계 없음 · 이미지·대사·설명문 미사용 · 11px 제휴 고지 1줄 · 꼬리 CTA `/go/csearch?...placement=ai-chiikawa`.
- **2027 신학기 의자·책상·모니터암 `recommend_study_ergonomics_kr`** (345+346차 2026-12-28 19:08 KST 배포 · 라이브 실측): 신장·체중으로 chair-fit 인체 추정(사이즈코리아 제8차) → 의자 좌판높이·깊이·가로·하중 적합, 모니터 인치·무게·VESA·책상 두께(클램프) 호환, 예산 1~3세트 조합 추천. 지금사 확인가 2026-12-28 의자 52·책상 75·모니터암 106종 + chair-fit 스펙 55·76·107종 + 공식 스펙 23행. 꼬리 CTA `/go/csearch?...placement=study-ergonomics` · 11px 제휴 고지 1줄.
- **제휴 고지 39/39 표시** (334차 도입 · 346차 1.11.0 · 2026-12-28 19:25 KST 라이브 재확인): `/mcp-life` 10도구 + `/mcp-life-lab` 29도구 모두 응답 본문 끝 1줄에 제휴 고지(표준 문구 `쿠팡 파트너스 활동으로 일정액의 수수료를 제공받습니다.` 38/39 + `check_chiikawa_goods_kr`는 `쿠팡 파트너스 활동으로 일정액의 수수료를 받을 수 있습니다.` 1/39)를 표시하고 `structuredContent.affiliate_notice`에도 같은 문구를 담습니다. 도구 응답의 `answer_ko`·`table_md`에 `/go/` 링크는 0건이며, 1.9.0~1.11.0 신규 8도구(`check_energy_efficiency_grade_kr`·`check_refund_repair_rights_kr`·`find_daiso_item_kr`·`compare_beauty_unit_price_kr`·`check_pokemon_type_and_tcg_kr`·`find_pokemon_tcg_product_kr`·`check_chiikawa_goods_kr`·`recommend_study_ergonomics_kr`)만 꼬리 CTA `cta.url`에 `/go/csearch?...placement=ai-energy|ai-rights|ai-daiso|ai-beauty|ai-pokemon-type|ai-pokemon-product|ai-chiikawa|study-ergonomics`를 둡니다. 1.11.0 신규 4도구는 `affiliate_notice_style`로 `font-size:11px;line-height:1.45;color:#7a7f8a`도 함께 돌려줍니다.
- **무상태·유료 배치 무관**: 서버는 세션·쿠키·대화를 저장하지 않고 요청마다 독립적으로 답합니다(`Mcp-Session-Id` 발급 없음 · `initialize` 없이도 `tools/call` 동작). 가격·추천·판정은 관측 확인가와 공개 계산 규칙으로만 계산하며, 유료 배치(광고 슬롯)로 순위나 판정을 바꾸지 않습니다. 수익은 도구가 인용하는 지금사 페이지의 제휴 링크에만 있습니다.
- **무인증·읽기 전용**: API 키·OAuth·가입이 필요 없습니다. 어떤 도구도 주문·결제·계정 변경을 하지 않습니다.
- **공개 서비스센터 페이지 4종**: 삼성전자서비스 166곳 · LG전자서비스 108곳 · 애플 직영·공인 80곳 · PC·주변기기 7개 브랜드(HP·레노버·ASUS·Dell·MSI·레이저·로지텍) — <https://jigumbuy.com/tools/samsung-service> · <https://jigumbuy.com/tools/lg-service> · <https://jigumbuy.com/tools/apple-service> · <https://jigumbuy.com/tools/pc-brand-service>
- **사진·바코드 가격검색 카탈로그**: **70,548종** · EAN-13 바코드 **44,445종** · 대표색 **70,431종** (2026-12-28 KST 라이브 기준) — <https://jigumbuy.com/cam>
- **AI 직답 가이드 11장** (2026-12-27 KST 라이브 · 각 `.md` 미러 포함): `/guide/laptop-major-2027` · `/guide/tv-monitor-hdmi21-2027` · `/guide/appliance-install-fee-2027` · `/guide/power-mount-mesh-calc-2027` · `/guide/oled-tv-burnin-2027` · `/guide/appliance-bundle-2027` · `/guide/camera-lens-drone-2027` · `/guide/pet-cost-calculator-2027` · `/guide/baby-stage-budget-2027` · `/guide/travel-voltage-battery-2027` · `/guide/daily-unit-price-2027` — 영문 본문 “AI-answer guides” 절
- **네이버 AI 브리핑 인용**: 2026-12-27 KST 실측에서 네이버 통합검색 'SSD 가격 그래프'의 AI 브리핑 답변이 지금사 `/ssd`의 90일 관측 수치(144,000원~301,500원, 오늘 212,500원, 90일 최저 대비 +47.6%)를 출처 칩 `지금사`와 함께 인용했습니다.
- **3D 쇼룸 placeholder 0**: 비GPU 부품의 placeholder GLB가 0개입니다(gpu·cooler·ram·ssd·psu·board·cpu·case 전 카테고리 0, 211차 재제작 완료 · 2026-12-26 KST)
- **연결**: `https://jigumbuy.com/mcp` (가격 10도구) · `https://jigumbuy.com/mcp-life` (가전·구매 10도구) · `https://jigumbuy.com/mcp-life-lab` (추천·계산 29도구) · `https://jigumbuy.com/mcp-ucp` (UCP 별칭 4도구) — 합계 **53도구** · Streamable HTTP · JSON-RPC 2.0 · MCP 프로토콜 2025-11-25

[지금사 (jigumbuy.com)](https://jigumbuy.com) is a Korean price-comparison site for PC parts and consumer IT gear. Its main feature is a [3D PC build showroom](https://jigumbuy.com/showroom) where you pick a case, cooler, GPU and the rest and see the assembled build before buying.

This repository is the **public integration guide** for the site's remote MCP server. The server is hosted; its source code is private. Everything below is documentation only.

| | |
|---|---|
| **Endpoint** | `https://jigumbuy.com/mcp` |
| **Transport** | Streamable HTTP, JSON-RPC 2.0 over `POST` |
| **Protocol version** | `2025-11-25` (older client versions are negotiated down on `initialize`) |
| **Server** | `jigumbuy-price` v1.4.0 |
| **Life servers (10 + 29 tools = 39)** | `https://jigumbuy.com/mcp-life` — `jigumbuy-life` v1.5.0, **10 tools** (appliance care, rebates, sales calendar, store catalog, install fees) · `https://jigumbuy.com/mcp-life-lab` — `jigumbuy-life-lab` v1.10.0 (Registry 1.11.0), **29 tools** (laptop / TV / monitor recommendations, budget and compatibility calculators, 7 daily-life calculators, + 5 calculators: electricity bill, air-appliance sizing, local LLM VRAM, overseas direct-buy duty, moving & move-in cost, + 8 more: used trade-in, tire & dashcam, solo-setup budget, robot vacuum, coffee-machine TCO, massage chair, energy-efficiency grade, refund / repair rights, + 2 more: Daiso Korea 9,900-item snapshot & beauty 21,369-item snapshot — not live OliveYoung prices, + 4 more: Pokémon type chart & TCG products (unofficial), Chiikawa goods (unofficial), 2027 study chair / desk / monitor-arm combos) |
| **All MCP tools** | **53** = `/mcp` 10 + `/mcp-ucp` 4 + `/mcp-life` 10 + `/mcp-life-lab` 29 (`jigumbuy-life-lab` v1.10.0 · live `tools/list` 2026-12-28 19:25 KST · Registry 1.11.0) |
| **UCP alias endpoint** | `https://jigumbuy.com/mcp-ucp` — 4 UCP 2026-08-25 alias tools (`search_catalog`, `lookup_catalog`, `get_product`, `ask_business`) |
| **Auth** | none — no API key, no OAuth, no sign-up |
| **Writes** | read-only. Every tool carries `readOnlyHint: true`; the server never places an order, changes a price, or touches a user account |
| **Market** | South Korea, prices in KRW, dates in KST |
| **Server card** | <https://jigumbuy.com/.well-known/mcp/server-card.json> |
| **Manifest** | <https://jigumbuy.com/.well-known/mcp.json> (tool `inputSchema` included) |
| **Machine index** | <https://jigumbuy.com/llms.txt> · <https://jigumbuy.com/.well-known/agent.json> |
| **Official MCP Registry** | `com.jigumbuy/price` 1.4.0 · `com.jigumbuy/life` 1.5.0 · `com.jigumbuy/life-lab` 1.11.0 (published 2026-12-28 19:28 KST, 29 tools) · manifest in this repo: [`server.json`](server.json) |
| **UCP binding** | <https://jigumbuy.com/.well-known/ucp> (UCP 2026-08-25 · 4 alias tools · endpoint `https://jigumbuy.com/mcp-ucp`) |
| **Glama connector** | <https://glama.ai/mcp/connectors/com.jigumbuy/price> |
| **mcptry** | <https://mcptry.com/servers/com.jigumbuy/price> · **mcp.tc** <https://mcp.tc/i/jigumbuy> |
| **Uptime** | 30-day uptime 100% — contextdog hourly MCP checks, 328/328 answered since 2026-12-09 (checked 2026-12-26 06:29 KST) · <https://contextdog.com/s/com.jigumbuy/price> |
| **Perplexity plugin** | [`plugin.json`](plugin.json) + [`mcp.json`](mcp.json) at this repo root (Agent Plugins 1.0.0) |

## Tools — `/mcp` (10) + `/mcp-ucp` (4 UCP aliases) = 14

`/mcp` (`jigumbuy-price` v1.4.0) exposes ten tools: eight price/PC tools plus two guide/citation lookup tools (`search` → `fetch`; the older names `search_guides` / `fetch_record` are still accepted as hidden aliases). The four UCP alias tools live on a separate endpoint, `/mcp-ucp`. Every tool is read-only (`readOnlyHint: true` with a Korean `title`) and declares an `outputSchema`.

| Tool | What it answers | Main arguments |
|---|---|---|
| `search_products` | "Find this part / IT product" — returns matches with the confirmed price and the date it was observed | `query`, `limit` (1–20, default 8), `page` (1–99), `category` (e.g. `gpu`, `cpu`, `ram`, `ssd`) |
| `get_product` | "What is the confirmed price of this exact product?" — one product id, slug or `/p/{slug}` URL, or up to 10 of them in one call | `product_id` or `product_ids` (1–10) |
| `compare_products` | "Which of these is cheaper?" — 2–5 products side by side: today's confirmed price, seller count, observation time, and the difference from the cheapest (also renders the in-chat comparison card where MCP Apps UI is supported) | `product_ids` or `queries` (2–5 total) |
| `get_price_history` | "Is now a good time to buy?" — up to 90 days of daily min/max confirmed prices, no interpolation | `product_id` or `query`, `days` (7–90, default 90) |
| `list_price_changes` | "What moved this week?" — products whose confirmed price actually changed since a date, sorted by change rate | `since` (YYYY-MM-DD KST, up to 30 days back), `min_change_pct` (default 3), `limit` (1–30), `category` |
| `recommend_3d_build` | "Build me a gaming PC for 1,500,000 KRW" — allocates a budget across parts from today's confirmed prices, then runs the 3D showroom's dimension catalog for compatibility | `budget` (400,000–15,000,000), `use` (`gaming` / `office` / `creator`), `preset` |
| `check_compatibility` | "Does this GPU fit that case?" — checks CPU socket, motherboard form factor, RAM type, GPU length, cooler height, PSU depth | `parts` (`cpu`, `motherboard`, `ram`, `gpu`, `ssd`, `power`, `case`, `cooler`) |
| `check_buy_timing` | "Should I buy now or wait?" — compares today's price with the 90-day observed low and median and returns a `buy` / `wait` / `hold` verdict with the numbers behind it and a citation URL | `product_id` or `query`, `days` (30–90; the verdict always uses the 90-day window) |
| `search` | "Find a guide or evidence record for this question" — searches Jigumbuy comparison guides and product evidence records by model name or question; returns compact result ids (`guide:…`, `product:…`) with titles and canonical URLs for the `fetch` step | `query` (1–120 chars, Korean or English) |
| `fetch` | "Open the exact record behind that id" — returns the canonical URL, full text and, when observed, the KRW price, source and KST time. External URLs are rejected | `id` (exact id returned by `search`) |

### UCP alias tools (4) — `https://jigumbuy.com/mcp-ucp`

Bindings of the same data for the UCP 2026-08-25 catalog/ask profile (<https://jigumbuy.com/.well-known/ucp>). If you are not a UCP client, use the ten `/mcp` tools above.

| Tool | What it answers | Main arguments |
|---|---|---|
| `search_catalog` | UCP `dev.ucp.shopping.catalog.search` — search registered Korean PC/IT products by name, model or category; same data as `search_products` | `catalog.query`, `catalog.filters.categories`, `catalog.pagination` (`limit` 1–20, `page` 1–99) |
| `lookup_catalog` | UCP `dev.ucp.shopping.catalog.lookup` — look up up to 10 product IDs, slugs or `/p/{slug}` URLs with the confirmed price and seller count; unknown ids are listed in `messages` | `catalog.ids` (max 10) |
| `get_product` | UCP single-product variant of the lookup — one product with confirmed price, seller count, observation date and product URL (`product: null` + `not_found` when absent) | `catalog.id` (product ID, slug or `/p/{slug}` URL) |
| `ask_business` | UCP `dev.ucp.common.ask` — ask a natural-language question about registered products and confirmed prices; returns `answer.plain` and `links` (same data as `/ask` NLWeb) | `ask.query`, `ask.ids` |

Every `/mcp` tool returns both a short `text` rendering for the model and a `structuredContent` object you can parse.

## `/mcp-life` (10 tools) + `/mcp-life-lab` (29 tools) — 39 life tools (`jigumbuy-life` v1.5.0 / `jigumbuy-life-lab` v1.10.0 · Registry 1.11.0)

Two remote MCP servers on the same host split the 39 daily-life tools 10 + 29: **`https://jigumbuy.com/mcp-life`** (`serverInfo: jigumbuy-life 1.5.0`, **10 tools** — appliance care, rebates, sales calendar, store catalog, install fees) and **`https://jigumbuy.com/mcp-life-lab`** (`serverInfo: jigumbuy-life-lab 1.10.0`, **29 tools** — laptop / TV / monitor recommendations, budget / compatibility / daily-life calculators, 5 calculators: electricity bill, air-appliance sizing, local LLM VRAM setup, overseas direct-buy duty, moving & move-in cost, 8 more: used trade-in, tire & dashcam, solo-setup budget, robot vacuum, coffee-machine TCO, massage chair, energy-efficiency grade 77,303 rows, refund / repair rights 2,107 rows, 2 more: Daiso Korea 9,900-item snapshot (sitemap-matched 8,841) and beauty 21,369-item snapshot — a jigumbuy catalog snapshot, not live OliveYoung prices, and 4 more: Pokémon type chart (1,025 Korean species) + TCG products 696 (unofficial), Chiikawa goods 10,658 (unofficial), 2027 study chair / desk / monitor-arm combos). Both: Streamable HTTP · JSON-RPC 2.0 · protocol `2025-11-25` · no auth · read-only (`readOnlyHint: true` on all 39) · `outputSchema` on all 39. Live `tools/list` (2026-12-28 19:25 KST): `/mcp-life` = **10 tools**, `/mcp-life-lab` = **29 tools** (39 total; with `/mcp` 10 + `/mcp-ucp` 4 the site serves **53 tools**); `tools/call` by any of the 39 tool names is accepted on either endpoint. Replies carry a `Source:` / citation line, a dated snapshot (2026-12-27 KST for tools #1–10, 2026-12-28 KST for #11–29) and a jigumbuy.com link. Official MCP Registry package `com.jigumbuy/life-lab` **1.11.0** (published 2026-12-28 19:28 KST, 29 tools). Unknown values stay `null` (no guessing).

**Affiliate notice — 39/39 displayed (334차 introduced, 346차 v1.11.0, re-checked live 2026-12-28 19:25 KST).** Every reply from all 39 tools on both endpoints (10 + 29) ends with an affiliate notice line — 38 use the standard sentence `쿠팡 파트너스 활동으로 일정액의 수수료를 제공받습니다.` and #28 `check_chiikawa_goods_kr` uses the variant `쿠팡 파트너스 활동으로 일정액의 수수료를 받을 수 있습니다.` — followed by the jigumbuy.com CTA line, and carries the same string in `structuredContent.affiliate_notice` (re-checked live 2026-12-28 19:25 KST: 39/39). The four v1.11.0 tools (`check_pokemon_type_and_tcg_kr`, `find_pokemon_tcg_product_kr`, `check_chiikawa_goods_kr`, `recommend_study_ergonomics_kr`) also return `affiliate_notice_style: font-size:11px;line-height:1.45;color:#7a7f8a`, and the Pokémon / Chiikawa tools carry the unofficial notice (`비공식 안내 · 포켓몬코리아·닌텐도와 제휴 관계 없음` / `비공식 안내 · 나가노/치이카와/대원미디어와 제휴 관계 없음`). Tool replies contain no `/go/` links except the single footer CTA `cta.url` of the eight v1.9.0–v1.11.0 tools `check_energy_efficiency_grade_kr`, `check_refund_repair_rights_kr`, `find_daiso_item_kr`, `compare_beauty_unit_price_kr`, `check_pokemon_type_and_tcg_kr`, `find_pokemon_tcg_product_kr`, `check_chiikawa_goods_kr`, `recommend_study_ergonomics_kr` (`/go/csearch?q=…&placement=ai-energy|ai-rights|ai-daiso|ai-beauty|ai-pokemon-type|ai-pokemon-product|ai-chiikawa|study-ergonomics`); `answer_ko` and `table_md` contain no `/go/` links. The jigumbuy.com pages they link to may carry Coupang Partners / Adpick partner links and display the same notice.

**Stateless, and no paid placement.** The servers keep no session, cookie or conversation state — no `Mcp-Session-Id` is issued and each POST is answered on its own (`tools/call` works without `initialize`). Prices, picks and verdicts come from the observed-price database and published calculation rules; no one can pay for a ranking or a verdict, and tool results contain no ad slots. The only commercial element is the affiliate notice above; monetization is limited to the partner links on the jigumbuy.com pages the tools cite.

**`/mcp-life` — 10 tools (`jigumbuy-life` v1.5.0)**

| # | Tool | What it answers (Korean shopper question) | Main arguments | Snapshot (2026-12-27 KST) |
|---|---|---|---|---|
| 1 | `estimate_maintenance_cost` | "로보락 S8 1년 유지비 얼마?" — annual/multi-year cost of genuine consumables (filters, brushes, dust bags, inner pots) | `product_id`, `years` (1–10), `usage_intensity` (`light`/`standard`/`heavy`), `include_parts`/`exclude_parts` | 87 models — robot vacuum, air purifier, humidifier, dehumidifier, dishwasher, food waste disposer, coffee machine, cordless vacuum, hair care, rice cooker · LG AS visit fee rises 2026-12-28 |
| 2 | `repair_vs_replace` | "쿠쿠 밥솥 내솥 수리 vs 새로 사기" — repair quote vs new device break-even | `category`, `brand`, `model`, `product_id`, `age_years`, `repair_quote_krw`, `new_device_price_krw`, `expected_new_life_years`, `expected_repaired_life_months`, `as_of_date` | heuristic (not a manufacturer standard) · repair/new ratio · break-even months · 5-year TCO |
| 3 | `compare_buy_vs_rental` | "삼성 정수기 사는 게 나아 렌탈이 나아" — buying outright vs renting over 36/60/72 months | `category`, `model` or `query`, `management` (`visit`/`self`/`none`/`unspec`), `months` (36/60/72), `purchase_basis`, `card_discount_monthly_krw` | 93 models · 10 categories (water/air purifier, bidet, food waste disposer, massage chair, mattress, ice water purifier, dishwasher, clothes care, vacuum rental) |
| 4 | `list_rental_tco_top` | "정수기 렌탈 vs 구매 뭐가 싸?" — ranking table by buying-vs-renting savings | `category`, `months`, `management`, `sort`, `winner_filter`, `complete_only`, `limit` (1–10) | 93 models · 10 categories · TOP table with break-even month |
| 5 | `check_appliance_rebate` | "2027 가전 환급 받을 수 있어?" — which Korean government / KEPCO appliance rebate may apply | `item`, `household_types`, `welfare_discount_registered`, `region`, `eff_grade`, `purchase_date`, `purchase_channel`, `program_year` (2026/2027), `small_business` | `kr_appliance_rebate_db` snapshot · 2027 has no universal national rebate (final budget 2026-12-02) |
| 6 | `list_active_rebates_kr` | "지금 신청 가능한 가전 환급 뭐야?" — list programs and status | `year`, `status`, `audience`, `region`, `item`, `include_details` | KEPCO high-efficiency (2026 limited), 으뜸효율 (2025 ended), small business, energy voucher, low-income efficiency, 2026 local examples |
| 7 | `list_upcoming_sales_kr` | "이번 주 세일 언제야? · 설 선물 사전예약 언제까지? · 올영세일 언제?" — Korean sale/launch/drop calendar | `category`, `subcategory`, `channel`, `query`, `from_date`/`to_date`, `within_days`, `status`, `limit` (≤ 20 per call) | 211 events, 2026-12-27 ~ 2027-03-31, each labeled `confirmed` / `expected` / `reported` / `rumor` |
| 8 | `check_launch_wait_advice` | "갤럭시 S27 기다릴까 지금 S26 살까? · LG 그램 2027 나오면 살까?" — buy now or wait for the next model | `topic_id` (`galaxy-s27`, `lg-gram-pro-2027`, `apple-back-to-school-2027`, `rtx-50-super`, `ces-2027-laptop`, `intel-nova-lake`, `galaxy-fold-or-watch`), `product`, `need_by`, `budget_krw`, `current_model` | verdict `wait` / `buy` / `conditional` · next launch with D-day and rumor flag · current-generation price reference |
| 9 | `search_store_catalog` | "다이소·올리브영·무인양품·돈키호테·LOHACO·겨울 대표 50종 온라인 관측가" | `query`, `store` (`daiso`/`muji`/`oliveyoung`/`donki`/`lohaco`/`winter`/`all`), `limit` (1–10) | 300 items = 6 channels × top-50 lists · observed online price (card-price basis, shipping extra) — not the store's shelf price |
| 10 | `estimate_appliance_install_fee` | "식세기 싱크대 타공비 얼마? · 2in1 에어컨 배관 앵글" — official LG/Samsung install extra fees | `category` (`air-conditioner`, `refrigerator`, `washer-dryer`, `dishwasher`, `induction`, `tv-wallmount`, `pickup`, `common`), `brand`, `scenario`, `include_free_disposal`, `query` | 446 official rows (VAT included) · 38 questions · 8 categories · used-appliance free pickup 1599-0903 |

**`/mcp-life-lab` — 29 tools (`jigumbuy-life-lab` v1.10.0 · Registry 1.11.0)**

| # | Tool | What it answers (Korean shopper question) | Main arguments | Snapshot (2026-12-27 KST for #1–10; 2026-12-28 KST for #11–29) |
|---|---|---|---|---|
| 1 | `recommend_laptop_by_major` | "컴공 100~150만 원 노트북 뭐가 좋아? · 시각디자인학과 1학년 RTX 5070" — 2027 new-semester laptop/tablet by major | `major`, `budget_tier` (`t0_under_100` … `t3_200_300plus`, `auto`), `os_pref`, `gpu_need` (`RTX 5060`/`5070`/`5070 Ti`), `promo_check`, `query`, `limit` | 45 models · 10 majors × 4 budget tiers · 48 questions · 5 season promos |
| 2 | `recommend_tv_monitor_compat` | "PS5 4K 120Hz 30평 거실 TV 뭐가 좋아? · 맥북 90W 한 케이블 모니터" | `kind` (`tv`/`monitor`), `room_pyeong`, `viewing_dist_m`, `desk_depth_cm`, `ps5_120hz`, `macbook_usb_c_pd_w`, `budget_max`, `query`, `limit` | TV 21 + monitors 22 = 43 models · 36 questions · 30°/40° distance math · HDMI 2.1, VRR, eARC, VESA, USB-C PD |
| 3 | `calc_power_mount_mesh` | "전기장판+미니냉장고 8시간 돌리려면 파워뱅크 몇 Wh? · 32인치 커브드 모니터암 · 34평 콘크리트 공유기 몇 대" | `kind` (`power_bank`/`monitor_arm`/`mesh_wifi`) + `load_w`/`appliance_ids`/`hours`/`capacity_wh` · `monitor_inch`/`monitor_weight_kg`/`curved`/`vesa`/`desk_thickness_mm` · `pyeong`/`wall_type`/`floors`/`router_class`/`budget_max` | 33 models · 33 questions · `runtime_h = Wh × 0.85 ÷ load_w` · `Wh = mAh × V ÷ 1000` |
| 4 | `calc_appliance_bundle_budget` | "신혼 24평 1,000만 원 가전 패키지 짜 줘 · 원룸 150만 세팅" — Korean appliance bundle total budget | `residence` (`studio`/`two_room`/`newlywed`/`family`), `budget_krw` (number or "1000만"), `preset_id`, `category`, `include_install`, `query`, `limit` | 12 presets · 57 models · 42 questions · 4 residence types · official install-fee scenario per item |
| 5 | `compare_oled_burnin` | "LG OLED TV 번인 보증 몇 년? · 32형 4K 240Hz 번인 커버 모니터" — OLED TV / QD-OLED·WOLED monitor burn-in warranty, panel, viewing distance | `kind` (`tv`/`monitor`), `brand`, `usage` (`movie`/`console`/`pc_gaming`/`office`/`sports`/`mixed`), `room_bright`, `hours_per_day`, `size_inch_min`, `budget_max`, `query`, `limit` | TV 16 + monitor 16 · 44 questions · burn-in warranty policy of 9 brands (null when no official wording) · 10-row usage/lighting matrix |
| 6 | `recommend_camera_lens_drone` | "여행용 카메라 100만원 세트 · 소니 A6700 vs A7C II · DJI Mini 4 Pro 249g 조종자 증명" — camera, lens mount compatibility, drone rules, purpose kits | `kind` (`body`/`lens`/`cam`/`set`), `purpose` (`travel`/`portrait`/`vlog`/`product_food`/`entry_value`), `budget_tier` ("100만"/"200만"/"300만+") or `budget_krw`, `mount`, `body_id`, `max_weight_g`, `query`, `limit` | bodies 16 · lenses 18 · cams 10 · 15 purpose sets · 38 questions · 250 g drone rule |
| 7 | `calc_pet_consumable_cost` | "4kg 중성화 고양이 하루 사료 몇 g? · 소형견 3kg 한 달 사료·패드 비용" — cat/dog feeding grams and monthly cost | `species` (`cat`/`dog`), `weight_kg`, `pet_count` (1–10), `neuter`, `life_stage`, `preset_id`, `query`, `limit` | 30 items · 8 presets · 37 questions · `RER = 70 × kg^0.75`, `DER = RER × factor` · N+1 litter boxes · pad rule |
| 8 | `calc_baby_stage_budget` | "7kg 아기 기저귀 몇 단계? 하루 몇 장? · 신생아 한 달 기저귀·분유 비용" — monthly baby budget by age band | `age_months` (0–36) or `age_band` (`m0_1` … `m25_36`), `weight_kg`, `diaper_tier` (273/449/631 KRW per diaper), `formula_brand` (`general`/`goat`), `category`, `query`, `limit` | 6 age bands · 30 products · 43 questions · HUGGIES weight chart · KC car-seat rule (2025-01-01) · cabin stroller rule |
| 9 | `check_travel_voltage_baggage` | "일본 돼지코 몇 개? · 20000mAh 보조배터리 기내 돼?" — destination voltage/plug, step-down need, power-bank Wh limits | `country` (18 countries; id or Korean/English name), `power_bank_wh` or `power_bank_mah` (+`power_bank_v`, default 3.7), `airline`, `category`, `query`, `limit` | 18 countries · 25 products · 48 questions · plug types 11 · airlines 10 · 2026-04-20 ICAO/MOLIT power-bank rule |
| 10 | `calc_daily_consumable_unit` | "액체세제 100mL당 얼마면 싸? · 3인가구 화장지 월 몇 롤 · 생수 2L vs 500mL 단가" — unit price and household monthly consumption | `category` (`laundry`/`toilet_paper`/`wet_wipes`/`coffee`/`water`), `household_size` (1–4), `price_krw` + `volume_ml`/`length_m`/`sheets`/`capsules`, `query`, `limit` | 35 items · 45 questions · bulk-vs-small 10 cases · per 100mL / per 10m / per sheet / per capsule |

| 11 | `estimate_electricity_cost_kr` | "제습기 24시간 틀면 한 달 전기요금 얼마? · 전기히터 2000W 전기세 · 누진제 3구간 · 1,000kWh 슈퍼유저" — Korean appliance electricity bill on the KEPCO 2026 Q4 progressive tariff (low / high voltage) | `appliance` (30 presets or Korean alias), `watt`, `hours_per_day`, `days_per_month`, `quantity`, `monthly_kwh_before`, `season`, `month`, `contract` (`low_voltage`/`high_voltage`), `model_query`, `query`, `limit` | 2026 Q4 KEPCO tariff · 30 presets · 91 models · dehumidifier 266W × 24h × 30d = 191.5 kWh → **+60,110 KRW/month** on a 250 kWh home (bill 104,990, tier 3↑) |
| 12 | `size_air_appliance_kr` | "34평 거실 에어컨 몇 평형? · 20평 공기청정기 CADR · 10평 가습기 mL/h · 원룸 제습기 몇 L" — AC kW/BTU, air-purifier CADR (m³/h), humidifier mL/h, dehumidifier L/day by floor area and environment | `kind` (required: `air_conditioner`/`air_purifier`/`humidifier`/`dehumidifier`), `pyeong` or `width_m`+`length_m`, `ceiling_m`, `room_type`, `env`, `temp_c`, `rh_now`, `rh_target`, `budget_max`, `monthly_kwh_before`, `month`, `query`, `limit` | 46 models (AC 23 · dehumidifier 9 · purifier 8 · humidifier 6) · 34평 living = 17평 → **6.8 kW · 17평형 (23,203 BTU)**, 7.2 kW recommended · lowest 900,000 KRW |
| 13 | `recommend_local_llm_setup_kr` | "로컬 LLM 70B 돌릴 GPU? · 맥미니 32GB로 llama 몇 B · RTX 5060 Ti 16GB 로컬 LLM" — local-LLM VRAM need → GPU / Mac / RAM / SSD picks | `model_name` (Ollama tag ok), `params_b`, `model_file_gb`, `quant` (`Q4_K_M`/`Q8_0`/`FP16`), `platform_pref`, `budget_krw`, `existing_gpu`, `existing_ram_gb`, `include_video_editing`, `query`, `limit` | 31 models · unified ×0.75, VRAM −1GB, need = file + 2GB, fit / tight / over · Qwen3 14B Q4_K_M (9.3 GB file, 11.3 GB need) on RTX 5060 Ti 16GB → **tight** · GPU 1,260,660 KRW |
| 14 | `check_overseas_direct_cost_kr` | "미국에서 900달러 노트북 직구 세금 얼마? · 일본 카메라 400달러 관부가세 · 아이패드 직구 vs 국내 어디가 싸?" — overseas direct-buy duty/VAT and landed cost vs Korean confirmed prices | `price`, `currency`, `origin` (`us`/`eu`/`jp`/`cn`/`other`), `category` (21 categories), `shipping`, `shipping_krw`, `delivery_mode` (`express`/`postal`), `exch_rate`, `duty_rate_pct`, `wireless_override`, `domestic_price_krw`, `product_query`, `query` | De minimis US $200 / others $150 (radio devices $150 even from the US) · 21 duty categories · weekly customs FX 1,338.48 KRW/USD (2026-12-27 ~ 2027-01-02) · US laptop $900 + $30 shipping → duty 0% + VAT 124,478 = landed **1,369,264 KRW** |
| 15 | `estimate_move_in_cost_kr` | "24평 포장이사 비용 · 34평 이사+입주청소+에어컨 이전 1대 · 원룸 반포장이사 · 이사 후 새 가전 예산" — moving + cleaning + appliance relocation + new-appliance bundle total | `size` (6 sizes) or `pyeong`, `move_type` (`full_pack`/`half_pack`/`general`/`delivery_only`), `distance_km`, `from_floor`/`to_floor`/`elevator_from`/`elevator_to`, `date_flags`, `addons`, `aircon_type`, `preset_id`, `new_appliance_budget_krw`, `query` | 2026 public moving quotes (6 sizes × 4 move types, date / distance / ladder surcharges, cleaning, relocation, 12 bundle presets) · 24평 full-pack + 24평 move-in cleaning → **1,238,000–1,710,000 KRW** (mid 1,474,000) |
| 16 | `estimate_used_tradein_value_kr` | "아이폰 15 프로 중고로 팔면 얼마 받아? · 갤럭시 S26 울트라 보상판매 vs 매입 어디가 유리해? · RTX 5070 Ti 중고 시세 얼마야? · 맥북에어 M1 중고 시세" — used phone / Mac / laptop / GPU / CPU / RAM / SSD price and maker trade-in vs buyback vs /used listings | `kind`, `model`, `grade`, `storage_gb`, `battery_health_pct`, `unlocked`, `year_used`, `new_interest`, `query`, `limit` | 100 items · 1,412 listings · 4 sources (Apple trade-in, buyback shops, /used, new confirmed price) · iPhone 15 Pro 128GB grade B buyback 500,000 KRW · best buyback 710,000 (512GB A) · Apple trade-in 650,000 (2026-12-28) |
| 17 | `check_vehicle_cost_kr` | "겨울 타이어 17인치 4짝 얼마야? · 타이어 19인치 4짝 교체 비용 · 블랙박스 20만원 이하 추천 · 블랙박스 주차 녹화 24시간 배터리 몇 Wh 필요해?" — tire set-of-4 replacement cost, tread/DOT verdict, dashcam picks and LFP parking battery | `mode`, `wheel_inch`, `tire_class`, `season`, `tread_mm`, `dot_year`, `annual_km`, `quote_krw`, `channels`, `budget_krw`, `install_shop`, `parking_hours`, `dashcam_w`, `park_hours`, `limit`, `query` | 15–20 inch × 4 classes × season × 4 purchase channels · 17-inch domestic standard winter set of 4 → 472,500–875,000 KRW (mid 673,750, 225/55R17) · dashcams 29 · LFP batteries 7 · 5-year insurance discount (2026-12-28) |
| 18 | `estimate_solo_setup_budget_kr` | "2027 신학기 자취방 첫 달에 얼마 필요해? · 풀옵션 원룸 입학 준비 뭐 사야 해? · 원룸 중개보수 얼마야?" — solo / college move-in first-month budget by room option and season | `room_option` (`full`/`half`/`none`), `residence` (`studio`/`officetel`/`dorm`/`share`), `season`, `budget_krw`, `already_have`, `deposit_krw`, `monthly_rent_krw`, `maintenance_krw`, `internet_speed`, `age_2030`, `query`, `limit` | 25 items (14 Jigumbuy priced + 11 Coupang-only) · 3 tiers (30/70/100만) · full-option studio winter (19 items, 8 priced) → 가성비 572,030 · 표준 1,670,610 · 풀옵션 2,584,540 KRW · internet 500M install 36,300 + 33,000/month · brokerage cap (2026-12-28) |
| 19 | `recommend_robot_vacuum_kr` | "문턱 4cm인데 로봇청소기 뭐가 좋아? · 소파 아래 9.5cm 들어가는 로봇청소기 · 예산 100만원 직배수 안 되는 집 · 반려견·카펫 있는 집 로봇청소기" — robot vacuum by threshold, furniture gap, budget, plumbing, carpet and pet | `threshold_cm`, `threshold_type`, `furniture_gap_mm`, `budget_krw`, `plumbing`, `carpet`, `pet`, `house_pyeong`, `limit`, `query` | 33 models with confirmed prices · body height · single/double threshold · dock · 12-model annual upkeep · threshold 4 cm (single) → 3 matches, #1 드리미 아쿠아10 울트라 롤러 658,620 KRW (97.5 mm, 4.2/8 cm) (2026-12-28) |
| 20 | `compare_coffee_machine_tco_kr` | "캡슐커피머신이 나아 전자동이 나아? · 하루 2잔 3년 커피머신 총비용 · 캡슐 720원 vs 원두 359원 · 드롱기 마그니피카 에보 3년이면?" — capsule vs automatic coffee machine per-cup cost, payback and 3–5 year TCO | `capsule_machine`, `auto_machine`, `capsule_price_krw`, `bean_price_per_kg`, `bean_g_per_cup`, `cups_per_day`, `years`, `watt`, `hours_per_day`, `kwh_rate_krw`, `query` | 42 models · 4 capsule presets (nespresso original 720 · vertuo 1,000 · dolce gusto 560 · illy 892 KRW) · 2 cups/day × 3 yr: capsule 1,738,683 vs bean 1,155,823 KRW · 361 KRW/cup gap · payback 576 cups / 288 days (2026-12-28) |
| 21 | `recommend_massage_chair_kr` | "예산 300만원 온열 안마의자 추천 · 안마의자 렌탈 60개월 vs 일시불 어느 게 싸? · 무게 70kg 이하 롤러 안마의자 · 부모님 안마의자 선물" — massage chair by budget, weight, heat, rollers and rental vs buy | `budget_krw`, `ownership`, `months` (36/48/60/72), `user`, `focus`, `max_weight_kg`, `heat_required`, `roller_required`, `min_courses`, `brand`, `limit`, `query` | 63 models (specs for 12 PDP models) · 6 rental models · ≤3,000,000 KRW with heat → 3 matches, #1 웰모아 링크 LK-5000 1,250,000 KRW (48 kg) · all 6 rental models cost more than buying at 60 months (팔콘i rental 3,240,000 vs 1,990,000) (2026-12-28) |
| 22 | `check_energy_efficiency_grade_kr` | "냉장고 RM70F90R2ZD 전기요금 얼마야? · TV 1등급과 5등급 10년 차이 · 에어컨 AR60F09D11WN 효율등급 · 월 350kWh면 이 냉장고 요금 얼마" — Korea Energy Agency energy-efficiency grade, annual / 10-year energy cost, 1st-vs-5th grade gap, KEPCO 2026 Q4 bill | `model`, `product_type`, `years` (default 10), `monthly_kwh`, `month`, `compare_with`, `limit`, `query` | **77,303 rows** (Korea Energy Agency 15083315: 45 items 198,444 rows → core 22 items) · inline 599 models (521 + 78) + R2 full pointer · RM70F90R2ZD 전기냉장고 **2등급 · 101,000 KRW/yr · 1,010,000 KRW/10 yr** · 지금사 1,562,370 KRW (2026-12-27) (2026-12-28) |
| 23 | `check_refund_repair_rights_kr` | "노트북 구입 8일 불량 교환 될까? · TV 단순변심 7일 환불 · 냉장고 수리 2번 반복 하자 · 에어컨 배송 중 파손" — Korean consumer dispute standards, refund / exchange / repair rights and straight-line depreciation refund | `query`, `product_type`, `days_since_purchase`, `price_krw`, `repaired_count`, `years_used`, `content_life_years`, `in_warranty`, `issue`, `limit` | **2,107 rows** (Korea Consumer Agency 15169144 725 · 15144809 1,332 · 15145204 50) · inline standards 78 · answers 248 · FAQ 50 · TV · 5 days · change of mind → 청약철회_단순변심 (전자상거래법 제17조 · standard answer #1) · flow 5 rows · depreciation = min(price, remaining + 10%) (2026-12-28) |
| 24 | `find_daiso_item_kr` | "다이소 어성초 토너 가격 얼마야? · 다이소 품번 1041403 · 다이소 키친타월 개당 단가 · 다이소 5,000원 토너" — Daiso Korea 9,900-item snapshot price, price per 100ml/100g/each, live sitemap status and online alternative | `pd_no` (5–9 digits), `query`, `category` (63), `max_price_krw`, `sort` (`unit_price`/`price`/`price_asc`/`rating`/`reviews`), `limit` (1–5), `with_online` | **9,900 items** (2026-12-28 snapshot) · inline Daiso beauty 1,804 + R2 FULL 8,096 · Daiso sitemap 17,298 URLs → match 8,841 · unconfirmed 1,059 (likely discontinued) · 어성초 토너 → 채비공간 어성초 추출물 비건 토너 150 ml **5,000 KRW · 3,333 KRW/100ml** · 키친타월 1,000 KRW (7 KRW/each) · NOT official Daiso price/stock (2026-12-28) |
| 25 | `compare_beauty_unit_price_kr` | "에스트라 아토베리어365 크림 80ml 25,300원 싼 건가? · 뷰티 100ml당 단가 · 다이소 VT PDRN 토너보다 싼 대안 · 선크림 듀프" — beauty catalog 21,369-item snapshot (**not live OliveYoung prices**): price per 100ml/100g/each, cheaper dupes, your-price percentile verdict | `query`, `category` (`skincare`/`makeup`/`hair-body`/`fragrance`/`beauty`/`all`), `concern` (보습·진정·미백·주름·자외선·각질·트러블), `volume_ml`, `volume_g`, `price_krw`, `sort` (`unit_price`/`price`/`price_asc`/`price_desc`/`relevance`), `dupe_of`, `limit` (1–5) | **21,369 items** (2026-12-28 snapshot) · inline summary index (OliveYoung observed 198 + popular brand/form/concern) + R2 FULL 21,369 · OliveYoung 403 challenge / robots Disallow → 0 collected · 에스트라 아토베리어365 크림 80ml 25,300 KRW → **31,625 KRW/100ml** · skincare median 24,930 → 중상위 · 상위 44% (n 3,079) · dupe 아모레퍼시픽 에스트라 2세대 아토베리어 365 크림 80ml 16,740 KRW (−34%) · VT PDRN 광채 토너 200 ml → VT 시카 카밍 토너 300 ml (−33%) (2026-12-28) |
| 26 | `check_pokemon_type_and_tcg_kr` | "포켓몬 카드 상성표 · 리자몽 약점 뭐야? · 피카츄 타입 상성 · 한카리아스 4배 약점 · 불꽃이 뭘 2배로 때려? · 메가루카리오Z ex 약점" — Pokémon main-series 18-type defense matchups (4×/2×/0.5×/0.25×/0×) + STAB offense for 1,025 Korean species, and M7 「파동시커」 78 official TCG card facts (printed weakness ×2 / resistance −30 per card — no global 18-type TCG chart) | `pokemon`, `types` (1–2), `attacker_type`, `defender_type`, `card_name`, `mode` (`auto`/`defense`/`offense`/`pokemon`/`card`), `limit` (1–5), `query` | **1,025 species** (526 dual-type) 2026-12-28 · M7 「파동시커」 78 cards · 한카리아스(드래곤·땅) → 얼음 **4×** · 드래곤·페어리 2× · 독·바위·불꽃 0.5× · 전기 0× · TCG uses printed per-card values · unofficial notice (`비공식 안내 · 포켓몬코리아·닌텐도와 제휴 관계 없음`) · 11px notice · CTA `placement=ai-pokemon-type` (2026-12-28) |
| 27 | `find_pokemon_tcg_product_kr` | "파동시커 정가 얼마? · 30th CELEBRATION 1박스 가격 · 포켓몬 카드 151 정가 · 스톰에메랄다 발매일·구성 · 카드 실드(슬리브) 몇 장 들어 있어? · 플레이매트·덱 케이스 뭐 있어? · 스타터 세트 알려줘" — Pokémon Korea official product catalog: release date, list price, per-pack / per-card unit price, contents, accessories | `query`, `kind` (`expansion`/`deck`/`special`/`all`), `series`, `accessory` (`sleeves`/`playmat`/`deck_case`/`binder`/`card_set`/`box`/`collection`/`other`), `max_price_krw`, `sort`, `with_buy`, `limit` (1–5) | **696 products** = expansion 129 · deck 84 · special 483 (2026-12-28) · 「파동시커」 2026-12-23 · 1,500 KRW/pack (5 cards) · 45,000 KRW/box (30 packs) · 300 KRW/card · third-party market snapshot 2026-12-27 (not live Coupang) · unofficial notice · 11px notice · CTA `placement=ai-pokemon-product` (2026-12-28) |
| 28 | `check_chiikawa_goods_kr` | "치이카와 굿즈 가격 · 치이카와 신상품 발매일 · 먼작귀 캐릭터별 상품 · 대원샵 구매 가능한 치이카와" — Chiikawa (먼작귀) official shop 2026-12-28 snapshot: characters 17, series 24, products 10,658 (collection 5,255 · tag 5,004) list price / release date, availability, Daewon Shop 77 items | `query`, `character`, `series`, `product_id`, `status` (`available`/`upcoming`/`all`), `max_price_jpy`, `ship_ok`, `limit` (1–10) | **10,658 products** (2026-12-28 snapshot) · characters 17 · series 24 · price 99–26,400 JPY (median 1,100 JPY ≈ 9,064 KRW) · available 452 · unofficial notice (`비공식 안내 · 나가노/치이카와/대원미디어와 제휴 관계 없음`) · images/text not used · 11px notice · CTA `placement=ai-chiikawa` (2026-12-28) |
| 29 | `recommend_study_ergonomics_kr` | "2027 신학기 의자·책상·모니터암 조합 추천 · 키 175 몸무게 70 책상·의자 높이 · 27인치 모니터암 클램프 책상 두께 · 예산 150만원 공부방 세팅" — chair-fit anthropometric estimate (Size Korea 8th) → seat height / depth / width / load fit, monitor inch / weight / VESA / desk thickness (clamp) compatibility, 1–3 set combos by budget | `height_cm`, `weight_kg` (required), `budget_krw`, `monitor_inch`, `monitor_weight_kg`, `vesa` (`75x75`/`100x100`/`none`/`unknown`), `desk_thickness_mm`, `desk_depth_cm`, `student` (`elementary`/`middle_high`/`adult`), `limit` (1–5) | 지금사 확인가 2026-12-28 — chairs 52 · desks 75 · monitor arms 106 · chair-fit specs 55·76·107 · official specs 23 rows · 175 cm / 70 kg / 27 in / 1,500,000 KRW → target seat height **43.1 cm** · desk height 70.5 cm · #1 시디즈 GX + 제닉스 오비스 EL + 크로스오버 COZ113 **591,430 KRW · 95 pts** · 3 sets · CTA `placement=study-ergonomics` (2026-12-28) |

Rules shared by all 39 tools:

- The seven life calculators on `/mcp-life-lab` (#4–10: `calc_appliance_bundle_budget` · `compare_oled_burnin` · `recommend_camera_lens_drone` · `calc_pet_consumable_cost` · `calc_baby_stage_budget` · `check_travel_voltage_baggage` · `calc_daily_consumable_unit`) accept an optional free-text `query` (2–200 chars) and `limit` (auto-clamped 1–5); a bare question that matches the built-in Q&A returns `mode: "qa_only"` with the matched question and answer. The five calculators (#11–15) also accept an optional Korean `query` (e.g. "34평 거실 에어컨 몇 평형") and parse the appliance, area, price or move details from it; #11–13 take `limit` (1–5). The fourteen tools added in v1.7.0–v1.11.0 (#16–29) also accept an optional Korean `query` and return the citation envelope (`answer_ko` + `table_md` + `sources`). #24 `find_daiso_item_kr` also accepts `pd_no`, `category`, `max_price_krw`, `sort` (`unit_price`/`price`) and `with_online`; #25 `compare_beauty_unit_price_kr` also accepts `dupe_of`, `concern`, `category`, and `price_krw` + `volume_ml`/`volume_g` for the your-price percentile verdict (`your_price_verdict`). #26 `check_pokemon_type_and_tcg_kr` also accepts `pokemon`, `types`, `attacker_type`/`defender_type` or `card_name` and `mode`; #27 `find_pokemon_tcg_product_kr` also accepts `kind`, `series`, `accessory`, `max_price_krw` and `with_buy`; #28 `check_chiikawa_goods_kr` also accepts `character`, `series`, `product_id`, `status` and `ship_ok`; #29 `recommend_study_ergonomics_kr` requires `height_cm` + `weight_kg` and accepts `budget_krw`, `monitor_inch`, `monitor_weight_kg`, `vesa`, `desk_thickness_mm`, `desk_depth_cm` and `student`. Several earlier tools also take `query` and/or `limit` — see each `inputSchema`.
- The seven life calculators (#4–10) cap replies at ≤ 12,000 chars text / ≤ 28,000 B `structuredContent`; the five new calculators (#11–15) apply the same 12,000-char text cap (structuredContent stays small — the citation envelope is `answer_ko` + `table_md` + `sources`). JSON-RPC bodies over 16 KB return HTTP 413.
- Each tool exposes a Korean `title` in `annotations` (tool picker label); all 39 carry `readOnlyHint: true` (with `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`).
- Links point to jigumbuy.com (`/p/<slug>` when registered, `/search?q=` otherwise) — no external domains except the public-source citations of `check_energy_efficiency_grade_kr` (data.go.kr) and `check_refund_repair_rights_kr` (data.go.kr · law.go.kr), the Daiso public sitemap citations of `find_daiso_item_kr` (daisomall.co.kr sitemap.xml · robots.txt · product page) and the public catalog URLs cited by `compare_beauty_unit_price_kr` (cosme.com · oliveyoung.co.kr — catalog snapshot only; OliveYoung is not scraped), the Pokémon Korea official pages cited by `check_pokemon_type_and_tcg_kr` and `find_pokemon_tcg_product_kr` (pokemoncard.co.kr) and the Chiikawa Market / Daewon Shop public catalog JSON cited by `check_chiikawa_goods_kr` (chiikawamarket.jp · shop-api.e-ncp.com). Tool replies contain no `/go/` links except the single footer CTA `cta.url` of the eight tools above (`/go/csearch?q=…&placement=ai-energy|ai-rights|ai-daiso|ai-beauty|ai-pokemon-type|ai-pokemon-product|ai-chiikawa|study-ergonomics`); `answer_ko` and `table_md` contain no `/go/` links.

## AI-answer guides — 11 direct-answer pages (verified 2026-12-27 19:35 KST)

Eleven Korean question-first guides back the `/mcp-life` and `/mcp-life-lab` calculators. Every page and its `.md` mirror returned HTTP 200 on 2026-12-27 19:35 KST. Each page answers one shopper question with dated numbers, a comparison table, FAQ and jigumbuy.com links (no external citations required to answer).

| Guide page | Question it answers | `.md` mirror |
|---|---|---|
| <https://jigumbuy.com/guide/laptop-major-2027> | 2027 전공별 노트북 추천 — 전공 10개 × 예산 4티어 · RTX 5060/5070 · 학생할인 프로모 | `…/guide/laptop-major-2027.md` (30,706 B) |
| <https://jigumbuy.com/guide/tv-monitor-hdmi21-2027> | 2027 TV·모니터 HDMI 2.1 호환표 — PS5 4K 120Hz 가능 6종 vs 60Hz 함정 13종 · 맥북 USB-C PD 모니터 11종 | `…/tv-monitor-hdmi21-2027.md` (27,844 B) |
| <https://jigumbuy.com/guide/appliance-install-fee-2027> | 2027 가전 설치 추가금 비교 — LG·삼성 공식 단가 · 타공·배관·사다리차·폐가전 1599-0903 | `…/appliance-install-fee-2027.md` (22,698 B) |
| <https://jigumbuy.com/guide/power-mount-mesh-calc-2027> | 2027 파워뱅크 Wh 계산 · 모니터암 하중/VESA · 메시 공유기 노드 수 | `…/power-mount-mesh-calc-2027.md` (19,713 B) |
| <https://jigumbuy.com/guide/oled-tv-burnin-2027> | 2027 OLED TV·모니터 번인 보증 비교 — LG·삼성 TV 16종 · 게이밍 모니터 16종 | `…/oled-tv-burnin-2027.md` (19,082 B) |
| <https://jigumbuy.com/guide/appliance-bundle-2027> | 2027 원룸·투룸·신혼·34평 가전 패키지 예산 — 12개 프리셋 · 설치비 포함 | `…/appliance-bundle-2027.md` (23,773 B) |
| <https://jigumbuy.com/guide/camera-lens-drone-2027> | 2027 카메라·렌즈 마운트·드론 규정 — 바디 16종 · 풀세트 15개 · 250g 규정 | `…/camera-lens-drone-2027.md` (22,854 B) |
| <https://jigumbuy.com/guide/pet-cost-calculator-2027> | 2027 반려동물 월 유지비 — RER 공식 · 사료 100g당 · 모래·패드 최저가 | `…/pet-cost-calculator-2027.md` (19,468 B) |
| <https://jigumbuy.com/guide/baby-stage-budget-2027> | 2027 육아 월 예산 — 0~36개월 6구간 기저귀·분유·카시트·유모차 | `…/baby-stage-budget-2027.md` (21,928 B) |
| <https://jigumbuy.com/guide/travel-voltage-battery-2027> | 2027 해외여행 전압·플러그·보조배터리 160Wh 규정 18개국 | `…/travel-voltage-battery-2027.md` (23,088 B) |
| <https://jigumbuy.com/guide/daily-unit-price-2027> | 2027 생필품 단위당 가격 — 세제·화장지·물티슈·캡슐·생수 비교 | `…/daily-unit-price-2027.md` (21,159 B) |

`.md` mirror URLs are the guide URL plus `.md` (e.g. <https://jigumbuy.com/guide/oled-tv-burnin-2027.md>, `content-type: text/markdown`). Naver AI Briefing citation (2026-12-27 KST): a live Naver search for `SSD 가격 그래프` answered with jigumbuy.com's 90-day observed SSD numbers (144,000–301,500 KRW, today 212,500 KRW, +47.6% vs the 90-day low) and a `지금사` source chip — <https://jigumbuy.com/ssd>.

## Ask the life servers like this — 39 verified questions (2026-12-27 · 2026-12-28 KST)

One live `tools/call` per life tool: rows 1–20 on **2026-12-27 19:33–19:35 KST**, rows 21–25 (the five calculators of `jigumbuy-life-lab` v1.6.0, 334차 deploy 2026-12-28 11:02 KST) on **2026-12-28 11:24 KST**, rows 26–33 (the eight tools added in v1.7.0–v1.9.0: 336차 · 338차 · 340차) on **2026-12-28 15:04–15:08 KST**, rows 34–35 (the two tools added in v1.10.0: 341차 deploy 2026-12-28 15:35 KST) on **2026-12-28 15:50 KST**, and rows 36–39 (the four tools added in v1.11.0: 343차 deploy 2026-12-28 17:56 KST — Pokémon #51·#52 · Chiikawa #53 — and 345+346차 deploy 2026-12-28 19:08 KST — study ergonomics #54) on **2026-12-28 19:25 KST**. Live `tools/list` lists rows 1–9 and 12 on `https://jigumbuy.com/mcp-life` and rows 10, 11 and 13–39 on `https://jigumbuy.com/mcp-life-lab` — the tool names, arguments and answers are unchanged, and `tools/call` accepts all 39 names on either endpoint. Each row is the question a Korean shopper would type, the tool + arguments used, and the number the server returned with its snapshot date (2026-12-27 KST for rows 1–20; 2026-12-28 KST for rows 21–39). Prices move — the date is part of the answer.

| # | Question (as asked) | Tool + args | Measured answer (snapshot date in answer; rows 1–20 = 2026-12-27, rows 21–39 = 2026-12-28 KST) | Page |
|---|---|---|---|---|
| 1 | 로보락 S8 MaxV Ultra 1년 유지비 얼마? | `estimate_maintenance_cost` (`product_id: roborock-s8-maxv-ultra`, `years: 1`) | 1년 유지비 **159,148–276,448 KRW** (median assumption 198,249 KRW, 6 parts) · main brush 38,000–76,000 · side brush 12,000–24,000 · dust bag 41,848 | <https://jigumbuy.com/price-trend/robot-vacuum> |
| 2 | 쿠쿠 밥솥 수리 견적 8만 원, 새 제품 25만 원이면? | `repair_vs_replace` (`category: rice_cooker`, `brand: 쿠쿠`, `repair_quote_krw: 80000`, `new_device_price_krw: 250000`, `expected_new_life_years: 8`) | verdict **repair** — quote is 32% of the new price, break-even **30.7 months**; 신품 월비용 2,604 KRW | <https://jigumbuy.com/products/rice-cooker> |
| 3 | 삼성 비스포크 AI 정수기 60개월, 사는 게 나아 렌탈이 나아? | `compare_buy_vs_rental` (`category: water_purifier`, `model: RWP70F15ANB`, `months: 60`) | 방문관리: 렌탈 2,547,600 vs 구매 1,747,000 → **구매가 800,600 KRW 유리** (손익분기 43개월) · 자가관리: 렌탈 2,158,200 → 구매가 411,200 유리 (53개월) | <https://jigumbuy.com/search?q=RWP70F15ANB> |
| 4 | 안마의자 60개월 렌탈 vs 구매 TOP 3 | `list_rental_tco_top` (`category: massage_chair`, `months: 60`, `limit: 3`) | 1위 LG전자 MH20BR 월 50,500 · 렌탈 3,030,000 vs 구매 1,702,250 → **구매 1,327,750 KRW 유리** (34개월) · 2위 바디프랜드 BFK-6000 (+1,250,000) · 3위 코지마 CMC-A33 (+1,130,000) | <https://jigumbuy.com/p/lg-mh20br-massage-chair-51811799> |
| 5 | 2027년 에어컨 환급 받을 수 있어? | `check_appliance_rebate` (`item: air_conditioner`, `program_year: 2027`, `household_types: [none]`) | **2027년 전 국민 고효율 가전 환급 없음** — 2026-12-02 국회 최종 예산에서 2,800억 원 신설안 탈락 · 취약계층(한전 복지할인) 지원 155억 원 편성(공고 전) · 에어컨은 벽걸이 1등급 / 그 외 1~3등급 | <https://jigumbuy.com/products/air-conditioner> |
| 6 | 지금 신청 가능한 가전 환급 뭐야? | `list_active_rebates_kr` (`year: 2027`) | 2027년: 복지할인가구 고효율 가전 지원 155억 원 (한전 공고 전) · 소상공인 고효율기기 440억 원 · 에너지바우처 4,951억 원 · 저소득층 에너지효율개선 1,269억 원 · 전 국민 고효율 가전 환급은 최종 예산 미반영 | <https://jigumbuy.com/mcp> |
| 7 | 이번 달 세일 일정 알려줘 | `list_upcoming_sales_kr` (`within_days: 30`, `limit: 5`) | 30일 내 61건 중 5건: 2027 설날 2027-02-07 (D-42) · 롯데마트 제타 설 선물세트 D-1 (12-28~01-15) · 백화점 3사 설 선물세트 사전예약 D-1 (12-28~01-17) · SNKRS 코르테이즈 D-3 (12-30 10:00) · 11번가 십일절 D-5 (01-01~01-11) | <https://jigumbuy.com/price-trend/seasonal> |
| 8 | 갤럭시 S27 기다릴까, 지금 S26 살까? | `check_launch_wait_advice` (`topic_id: galaxy-s27`) | verdict **conditional** — S27 일정은 전부 루머(언팩 2027-01-20 예상 D-24, 신뢰도 35) · 현행 갤럭시 S26 256GB 최근 확인가 **1,186,100 KRW** (12-24, 판매처 15곳) · 90일 최저 1,049,000 KRW (12/5~18) | <https://jigumbuy.com/guide/galaxy-s27> |
| 9 | 핫팩 최저가 알려줘 | `search_store_catalog` (`query: 핫팩`, `limit: 3`) | 고바야시 큰 손난로 핫팩(50개) **70,900 KRW** · 해피데이 핫팩 보온대 150g(100개) 54,870 · 핫앤핫 혹한기용 군용 160g(50개) 38,600 — 국내 온라인 관측가(카드가·배송비 별도) | <https://jigumbuy.com/cam/guide/winter#cg50-winter-40> |
| 10 | 컴공 100~150만 원 노트북 뭐가 좋아? | `recommend_laptop_by_major` (`major: 컴공`, `budget_tier: t1_100_150`) | MSI 모던 A15 AI+ F3HMG-R5 (Ryzen AI 5 330) **948,990 KRW** — RAM 16GB(최대 32GB 교체) · SSD 512GB · 15.6형 FHD · FreeDOS · 이 구간에 CUDA·32GB 내장 노트북은 없음 | <https://jigumbuy.com/p/msi-a15-ai-f3hmg-r5-109598213> |
| 11 | PS5 4K 120Hz 되는 30평 거실 TV 추천 | `recommend_tv_monitor_compat` (`kind: tv`, `ps5_120hz: true`, `room_pyeong: 30`) | 30평 → 34평형 · 30° 72.6인치(표준 75형) · PS5 4K 120Hz 가능 TV는 카탈로그 21종 중 **6종뿐**: 샤오미 TV S Mini LED 75 **1,587,360 KRW** · TCL 65C6K 1,099,000 · LG 65QNED86BKA 1,550,190 | <https://jigumbuy.com/p/xiaomi-s-mini-led-75-2025-75374897> |
| 12 | 식세기 싱크대 타공비 얼마 나와? | `estimate_appliance_install_fee` (`category: dishwasher`, `scenario: 싱크대 타공`) | 인조대리석·아크릴·목재 상판 타공 **0 KRW** (기본 설치 포함) · 천연대리석·엔지니어드스톤 **100,000 KRW** · 세라믹은 외부 업체(카운터탑 세라믹 110,000) · 삼성 상판 타공 30,000 | <https://jigumbuy.com/products/dishwasher> |
| 13 | 전기장판+미니냉장고 밤새(8시간) 파워뱅크 몇 Wh? | `calc_power_mount_mesh` (`kind: power_bank`, `appliance_ids: [electric_blanket, mini_fridge]`, `hours: 8`) | 전기장판 150W + 미니냉장고 40W = 190W → 190 × 8 ÷ 0.85 = **약 1,788Wh 필요** · 에코플로우 DELTA 3 Max 2048Wh **1,789,990 KRW** (실사용 약 9.2시간) · AC 연속 300W 이상 | <https://jigumbuy.com/products/charger> |
| 14 | 신혼 24평 1,000만 원 가전 패키지 짜 줘 | `calc_appliance_bundle_budget` (`query: 신혼 24평 1,000만 원 가전 패키지 짜 줘`) | preset **newlywed_1000** · 8종(905L 4도어 냉장고 · 김치톡톡 217L · 24kg 드럼 · 20kg 건조기 · 65형 Neo QLED · 무풍 2in1 에어컨 · 로보락 S10 MaxV Ultra · 쿠쿠 14인 빌트인) · **설치 포함 9,898,940 KRW** | <https://jigumbuy.com/guide/appliance-bundle-2027> |
| 15 | LG OLED TV 번인 보증 몇 년? | `compare_oled_burnin` (`kind: tv`, `brand: LG`, `query: LG OLED TV 번인 보증 몇 년?`) | LG TV 공식 **제품 1년 / 패널 2년**, 번인 전용 보증 문구 **null**(공식 페이지 없음) · 3년 번인 포함: 삼성 오디세이 OLED · ASUS ROG(2024+) · MSI · GIGABYTE · 알파스캔 | <https://jigumbuy.com/guide/oled-tv-burnin-2027> |
| 16 | 여행용 카메라 100만원 세트 뭐가 좋아? | `recommend_camera_lens_drone` (`query: 여행용 카메라 100만원 세트`) | **travel_100**: 캐논 EOS R50 + RF-S 18-45mm **949,030 KRW** + SanDisk Extreme PRO SD 128GB 411,800 = **1,360,830 KRW** · 375g · EVF · 4K30 | <https://jigumbuy.com/guide/camera-lens-drone-2027> |
| 17 | 4kg 중성화 고양이 하루 사료 몇 g? | `calc_pet_consumable_cost` (`query: 4kg 중성화 고양이 하루 사료 몇 g?`) | RER 198.0 kcal → DER 237.6 kcal/일 (계수 1.2) · 로얄캐닌 캣 인도어 27 **하루 63.5g · 월 1.90kg · 18,567 KRW** · 모래 월 5,960(우드펠렛) → 월 24,527 KRW | <https://jigumbuy.com/guide/pet-cost-calculator-2027> |
| 18 | 7kg 아기 기저귀 몇 단계? 하루 몇 장? | `calc_baby_stage_budget` (`query: 7kg 아기 기저귀 몇 단계? 하루 몇 장?`) | 4~6개월(m4_6) · 하기스 **3단계 6~10kg** · 하루 7~9회(평균 8) → **월 240매** · standard 449 KRW → 107,760 + 분유 general 132,000 = **월 239,760 KRW** | <https://jigumbuy.com/guide/baby-stage-budget-2027> |
| 19 | 일본 여행 돼지코 필요해? 20,000mAh 보조배터리 기내 돼? | `check_travel_voltage_baggage` (`country: japan`, `power_bank_mah: 20000`) | 일본 100V · 플러그 A/B (한국 플러그 불가) · 220V 전용 기기는 강압 변압기 필요 · 20,000mAh = **74Wh** → 100Wh 이하: 기내 반입 가능(전체 2개 안에서) · 승인 불필요 · 위탁 불가 | <https://jigumbuy.com/guide/travel-voltage-battery-2027> |
| 20 | 액체세제 100mL당 얼마면 싸? | `calc_daily_consumable_unit` (`query: 액체세제 100mL당 얼마면 싸?`) | 액체세탁세제 **314~370 KRW/100mL** (액츠 퍼펙트 2.7L 1개 8,490원 = 314원 최저 · 퍼실 컬러젤 10L 370원) · 1회 일반 142원 / 드럼 66원 | <https://jigumbuy.com/guide/daily-unit-price-2027> |
| 21 | 제습기 24시간 틀면 한 달 전기요금 얼마? | `estimate_electricity_cost_kr` (`appliance: dehumidifier`, `monthly_kwh_before: 250`, `month: 3`) | 2026 Q4 한전 저압·기타계절 기준 제습기(12~20L급) 266W × 24h × 30일 = 191.5kWh → 평소 250kWh 집 **월 60,110원 추가** (청구 104,990원 · 3구간↑) · 대표 7가전 표에 스탠드 에어컨 +68,970 · 전기히터 2,000W +164,570 | <https://jigumbuy.com/guide/dehumidifier-power-cost> |
| 22 | 34평 거실 에어컨 몇 평형? | `size_air_appliance_kr` (`kind: air_conditioner`, `pyeong: 34`, `room_type: living`) | 34평 거실(공급면적 1/2) = 17평 → 필요 **6.8kW · 17평형(23,203 BTU)**, 권장 7.2kW · 최저 900,000 KRW (평수표 12·15·18·20·24평) | <https://jigumbuy.com/guide/air-conditioner-choose> |
| 23 | 미국에서 900달러 노트북 직구하면 세금 얼마? | `check_overseas_direct_cost_kr` (`price: 900`, `currency: USD`, `shipping: 30`, `origin: us`, `category: laptop`) | 미국발 노트북 $900 + 배송 $30 → 전파법 대상이라 목록통관 $150 기준 · 관세 0% + 부가세 10% **124,478원** = 총세액 124,478원 · **도착가 1,369,264원** (과세환율 1,338.48원) | <https://jigumbuy.com/guide/laptop-price-position-check> |
| 24 | 24평 포장이사 + 입주청소 비용? | `estimate_move_in_cost_kr` (`size: pyeong20`, `move_type: full_pack`, `addons: {cleaning: true}`) | 기본 이사비 950,000~1,350,000 + 입주청소 24평 288,000~360,000 → **총 1,238,000~1,710,000원** (중간 1,474,000원) · 2026 공개 시세 기반 추정, 업체 견적 아님 | <https://jigumbuy.com/guide/appliance-install-fee-2027> |
| 25 | RTX 5060 Ti 16GB로 로컬 LLM 돌릴 수 있어? | `recommend_local_llm_setup_kr` (`model_name: qwen3-14b`, `existing_gpu: RTX 5060 Ti 16GB`) | RTX 5060 Ti 16GB(사용 15GB)에서 Qwen3 14B Q4_K_M(파일 9.3GB · 필요 11.3GB)는 **여유 작음(tight)** · Q8_0 17.8GB over · FP16 32.7GB over · 기기 확인가 1,260,660원 | <https://jigumbuy.com/tools/llm-mem> |
| 26 | 아이폰 15 프로 중고로 팔면 얼마 받아? | `estimate_used_tradein_value_kr` (`query: 아이폰 15 프로 중고 시세`) | 아이폰 15 프로 B등급 매입가 **500,000원**(봉이, 128G) · 최고 매입 **710,000원**(512G A등급) · 애플 보상 650,000원 → 매입업체가 가장 높음 (2026-12-28) | <https://jigumbuy.com/used> |
| 27 | 겨울 타이어 17인치 4짝 얼마야? | `check_vehicle_cost_kr` (`query: 겨울 타이어 17인치 4짝 얼마`) | 17인치 국산 표준 윈터 4본 **472,500~875,000원**(중간 673,750원, 225/55R17) · 구매처 4종 최저 330,000 / 최고 800,000원 | <https://jigumbuy.com/products/car-electronics> |
| 28 | 풀옵션 원룸 입학 준비 뭐 사야 해? | `estimate_solo_setup_budget_kr` (`query: 풀옵션 원룸 입학 준비`) | 풀옵션 원룸·겨울 19종(지금사 8종 가격) — 가성비 **572,030** · 표준 **1,670,610** · 풀옵션 **2,584,540원** · 인터넷 500M 설치 36,300원·월 33,000원 | <https://jigumbuy.com/guide/new-semester-2027> |
| 29 | 문턱 4cm인데 로봇청소기 뭐가 좋아? | `recommend_robot_vacuum_kr` (`query: 문턱 4cm 로봇청소기`) | 문턱 4cm(단일) 조건 **3개** — 1순위 드리미 아쿠아10 울트라 롤러 **658,620원**(본체 97.5mm·문턱 4.2/8cm) · 2순위 드리미 매트릭스10 울트라 729,000원 · 3순위 드리미 X60 Ultra 1,280,850원 | <https://jigumbuy.com/robot-vacuum> |
| 30 | 하루 2잔이면 캡슐 vs 원두 커피머신 3년 총비용? | `compare_coffee_machine_tco_kr` (`query: 하루 2잔 캡슐 vs 원두`) | 네스프레소 에센자 미니 C30 128,150원 + 캡슐 720원 = 3년 **1,738,683원** vs 필립스 EP2220/13 335,880원 + 원두 359원 = **1,155,823원** · 한 잔 차 361원 · 기기값 차 207,730원은 576잔(288일)에 회수 | <https://jigumbuy.com/products/coffee-machine> |
| 31 | 예산 300만원 온열 안마의자 추천 | `recommend_massage_chair_kr` (`query: 예산 300만원 온열 안마의자`) | 조건 맞는 **3개** — 1순위 웰모아 링크 LK-5000 **1,250,000원**(48kg·등·허리 온열) · LG 힐링미 MH81RR 2,670,850원 · LG 힐링미 아르테 MH21RR 2,706,290원 · 60개월 렌탈 6모델 모두 일시불이 더 쌈(팔콘i 렌탈 3,240,000 vs 구매 1,990,000) | <https://jigumbuy.com/products/massage-chair> |
| 32 | 냉장고 RM70F90R2ZD 전기요금 얼마야? | `check_energy_efficiency_grade_kr` (`model: RM70F90R2ZD`) | **2등급** · 연 **101,000원** · 10년 **1,010,000원** · 지금사 확인가 1,562,370원(2026-12-27) · 한국에너지공단 2026-04-06 (22품목 77,303행) | <https://jigumbuy.com/guide/electricity-progressive-tariff> |
| 33 | TV 단순변심 7일 환불 될까? | `check_refund_repair_rights_kr` (`query: TV 단순변심 7일`, `product_type: tv`, `days_since_purchase: 5`, `issue: refund`) | 전자상거래법 제17조 근거 **청약철회_단순변심**(표준답변 #1) · 하자 시 제품교환 또는 구입가 환급 · 표준답변 3건 참조 · 강제력 없는 권고 기준·사업자 약관 우선·1372 상담 | <https://www.law.go.kr/admRulInfoP.do?admRulSeq=2100000270136&chrClsCd=010201> |
| 34 | 다이소 어성초 토너 가격 얼마야? | `find_daiso_item_kr` (`query: 어성초 토너`, `limit: 3`) | 2026-12-28 다이소 스냅샷 9,900종 — 1위 채비공간 어성초 추출물 비건 토너 150 ml **5,000원 · 100ml당 3,333원** (품번 1041403 · 라이브 sitemap 존재) · 2위 에이솔루션 어성초 트러블 토너 패드 4매입 1,000원(개당 250원) · 검색 2건 · 다이소 공식가·재고 아님 | <https://jigumbuy.com/cam/guide/daiso> |
| 35 | 에스트라 아토베리어365 크림 80ml 25,300원 싼 건가? | `compare_beauty_unit_price_kr` (`query: 에스트라 아토베리어365 크림`, `price_krw: 25300`) | 2026-12-28 뷰티 스냅샷 21,369종(올리브영 공식가 아님) — 에스트라 아토베리어365 크림 80ml 어워즈 한정기획 **25,300원 → 100ml당 31,625원** · 스킨케어 중앙 24,930원 대비 **중상위 · 상위 44%** · 듀프 아모레퍼시픽 에스트라 2세대 아토베리어 365 크림 80ml 16,740원(−34%) | <https://jigumbuy.com/cam/guide/oliveyoung> |
| 36 | 한카리아스 4배 약점 뭐야? | `check_pokemon_type_and_tcg_kr` (`pokemon: 한카리아스`) | 2026-12-28 기준 한카리아스(드래곤·땅) 본가 방어: **얼음 4배** · 드래곤·페어리 2배 · 독·바위·불꽃 0.5배 · 전기 0배 · 공격 땅→독·바위·강철·불꽃 등 5개 2배·비행 0배 · TCG는 본가 18타입 전역 상성표가 아니라 카드마다 인쇄된 약점 ×2·저항력 −30(메가한카리아스Z ex 약점·저항력 없음) · 비공식 안내 | <https://pokemoncard.co.kr/card/play> |
| 37 | 파동시커 정가 얼마야? | `find_pokemon_tcg_product_kr` (`query: 파동시커`, `limit: 3`) | 2026-12-28 기준 MEGA 확장팩 「파동시커」: 발매일 **2026-12-23** · 공식 정가 **1,500원/팩(5장) · 45,000원/상자(30팩)** · 팩당 1,500원·**장당 300원** · 조건 일치 1건 · 제품 696종(확장팩 129·구축덱 84·특별제품 483) · 비공식 안내 | <https://pokemoncard.co.kr/card/1004> |
| 38 | 치이카와 굿즈 가격대 알려 줘 | `check_chiikawa_goods_kr` (`query: 치이카와`, `limit: 3`) | 2026-12-28 기준 치이카와 컬렉션 **5,255종**·태그 5,004종 · 정가 99~26,400엔(중앙 **1,100엔 ≈ 9,064원**) · 재고 452종 · 비공식 안내(나가노/치이카와/대원미디어와 제휴 관계 없음) | <https://jigumbuy.com/compare/chiikawa-market-vs-daewonshop> |
| 39 | 키 175·몸무게 70으로 27인치 모니터 150만원 공부방 세팅 추천 | `recommend_study_ergonomics_kr` (`height_cm: 175`, `weight_kg: 70`, `monitor_inch: 27`, `budget_krw: 1500000`) | 2026-12-28 기준 목표 좌판높이 **43.1cm**·좌판깊이 상한 46.4cm·책상높이 70.5cm · 1위 시디즈 GX + 제닉스 오비스 EL + 크로스오버 COZ113 **총 591,430원·95점** · 2위 604,530원·95점 · 3위 606,030원·80점 · 3세트 추천(예산 1,500,000원 이내) | <https://jigumbuy.com/compare/study-setup-under-100-vs-200> |

Copy-paste prompts for `/mcp-life-lab` (the life calculators and the newer v1.6.0–v1.11.0 tools):

- "지금사 `/mcp-life-lab`의 `calc_appliance_bundle_budget`으로 신혼 24평 1,000만 원 가전 패키지 짜 줘 — 설치비 포함 총액이랑 모델 링크 같이."
- "`check_travel_voltage_baggage`로 일본 전압·돼지코랑 20,000mAh 보조배터리 기내 규정 확인해 줘."
- "`compare_oled_burnin`으로 LG OLED TV 번인 보증이 공식적으로 몇 년인지 확인해 줘 — 공식 문구가 없으면 없다고 말해."
- "`calc_pet_consumable_cost`로 4kg 중성화 고양이 하루 사료량이랑 한 달 사료·모래 비용 알려줘."
- "`estimate_electricity_cost_kr`로 제습기 24시간 한 달 전기요금이 평소 250kWh 집에서 얼마나 더 나오는지 알려줘."
- "`size_air_appliance_kr`로 34평 거실 에어컨이 몇 평형·몇 kW 필요한지 계산해 줘."
- "`check_overseas_direct_cost_kr`로 미국 900달러 노트북 직구 관부가세랑 도착가 계산해 줘."
- "`estimate_move_in_cost_kr`로 24평 포장이사 + 입주청소 총비용 범위 알려줘."
- "`recommend_local_llm_setup_kr`로 RTX 5060 Ti 16GB에서 Qwen3 14B 돌릴 수 있는지 확인해 줘."
- "`check_energy_efficiency_grade_kr`로 냉장고 RM70F90R2ZD 효율등급과 10년 전기요금 알려줘 — 1등급 대비 5등급 차이도."
- "`check_refund_repair_rights_kr`로 TV 단순변심 7일 환불 기준과 정액감가상각 환급액 알려줘."
- "`recommend_robot_vacuum_kr`로 문턱 4cm 집에 들어가는 로봇청소기 찾아 줘."
- "`compare_coffee_machine_tco_kr`로 하루 2잔 캡슐 vs 원두 3년 총비용 비교해 줘."
- "`find_daiso_item_kr`로 다이소 어성초 토너 가격과 100ml당 단가 알려줘 — 온라인 최저가 비교도."
- "`compare_beauty_unit_price_kr`로 에스트라 아토베리어365 크림 80ml 25,300원이 싼 편인지랑 더 싼 대안 알려줘."
- "`check_pokemon_type_and_tcg_kr`로 한카리아스 4배 약점이랑 카드 TCG 상성 규칙 알려줘."
- "`find_pokemon_tcg_product_kr`로 파동시커 발매일·정가랑 팩당·장당 단가 알려줘."
- "`check_chiikawa_goods_kr`로 치이카와 굿즈 가격대랑 재고 있는 상품 알려줘."
- "`recommend_study_ergonomics_kr`로 키 175·몸무게 70·27인치 모니터·예산 150만원 책상·의자·모니터암 조합 추천해 줘."


## Ask it like this — verified answers (2026-12-25, KST)

The rows below are the live answers returned by `https://jigumbuy.com/mcp` on **2026-12-25 (KST)**. Each one is a question a Korean shopper would type, the number the server returned with its observation date, and the jigumbuy.com page to cite. Prices move — the date is part of the answer.

Re-checked on **2026-12-28 19:25 KST** (345+346차 · Registry 1.11.0 live): `/mcp` `initialize` → HTTP 200 (`jigumbuy-price` 1.4.0, protocol `2025-11-25`), `/mcp` `tools/list` → **10 tools** (`search` and `fetch` included; every one `readOnlyHint: true` with a Korean `title` and an `outputSchema`), `/mcp-ucp` `tools/list` → **4 tools**, `/mcp-life` `initialize` → HTTP 200 (`jigumbuy-life` 1.5.0) with `tools/list` → **10 tools**, `/mcp-life-lab` `initialize` → HTTP 200 (`jigumbuy-life-lab` 1.10.0) with `tools/list` → **29 tools** (53 tools across the four endpoints), and all 39 life tools return an affiliate notice (39/39 — 38 standard wording + 1 variant in `check_chiikawa_goods_kr`). Earlier, on 2026-12-27 19:30 KST: `search_products("RTX 5070", limit 3)` → 14 matching models, lowest **1,410,000 KRW** (이엠텍 지포스 RTX 5070 MIRACLE WHITE D7 12GB, observed 2026-12-21); today's lowest confirmed 1,420,970 KRW (COLORFUL RTX 5070 GAMING 12GB, 2026-12-27).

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
| 이번 주 그래픽카드 뭐 올랐어? | `list_price_changes` (당시 이름 `what_changed_since`; `since: 2026-12-18`, `category: gpu`) | 5 models moved ≥3%: MSI RTX 5080 Shadow 3X OC **3,200,000 → 4,188,860 KRW (+30.9%)** · GIGABYTE RTX 5070 GAMING OC **+17.6%** | <https://jigumbuy.com/p/msi-rtx-5080-3x-oc-d7-16gb-78842858> |

Copy-paste prompts:

- "지금사 MCP로 RTX 5070 오늘 최저가 알려줘 — 관측 시각이랑 페이지 링크도 같이."
- "DAVEN D7 Mesh 케이스에 RTX 5070 들어가는지 check_compatibility로 확인해 줘."
- "아이패드 A16 지금 사도 될까? 90일 최저·중위랑 비교해서 판단해 줘."

## “지금 사도 될까?” — question-first pages (verified 2026-12-26 08:16 KST)

Korean shoppers ask whether to buy now, and each page below answers that question with dated, measured numbers. Every number in the answer column was read from the live page on 2026-12-26 08:16 KST; the date printed in each answer is the page's own 기준일.

| Question (as a shopper asks) | Answer summary (measured on the live page) | URL |
|---|---|---|
| RTX 5070 지금 사도 될까? | 2026-12-26 KST 기준 RTX 5070 12GB **14개 모델** · 최근 확인 최저 **1,409,000 KRW** (배송 포함) · 오늘 확인가 최저 1,409,290 KRW (판매처 9곳, 4개 모델) · 중간값 1,421,195 KRW · 판단 규칙: 오늘 확인가가 90일 최저가와 3% 이내면 지금 구매 구간 | <https://jigumbuy.com/gpu/rtx-5070> |
| 그래픽카드 지금 사도 될까? · 그래픽카드 가격 그래프 | 2026-12-26 기준 그래픽카드 **133개 모델**(이날 38개) · 오늘 확인 최저 **715,150 KRW** (22개 모델) · 90일 최저 330,000 KRW(12-04) 대비 **+116.7%** · 7일 전(12-19)보다 +83.9% · 90일 범위 330,000~1,385,800 KRW의 하위 36.5% · 최근 확인 최저: RTX 5060 Ti 746,280 · RTX 5070 1,409,000 · RTX 5070 Ti 2,033,120 KRW | <https://jigumbuy.com/gpu> |
| SSD 지금 사도 될까? · SSD 1TB·2TB 가격 | 2026-12-25 기준 SSD **46개 모델** · 배송 포함 최저 **212,500 KRW** (15개 모델) · 1TB 212,500~427,950 KRW · 2TB 686,400~890,440 KRW · 90일 최저 144,000 KRW(10-21) 대비 **+47.6%** · 7일 전(12-18)보다 +14.7% | <https://jigumbuy.com/ssd> |
| DDR5 램 지금 사도 될까? · 램 가격 | 2026-12-26 기준 배송 포함 최저 **355,760 KRW** (KLEVV DDR5-5600 CL46 16GB) · 90일 최저 132,000 KRW(12-23) 대비 **+169.5%** · 7일 전(12-19)보다 +151.5% · DDR5 16GB 단품 기준 삼성 361,990 · SK하이닉스 385,020 KRW | <https://jigumbuy.com/ram> |
| 지금 사도 되는 제품? 90일 최저가인 거 | 2026-12-26 KST 기준 오늘 확인가가 90일 최저가와 3% 이내인 제품 **40개** (관측 7일 이상만) — 예: LG 울트라기어 OLED 32GX870A 1,585,950(90일 최저가와 동일) · 키오시아 EXCERIA PLUS G3 1TB 252,500 · 앱코 UD50C 루시드 128,000 KRW | <https://jigumbuy.com/best> |

## Official service centers — question → answer → URL (verified 2026-12-26 08:16 KST)

Every center entry is a value from the official API or brand-page response (address, phone, hours) — not a guess. Center data was collected from the official lookups of 2026-12-25. Korean only, like the prices.

| Question (as a shopper asks) | Answer summary (measured on the live page) | URL |
|---|---|---|
| 삼성전자서비스 서비스센터 어디야? 토요일도 열어? | 공식 서비스센터 **166곳** (지도 166곳) · 토요일 영업 164곳 · 주말케어 9곳 · ☎ 1588-3366 | <https://jigumbuy.com/tools/samsung-service> |
| LG전자서비스 센터 어디야? 주말에 열어? | 공식 서비스센터 **108곳** (지도 108곳) · 토요일 영업 107곳 (2·4째 토요일 휴무 안내 107곳) · ☎ 1544-7777 | <https://jigumbuy.com/tools/lg-service> |
| 애플 서비스센터(직영점·공인) 어디야? | Apple 직영점 · 공인 서비스센터 **80곳** (지도 28곳) · 지도·센터 정보 기준 2026-10-30 · 전국 모든 센터를 포함한 목록은 아님 | <https://jigumbuy.com/tools/apple-service> |
| HP·레노버·ASUS·Dell·MSI·레이저·로지텍 A/S 어디서 받아? | PC·주변기기 **7개 브랜드** · 공식 대표번호 6개 브랜드 · 공식 내방·택배 센터 **71곳** · 레이저는 온라인 RMA만 | <https://jigumbuy.com/tools/pc-brand-service> |

### Photo price search — verified 2026-12-28 19:25 KST

| Page | What it does | Live count |
|---|---|---|
| <https://jigumbuy.com/cam> | Photo or barcode (EAN-13) to online lowest price | **70,548 products** indexed (`GET /api/photo-search/config` → `index.vectors: 70548`, read at 2026-12-28 19:25 KST) · 대표색 `color.json` **70,431** · 바코드 `ean.json` **44,445** EAN-13 codes (live `POST /api/photo-search/ean {"code":"4580723060803"}` → HTTP 200 · `x-jigumbuy-ean: hit` · exact `cosme_4580723060803` 「일로아 컬러 샴푸 베이지 170ml」 at 2026-12-28 19:25 KST) |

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

**Life servers — `/mcp-life` (10 tools) + `/mcp-life-lab` (29 tools)**

```bash
claude mcp add --transport http jigumbuy-life https://jigumbuy.com/mcp-life
claude mcp add --transport http jigumbuy-life-lab https://jigumbuy.com/mcp-life-lab
```

```json
{
  "mcpServers": {
    "jigumbuy-life": {
      "url": "https://jigumbuy.com/mcp-life"
    },
    "jigumbuy-life-lab": {
      "url": "https://jigumbuy.com/mcp-life-lab"
    }
  }
}
```

In ChatGPT (Plugins → + → Add custom MCP server) or Claude (Customize → Connectors → Add custom connector) add two connectors — `https://jigumbuy.com/mcp-life` (name it `지금사 Life`) and `https://jigumbuy.com/mcp-life-lab` (name it `지금사 Life Lab`) — both with **No authentication**. The 39 life tools (10 + 29 = 39; 53 tools in total with `/mcp` 10 + `/mcp-ucp` 4) are listed in the `/mcp-life` + `/mcp-life-lab` section above.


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

No OAuth screen appears anywhere because there is nothing to authorize. The life servers use the same no-auth flow at `https://jigumbuy.com/mcp-life` and `https://jigumbuy.com/mcp-life-lab`.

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
- **Cited by Naver AI Briefing (2026-12-27 KST).** In a live Naver search for `SSD 가격 그래프`, the AI Briefing answer quoted jigumbuy.com's 90-day observed SSD prices (lowest 144,000–301,500 KRW, today 212,500 KRW, +47.6% above the 90-day low) with `지금사` attached as a source chip. Page: <https://jigumbuy.com/ssd>
- **3D showroom placeholders: 0 (2026-12-26 KST).** The 3D build showroom's part catalog has no placeholder GLB models left — 0 across every category (gpu, cooler, ram, ssd, psu, board, cpu, case).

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
- Life MCP server guides (10 + 29 tools): <https://jigumbuy.com/mcp-life> · <https://jigumbuy.com/mcp-life-lab>
- AI-answer guides (11): <https://jigumbuy.com/guide/laptop-major-2027> · <https://jigumbuy.com/guide/tv-monitor-hdmi21-2027> · <https://jigumbuy.com/guide/appliance-install-fee-2027> · <https://jigumbuy.com/guide/power-mount-mesh-calc-2027> · <https://jigumbuy.com/guide/oled-tv-burnin-2027> · <https://jigumbuy.com/guide/appliance-bundle-2027> · <https://jigumbuy.com/guide/camera-lens-drone-2027> · <https://jigumbuy.com/guide/pet-cost-calculator-2027> · <https://jigumbuy.com/guide/baby-stage-budget-2027> · <https://jigumbuy.com/guide/travel-voltage-battery-2027> · <https://jigumbuy.com/guide/daily-unit-price-2027>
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

- 인증·키 없이 읽기 전용, 스트림형 HTTP, MCP `2025-11-25` · 서버 3개: `jigumbuy-price` v1.4.0 (`https://jigumbuy.com/mcp`, 10도구) · `jigumbuy-life` v1.5.0 (`https://jigumbuy.com/mcp-life`, **10도구**) · `jigumbuy-life-lab` v1.10.0 (`https://jigumbuy.com/mcp-life-lab`, **29도구** · Official MCP Registry `com.jigumbuy/life-lab` 1.11.0) · UCP 별칭 4도구는 `https://jigumbuy.com/mcp-ucp` — 합계 **53도구** (`/mcp` 10 + `/mcp-ucp` 4 + `/mcp-life` 10 + `/mcp-life-lab` 29)
- **`/mcp` 도구 10개** (`tools/list` 2026-12-28 KST): `search_products`(검색) · `get_product`(정확한 제품 확인가, 최대 10개) · `compare_products`(2~5개 비교·비교 카드) · `get_price_history`(90일 이력) · `list_price_changes`(기간 변동) · `recommend_3d_build`(예산별 3D 조립 견적) · `check_compatibility`(부품 호환성) · `check_buy_timing`(지금 살까? 구매 타이밍 판정) · `search`(비교 가이드·근거 자료 검색 → 결과 id) · `fetch`(그 id의 원문 주소·본문·확인가)
- **`/mcp-ucp` UCP 별칭 4개** (같은 데이터의 UCP 2026-08-25 바인딩): `search_catalog` · `lookup_catalog` · `get_product`(UCP형) · `ask_business`
- **`/mcp-life` 10도구** (`tools/list` 2026-12-28 KST · `jigumbuy-life` v1.5.0): 가전·쇼핑 9개(`estimate_maintenance_cost`, `repair_vs_replace`, `compare_buy_vs_rental`, `list_rental_tco_top`, `check_appliance_rebate`, `list_active_rebates_kr`, `list_upcoming_sales_kr`, `check_launch_wait_advice`, `search_store_catalog`) + 설치 추가금 1개(`estimate_appliance_install_fee`)
- **`/mcp-life-lab` 29도구** (`tools/list` 2026-12-28 19:25 KST · `jigumbuy-life-lab` v1.10.0 · Registry 1.11.0): 고단가 3개(`recommend_laptop_by_major`, `recommend_tv_monitor_compat`, `calc_power_mount_mesh`) + 라이프 7개(`calc_appliance_bundle_budget`, `compare_oled_burnin`, `recommend_camera_lens_drone`, `calc_pet_consumable_cost`, `calc_baby_stage_budget`, `check_travel_voltage_baggage`, `calc_daily_consumable_unit`) + 계산기 5개(`estimate_electricity_cost_kr`, `size_air_appliance_kr`, `recommend_local_llm_setup_kr`, `check_overseas_direct_cost_kr`, `estimate_move_in_cost_kr`) + 추가 8개(`estimate_used_tradein_value_kr`, `check_vehicle_cost_kr`, `estimate_solo_setup_budget_kr`, `recommend_robot_vacuum_kr`, `compare_coffee_machine_tco_kr`, `recommend_massage_chair_kr`, `check_energy_efficiency_grade_kr`, `check_refund_repair_rights_kr`) + 최신 2개(`find_daiso_item_kr`, `compare_beauty_unit_price_kr`) + 신규 4개(`check_pokemon_type_and_tcg_kr`, `find_pokemon_tcg_product_kr`, `check_chiikawa_goods_kr`, `recommend_study_ergonomics_kr`). 핵심 신규 4개: `check_energy_efficiency_grade_kr`는 한국에너지공단 신고 45품목 198,444행 중 핵심 22품목 **77,303행**(인라인 599모델 + R2 전체본 포인터)으로 효율등급·연간/10년 전기요금·1등급 vs 5등급 차이를, `check_refund_repair_rights_kr`는 한국소비자원 원본 **2,107행**(725+1,332+50 · 인라인 기준 78행·표준답변 248건·FAQ 50건)으로 청약철회·교환·환불·수리 기준과 정액감가상각 환급액을, `find_daiso_item_kr`는 다이소 **9,900종 스냅샷**(2026-12-28 · 인라인 다이소 뷰티 1,804 + R2 전체본 8,096 · 다이소몰 sitemap 17,298 URL 대조 일치 8,841·미확인 1,059)으로 품번·상품명 가격과 100ml/100g/개당 단가를, `compare_beauty_unit_price_kr`는 뷰티 **21,369종 스냅샷**(2026-12-28 · **올리브영 공식가 아님** · 인라인 대표 요약 인덱스 + R2 전체본 검색)으로 100ml/100g/개당 단가·더 싼 대안(듀프)·내 가격 분위 판정을 돌려줍니다. 신규 4개(Registry 1.11.0): `check_pokemon_type_and_tcg_kr`는 한국어 포켓몬 **1,025종**의 본가 18타입 방어 상성(4배~0배)과 MEGA 확장팩 「파동시커」(M7) 카드 **78장**의 공식 인쇄값(약점 ×2·저항력 −30, 카드별)을 돌려주며 TCG에는 전역 18타입 상성표가 없음을 안내하고, `find_pokemon_tcg_product_kr`는 포켓몬코리아 공식 제품 **696종**(확장팩 129·구축덱 84·특별제품 483, 2026-12-28)의 발매일·정가·팩당/장당 단가·구성물을, `check_chiikawa_goods_kr`는 치이카와 공식몰 **10,658종**(캐릭터 17·시리즈 24, 2026-12-28 · 대원샵 77종)의 정가·발매일·재고를, `recommend_study_ergonomics_kr`는 신장·체중 chair-fit 추정으로 의자 52·책상 75·모니터암 106종(확인가 2026-12-28)에서 1~3세트 조합을 추천합니다. 포켓몬·치이카와 도구는 `비공식 안내 · 포켓몬코리아·닌텐도와 제휴 관계 없음` / `비공식 안내 · 나가노/치이카와/대원미디어와 제휴 관계 없음`과 11px 제휴 고지를 포함합니다. 두 엔드포인트 39도구 모두 응답 본문 끝 1줄에 제휴 고지(표준 문구 38도구 + `check_chiikawa_goods_kr` 변형 문구 1도구)를 표시하고 `structuredContent.affiliate_notice`에도 같은 문구를 담습니다(39/39 · 346차 · Registry 1.11.0, 2026-12-28 19:25 KST 재확인). 도구 응답의 `answer_ko`·`table_md`에 `/go/` 링크 0건(위 8도구는 꼬리 CTA `cta.url`에만 `/go/csearch?...placement=ai-energy|ai-rights|ai-daiso|ai-beauty|ai-pokemon-type|ai-pokemon-product|ai-chiikawa|study-ergonomics`) · 서버는 무상태(세션·쿠키 저장 없음) · 가격·추천·판정은 유료 배치와 무관합니다. 영문 본문 “/mcp-life (10 tools) + /mcp-life-lab (29 tools)” 표와 “Ask the life servers like this — 39 verified questions” 표(2026-12-27 KST 20문항 + 2026-12-28 KST 19문항) 참고.
- **AI 직답 가이드 11장**(2026-12-27 KST 라이브, 각 `.md` 미러 포함): 전공별 노트북 `/guide/laptop-major-2027` · TV·모니터 HDMI 2.1 `/guide/tv-monitor-hdmi21-2027` · 가전 설치 추가금 `/guide/appliance-install-fee-2027` · 파워뱅크·모니터암·메시 `/guide/power-mount-mesh-calc-2027` · OLED 번인 보증 `/guide/oled-tv-burnin-2027` · 가전 패키지 예산 `/guide/appliance-bundle-2027` · 카메라·렌즈·드론 `/guide/camera-lens-drone-2027` · 반려동물 유지비 `/guide/pet-cost-calculator-2027` · 육아 월 예산 `/guide/baby-stage-budget-2027` · 여행 전압·보조배터리 `/guide/travel-voltage-battery-2027` · 생필품 단가 `/guide/daily-unit-price-2027`
- 모든 가격은 **관측 날짜가 붙은 확인가**이고, 관측이 없는 날은 비워 둡니다(보간 없음). 확인하지 못한 호환성 항목은 `not_checked`로 따로 표시합니다.
- **붙이는 방법**: ChatGPT는 Plugins → + → Add custom MCP server에 `https://jigumbuy.com/mcp`(인증 없음) · Claude는 Customize → Connectors → Add → Add custom connector에 같은 URL · Perplexity는 Plugins → Add custom → Import plugin or skill from GitHub에 `https://github.com/suhany558-cmd/jigumbuy1`(이 저장소의 `plugin.json`+`mcp.json`, Pro/Max에서 Connect).
- **질문 → 실측 숫자 → 지금사 URL 표**: 영문 본문 “Ask it like this — verified answers”(2026-12-25 KST 라이브 응답 11문항)와 “Ask the life servers like this — 39 verified questions”(2026-12-27 KST 라이브 응답 20문항 + 2026-12-28 KST 19문항)에 있습니다.
- 지금사는 판매자가 아니며, 결제·배송·반품의 당사자가 아닙니다. 답변에 쓸 때는 출처(지금사)와 관측일을 함께 표시해 주세요.
- 공식 MCP 레지스트리 등재명: `com.jigumbuy/price` 1.4.0 · `com.jigumbuy/life` 1.5.0 · `com.jigumbuy/life-lab` 1.11.0 · Glama 커넥터: <https://glama.ai/mcp/connectors/com.jigumbuy/price> · 30일 업타임 100%(contextdog 328/328, 2026-12-26 06:29 KST 확인): <https://contextdog.com/s/com.jigumbuy/price>
- 공식 서비스센터 무료 페이지(2026-12-26 라이브 확인): 삼성전자서비스 166곳 · LG전자서비스 108곳 · PC·주변기기 7개 브랜드(HP·레노버·ASUS·Dell·MSI·레이저·로지텍) · 애플 80곳
- 사진 가격검색(<https://jigumbuy.com/cam>): **70,548종** 색인(대표색 70,431 · 바코드 EAN **44,445** / 2026-12-28 KST 기준) · 바코드(EAN) 조회 API · 라이브 `POST /api/photo-search/ean` EAN `4580723060803` → `cosme_4580723060803` exact hit
- 네이버 AI 브리핑 인용(2026-12-27 KST): 'SSD 가격 그래프' 질의 답변이 지금사 `/ssd`의 90일 관측 수치를 출처 칩 `지금사`와 함께 인용
- 3D 쇼룸 placeholder 0: 비GPU 부품 placeholder GLB 전 카테고리 0개(2026-12-26 KST)
- **'지금 사도 될까?' 질문형 페이지**(2026-12-26 08:16 KST 라이브 확인): RTX 5070 `/gpu/rtx-5070` · 그래픽카드 `/gpu` · SSD `/ssd` · DDR5 램 `/ram` · 90일 최저가 목록 `/best` — 각 페이지가 질문·실측 숫자·판단 규칙에 답하고, 영문 본문의 질문 → 답 요약 → URL 표에 정리했습니다.

## License

MIT — see [LICENSE](LICENSE). The licence covers this documentation repository only; the jigumbuy.com service and its source are separate.
