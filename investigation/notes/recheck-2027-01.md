# Monthly re-check 2027-01

Run on 2027-01-01 (scheduled). **Sayari was unavailable:** the MCP server refused its existing sign-in, so none of the Sayari checks (entity summary, beneficial owners, shipments) could be run. Tavily also needed sign-in and was not used. No data was checked, and nothing here should be read as "no change".

As a result, `checks` and `watch` dates in `investigation/curated.json` were left unchanged: each case still shows its real last check (2026-11-05). The watch list's `next_check` dates (2026-12-01) are now overdue.

## Summary table

| case | plant | what was checked | result | details |
|---|---|---|---|---|
| case-1 | PT Indonesia BTR New Energy Material | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-2 | BTR Mediterranean (two companies, Tangier) | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-3 | Zhongke Xingcheng Sohar New Material Technology | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-4 | POSCO Future M | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-5 | Zichen Malaysia Sdn. Bhd. | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-6 | EVE Energy Malaysia Sdn Bhd | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-7 | Gotion, Inc. (Fremont, CA) and Gotion Illinois (Manteno, IL) | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-8 | Syrah Technologies LLC (Vidalia) | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-9 | BTR's supply routes to Ford | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-10 | Linergy Power Sdn Bhd | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-11 | Contemporary Amperex Technology Hungary Kft. | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |
| case-12 | PT Huayue Nickel Cobalt | Plant ID summary, beneficial owners, trade since 2026-11-05 | COULD NOT CHECK | Sayari MCP refused the sign-in on 2027-01-01; no calls were made |

Watch-list items (case-2 Tangier, case-3 Sohar, case-5 Zichen Malaysia): COULD NOT CHECK for the same reason.

## Proposed site changes

None. Nothing could be checked, so no text change is proposed.

## Next step

Re-authorise the Sayari (and Tavily) connectors in claude.ai, then re-run the routine or trigger it manually.

## Call log

| id | tool | params | result |
|---|---|---|---|
