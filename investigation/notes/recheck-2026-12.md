# Monthly re-check, December 2026 (run 1 Dec 2026)

Scope: the monthly scheduled check of all 12 cases. For each case we resolved the main plant record, re-ran the ownership trace, and searched trade rows for the quoted plant name from the previous check date (5 Nov 2026). Sayari date filters are not reliable (they were ignored in Nov 2026), so rows were judged by their own dates. The three watch plants (cases 2, 3, 5) were also checked against their `watch_for` lists.

**Result: changes found, none on ownership.**
- Ownership: no new or changed owner at any plant. The Gotion Illinois record (Manteno) still lists no owners in Sayari.
- Three Sayari IDs (BTR Indonesia `2omCekb1…`, Gotion Illinois `TeFCWTgd…`, Syrah Technologies LLC `NvC-a4Bg…`) still fail to open. All three are already mapped to replacement records in `investigation/recheck_additions.json` (`retired_ids`); the replacements opened or resolved by name search, so no new mapping is needed.
- Trade: 7 more rows for the Indonesian BTR plant (latest 28 Oct 2026, to FNS Inc, a US freight forwarder, HS 3801.10) and 1 more cell row for EVE Energy Malaysia (22 Oct 2026, to Briggs & Stratton, HS 8507.90). No exports from Tangier, no first-ever exports at any watch plant, no nickel rows.
- News: one new item on Case 2. The Asian Infrastructure Investment Bank (AIIB) lists a proposed US$65.15 million loan to BTR's Moroccan anode company, guaranteed by BTR New Material Group (project summary dated 26 Oct 2026; approval planned for Q4 2026, per press reports of that document).
- Not checked: the oversized shareholder lists for four plants were read from saved result files (first 50 holders only).

## Summary table

| case | plant | what was checked | result | details |
|---|---|---|---|---|
| case-1 | PT Indonesia BTR New Energy Material | ID, owners, US trade | CHANGED | Old ID 2omCekb1… still errors (m2612-01). A name search returns ekoH1fr8… (same IMIP and Kendal addresses, LEI) plus a second, sparse record sr5iobhj… (Jakarta Barat, 2025 deed number only, no trade) (m2612-12). Owners: 0 in Sayari (m2612-15), so the 60% BTR / 40% Stellar Investment card (BTR exchange filings) stands. US trade: 75 rows in total, up from 68 on 5 Nov (m2612-25). New to us: 112 packages of carbon anode material, HS 3801.10, arriving 28 Oct 2026, receiver FNS Inc (freight forwarder, so the end buyer is not shown). Other recent rows already known: 3 rows to FNS, Inc. on 16 Oct 2026 (HS 3801.10 and 3801.90), LG Energy Solution Michigan 19 Sep 2026, Tesla 21 Jan 2026. |
| case-2 | BTR Mediterranean (Tangier) | summary, owners, trade (watch), news | CHANGED (news only) | Record opens, 0 trade on the SASU record itself (m2612-02). Owners unchanged: BNUO International Holding (Singapore) and BTR New Material Group (m2612-16). Trade: 17 rows, all inbound: construction goods from China and the three graphite rows from BTR Indonesia on 19 Aug 2026 to the anode company. No exports from Tangier (m2612-26). News: AIIB proposes a US$65.15 million loan to BTR's Moroccan anode subsidiary, guaranteed by the parent, for a 60,000 t/yr synthetic graphite plant costing about US$363 million (m2612-37). |
| case-3 | Zhongke Xingcheng Sohar (Oman) | search, trade (watch) | NO CHANGE | Still no Sayari record for the Oman project company (m2612-11). 0 shipments arriving in Oman for "Zhongke" graphite (m2612-36). No Oman news found in this month's search (m2612-37). No ownership check possible without a record. |
| case-4 | POSCO Future M | summary, owners, US graphite trade | NO CHANGE | Record opens (m2612-03). Owners: POSCO Holdings (several records), NPS, POSTECH and the employee share association among 50 listed holders (m2612-17); consistent with the 58.2% card, no Chinese owner. US trade, HS 3801 only: latest rows on the first page are Feb 2026 (Panasonic Procurement, HS 3801.10); nothing newer (m2612-29). |
| case-5 | Zichen Malaysia | summary, owners, trade (watch) | NO CHANGE | Record opens, still 0 trade, registered 23 Sep 2025 (m2612-04). Owners: Putailai (Singapore) Pte. Ltd. and the Shanghai Putailai shareholder list (m2612-18); no change to directors or shareholders seen. "ZICHEN MALAYSIA" returns 0 rows (m2612-27). Jiangxi Zichen (China) US rows: 10 in total, latest Jul 2025 (m2612-28). |
| case-6 | EVE Energy Malaysia | summary, owners, US trade | CHANGED | Record opens, 3,599 received / 142 sent trade rows (m2612-05). Owners unchanged: EVE Asia Co., Limited then EVE Energy holders (m2612-19). US trade: 30 rows, up from 29 (m2612-30). New to us: lithium-ion batteries, HS 8507.90, arriving 22 Oct 2026 via Singapore, to Briggs & Stratton (previous latest 12 Oct 2026). Other buyers unchanged (EVE Energy North America, Milwaukee Tool, TTI, Energizer and others). |
| case-7 | Gotion's US plants | ID, owners, trade | NO CHANGE | Old ID TeFCWTgd… still errors (m2612-06); name search finds nPWKaWyZ… (Gotion Illinois New Energy Inc, Manteno), a person-typed duplicate and an EPA record (m2612-13). Owners: 0 in Sayari (m2612-23), so the card (Gotion High-Tech, Hefei, via Gotion High-Tech (USA)) stands. Trade (no departure filter): the Manteno record received 1 row, a filter-parts shipment from China on 21 Oct 2026. No graphite rows. Gotion Inc. (Fremont) received lithium-ion cells and dummy cells from Hefei Gotion via Jamaica and China (Aug–Oct 2026, HS 8507) and cell packs from Tongcheng Guoxuan (Aug 2026) (m2612-31). Our earlier check used an HS 3801 filter only, so this is not a like-for-like change. |
| case-8 | Syrah Technologies (Vidalia) | ID, owners, US trade | NO CHANGE | Old ID NvC-a4Bg… still errors (m2612-07). Name search finds I7QWK7f0… (mapped) and EPA facility records (m2612-14). Owner: Syrah US Holdings Pty Ltd, unchanged (m2612-24). US trade: 75 rows, up from 74. The new row is equipment (pneumatic conveyors, HS 8428) from Shenzhen Yulong, 26 Oct 2026. The latest graphite rows are 2024 natural flake graphite (m2612-32). |
| case-9 | Ford's links to BTR | covered by cases 1 and 2 | CHANGED | Same findings as cases 1 and 2: 7 more US rows for the Indonesian BTR plant (FNS Inc, 28 Oct 2026), no Ford row seen; AIIB loan news for Tangier (m2612-25, -26, -37). |
| case-10 | Linergy Power (CATL / Ampace / TDK) | summary, owners, US trade | NO CHANGE | Record opens (m2612-08). Owners: Sayari still shows the old chain (Ampace Technology Limited then CATL-linked holders) (m2612-20), as the card already notes; the TDK sale is not in Sayari. US trade: 17 rows, latest 13 Sep 2026 (Eaton, HS 8507.60) (m2612-33). |
| case-11 | CATL Hungary (Debrecen) | summary, owners, trade | NO CHANGE | Registry record opens, status active as of 22 Jul 2026 (m2612-09). Owners via CATL Hong Kong then CATL shareholders, unchanged (m2612-21). Trade: 1 row, a transformer, Sep 2025 (m2612-34). |
| case-12 | PT Huayue Nickel Cobalt | summary, owners, US trade | NO CHANGE | Record opens (m2612-10). Owners: the same two individuals from Indonesia's register (m2612-22). US trade: 55 rows, valves and valve parts only (HS 8481.80, 8103.20, 8419.89), latest Feb 2026; no nickel rows to the US (m2612-35). |

## Proposed site changes

These are for human review; no case file or `data/cases.json` text was edited.

### 1. Case 1 and Case 9: US trade rows for the Indonesian plant

- **Current (from the 5 Nov re-check note; check the exact wording in `investigation/build_data.py`, where the Case 1 text lives):** 68 US rows in total; the latest are 16 Oct 2026 (3 rows to FNS Inc), a 19 Sep 2026 row and a Jan 2026 row to Tesla.
- **Suggested:** "75 US rows in total. The latest is a 28 Oct 2026 row of carbon anode material (HS 3801.10) to FNS Inc, a US freight forwarder, so the end buyer is not shown. Earlier rows: three to FNS, Inc. on 16 Oct 2026, one to LG Energy Solution Michigan on 19 Sep 2026."
- Update `last_checked` for Case 1 and Case 9 to 2026-12-01 (done in `curated.json`).

### 2. Case 2: financing news (optional context)

- **Current `us_exposure` / status text:** "None yet. Ford has been reported as an expected customer." and "Under construction; first graphite received Aug 2026".
- **Suggested addition (to `plant_status` or a caveat):** "The Asian Infrastructure Investment Bank lists a proposed US$65.15 million loan to BTR's Moroccan anode company, guaranteed by BTR New Material Group. The bank's project summary (26 Oct 2026, as reported by trade press) describes a 60,000 t/yr synthetic graphite plant costing about US$363 million. Approval was planned for Q4 2026. We have not read the bank's document ourselves."
- Needs a primary-source check (the AIIB project page, P000983) before publishing; this run only saw press reports.

### 3. Case 6: US cell rows for the Malaysian plant

- **Current:** 29 US rows; latest 12 Oct 2026 (HS 8507, Briggs & Stratton).
- **Suggested:** "30 US rows; the latest is 22 Oct 2026 (lithium-ion batteries, HS 8507.90, Briggs & Stratton)."

### 4. Case 7: optional note

- No change needed to the ownership card. Optional: record that Gotion Inc. (Fremont) received cells and dummy cells from Hefei Gotion in Aug–Oct 2026 (HS 8507), and that the Manteno record shows only equipment and parts so far.

### 5. Watch list (`curated.json`)

- Case 2 status: suggest "First graphite shipped from Indonesia (Aug 2026); no exports yet; AIIB loan proposed (Oct 2026)". Status text was left unchanged in `curated.json` pending review; only dates were updated.

## Call log

| id | tool | params | result |
|---|---|---|---|
| m2612-01 | sayari.get_entity_summary | entity 2omCekb1… (BTR Indonesia, case 1 main ID) | Error again; ID still does not open |
| m2612-02 | sayari.get_entity_summary | entity El_6QFk0… (BTR Mediterranean New Material Technology) | Opens; Tangier, registered Oct 2023, 0 trade rows on this record |
| m2612-03 | sayari.get_entity_summary | entity Fj3vtxDr… (POSCO Future M) | Opens; 10,700 sent and 1,799 received trade rows |
| m2612-04 | sayari.get_entity_summary | entity WG1hrSwG… (Zichen Malaysia) | Opens; registered 23 Sep 2025, 0 trade |
| m2612-05 | sayari.get_entity_summary | entity _WCNtC_i… (EVE Energy Malaysia) | Opens; 142 sent and 3,599 received rows |
| m2612-06 | sayari.get_entity_summary | entity TeFCWTgd… (Gotion Illinois, case 7 plant ID) | Error again; ID still does not open |
| m2612-07 | sayari.get_entity_summary | entity NvC-a4Bg… (Syrah Technologies LLC) | Error again; ID still does not open |
| m2612-08 | sayari.get_entity_summary | entity ySemfyJJ… (Linergy Power) | Opens; 94 sent and 2,775 received rows |
| m2612-09 | sayari.get_entity_summary | entity VyUeBf-i… (CATL Hungary registry record) | Opens; active status dated 22 Jul 2026, 0 trade on this record |
| m2612-10 | sayari.get_entity_summary | entity d36wLU72… (PT Huayue Nickel Cobalt) | Opens; 409 sent and 25,613 received rows |
| m2612-11 | sayari.search_entities | "Zhongke Xingcheng Sohar", limit 5 | 0 records |
| m2612-12 | sayari.search_entities | "INDONESIA BTR NEW ENERGY MATERIAL", limit 5 | 2 records: ekoH1fr8… (mapped) and a sparse Jakarta Barat record sr5iobhj… |
| m2612-13 | sayari.search_entities | "GOTION ILLINOIS NEW ENERGY", limit 5 | 3 records: nPWKaWyZ… (company), a person-typed duplicate, an EPA facility record |
| m2612-14 | sayari.search_entities | "SYRAH TECHNOLOGIES", limit 5 | 5 records incl. I7QWK7f0… (mapped) and EPA facility records |
| m2612-15 | sayari.find_beneficial_owners | entity ekoH1fr8…, limit 10 | 0 owners |
| m2612-16 | sayari.find_beneficial_owners | entity El_6QFk0…, limit 10 | 2 owners: BNUO International Holding (Singapore) and BTR New Material Group |
| m2612-17 | sayari.find_beneficial_owners | entity Fj3vtxDr…, limit 10 | Large result (50 holders, saved to file): POSCO Holdings records, NPS, POSTECH, employee share association |
| m2612-18 | sayari.find_beneficial_owners | entity WG1hrSwG…, limit 10 | Large result (50 holders): Putailai (Singapore) Pte. Ltd. then Shanghai Putailai shareholders |
| m2612-19 | sayari.find_beneficial_owners | entity _WCNtC_i…, limit 10 | Large result (50 holders): EVE Asia Co., Limited then EVE Energy shareholders |
| m2612-20 | sayari.find_beneficial_owners | entity ySemfyJJ…, limit 10 | Large result (50 holders): Ampace-linked chain then CATL shareholders and funds |
| m2612-21 | sayari.find_beneficial_owners | entity VyUeBf-i…, limit 10 | Large result (50 holders): via CATL Hong Kong, CATL shareholders and funds |
| m2612-22 | sayari.find_beneficial_owners | entity d36wLU72…, limit 10 | 2 individuals from Indonesia's register, both already on the site |
| m2612-23 | sayari.find_beneficial_owners | entity nPWKaWyZ…, limit 10 | 0 owners |
| m2612-24 | sayari.find_beneficial_owners | entity I7QWK7f0…, limit 10 | 1 owner: Syrah US Holdings Pty Ltd |
| m2612-25 | sayari.search_shipments | "INDONESIA BTR NEW ENERGY MATERIAL", arrival USA, compact, no departure filter | 75 rows (was 68); newest 28 Oct 2026 to FNS Inc (HS 3801.10), then 16 Oct 2026 (FNS, 3801.10 and 3801.90), 19 Sep 2026 (LG Energy Solution Michigan) |
| m2612-26 | sayari.search_shipments | "BTR MEDITERRANEAN", no country filter, compact | 17 inbound rows (construction goods; 3 graphite rows 19 Aug 2026); no exports |
| m2612-27 | sayari.search_shipments | "ZICHEN MALAYSIA", compact | 0 rows |
| m2612-28 | sayari.search_shipments | "JIANGXI ZICHEN", arrival USA, compact | 10 rows of graphite; latest Jul 2025 |
| m2612-29 | sayari.search_shipments | "POSCO FUTURE M", arrival USA, HS 3801, compact | 223 rows; first page newest is Feb 2026 (Panasonic Procurement, HS 3801.10) |
| m2612-30 | sayari.search_shipments | "EVE ENERGY MALAYSIA", arrival USA, compact | 30 rows (was 29); newest 22 Oct 2026 (HS 8507.90, Briggs & Stratton) |
| m2612-31 | sayari.search_shipments | "GOTION ILLINOIS NEW ENERGY", no country filter, compact | 124 rows; Manteno record got 1 filter-parts row (21 Oct 2026); Gotion Inc. received cells and packs from Hefei Gotion and Tongcheng Guoxuan; no graphite |
| m2612-32 | sayari.search_shipments | "SYRAH TECHNOLOGIES", arrival USA, compact | 75 rows (was 74); new row is a conveyor (HS 8428) 26 Oct 2026; latest graphite 2024 |
| m2612-33 | sayari.search_shipments | "LINERGY POWER", arrival USA, compact | 17 rows of cells; latest 13 Sep 2026 (Eaton) |
| m2612-34 | sayari.search_shipments | "CONTEMPORARY AMPEREX TECHNOLOGY HUNGARY", compact | 1 row, a transformer, Sep 2025 |
| m2612-35 | sayari.search_shipments | "HUAYUE NICKEL COBALT", arrival USA, compact | 55 rows; valves and valve parts only, latest Feb 2026; no nickel rows |
| m2612-36 | sayari.search_shipments | "ZHONGKE" graphite, arrival OMN, compact | 0 rows |
| m2612-37 | tavily.tavily_search | BTR Tangier, Zhongke Sohar, Zichen Malaysia anode plant news, past month | AIIB proposes US$65.15 million loan to BTR's Tangier anode company (project summary 26 Oct 2026); nothing new on Oman or Malaysia |
| m2612-38 | tavily.tavily_search | Gotion, Huayou, EVE, CATL, BTR added to US government list, past month | Only an older, undated report of lawmakers urging UFLPA listing of CATL and Gotion; no new list additions found |
