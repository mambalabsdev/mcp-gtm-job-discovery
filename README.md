# Job Posting Monitor MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-gtm-job-discovery-621cd801/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-gtm-job-discovery-621cd801)

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-gtm-job-discovery/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-gtm-job-discovery) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-gtm-job-discovery%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-gtm-job-discovery&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-gtm-job-discovery)](https://www.npmjs.com/package/@mambalabsdev/mcp-gtm-job-discovery) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-gtm-job-discovery)](https://www.npmjs.com/package/@mambalabsdev/mcp-gtm-job-discovery) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-gtm-job-discovery)](https://github.com/mambalabsdev/mcp-gtm-job-discovery/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-gtm-job-discovery) <a href="https://serverdex.io/server/com-mambabuilt-mcp-gtm-job-discovery?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Job Posting Monitor: listed on Serverdex" width="123" height="40" loading="lazy"></a>

<a href="https://mcprush.com/to/gtm-job-discovery-mcp?ref=badge"><img width="380" height="200" src="https://mcprush.com/badge/gtm-job-discovery-mcp/card.svg" alt="Gtm Job Discovery MCP server" /></a>

MCP server for the Mamba Labs [Job Posting Monitor](https://apify.com/mambalabs/gtm-job-discovery) actor on Apify.

![Job Posting Monitor output sample](docs/screenshots/gtm-job-discovery.png)

Give it a list of role keywords and it returns the companies currently advertising those roles, one flat row per posting, each enriched with firmographics and the company LinkedIn URL.

## Install

```bash
npx -y @mambalabsdev/mcp-gtm-job-discovery
```

### Claude Desktop

```json
{
  "mcpServers": {
    "mamba-gtm-job-discovery": {
      "command": "npx",
      "args": ["-y", "@mambalabsdev/mcp-gtm-job-discovery"],
      "env": { "APIFY_TOKEN": "your-apify-token" }
    }
  }
}
```

Get an Apify token at [console.apify.com/account/integrations](https://console.apify.com/account/integrations).

## Tool

### `monitor_job_postings`

Give it a list of role keywords and it returns the companies currently advertising those roles, one flat row per posting, each enriched with firmographics and the company LinkedIn URL.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `keywords` | array | yes | Role titles to search for, one per entry. Each keyword runs through the source chain separately. |
| `mode` | string | no | gtm (default) is the hiring signal monitor. job_seeker searches Google Jobs only around one location, skips LinkedIn resolution, keeps every posting, uses its own new posting memory, and always returns the full description. Every mode returns the same columns. |
| `location` | string | no | City search origin for Google Jobs, for example "Phoenix, Arizona, United States". Used in job_seeker mode. Ignored by remote only boards. |
| `radius_km` | integer | no | Search radius in kilometers, sent to Google Jobs as lrad. Google treats it as a hint and does not strictly enforce it. Used in job_seeker mode. |
| `employment_types` | array | no | Keep only postings whose schedule type is one of these. A posting with no schedule type is kept. Empty means no filter. |
| `exclude_keywords` | array | no | Drop a posting when any of these terms appears in its title or description. Whole word, case insensitive; a term with spaces matches as a phrase. |
| `pages_per_keyword` | integer | no | Pages of up to 10 results per keyword, one SerpAPI search each. Defaults to 1 in job_seeker mode. Unset in gtm mode keeps paging until max_results. |
| `known_job_ids` | array | no | Google job ids you already hold. In job_seeker mode, paging for a keyword stops at the first page that brings no id outside this list and the ids already seen in the run. Ignored in gtm mode. |
| `include_full_description` | boolean | no | Return job_description_full. Always on in job_seeker mode. |
| `company_rollup` | boolean | no | Add company_postings_in_run (how many postings this run found for the same company) and company_matched_keywords (which of your keywords they matched) to every row. A company hiring for several matched roles at once ranks above a single posting. Off by default. |
| `indeed_countries` | array | no | Limit Indeed to these countries (names or two letter codes). Unset runs Indeed in every country in Countries that has an Indeed site. Indeed is in private testing. |
| `source_time_budgets_secs` | object | no | Override a source's time window inside the run, for example {"indeed": 5}. A source that runs out of its window is retried once, then stopped, and the run moves on. Google Jobs always gets its turn. Leave empty for the defaults. |
| `persist_delta` | boolean | no | When on, postings this run returns are remembered and not returned as new again. Turn off for a test run, so the next real run still returns them. |
| `track_postings` | boolean | no | When on, the actor keeps a record of the postings it returned in a named storage in your own Apify account and fills posting_key, first_seen_at, last_seen_at, and change_type. It also returns a row with change_type closed when a posting it returned before has closed, and a row with change_type reposted when a closed posting comes back. Closed and reposted rows are results and are billed like any other result row. posting_key is filled only when the company domain resolved. Off by default. |
| `emit_closed` | boolean | no | Read only when Track Postings is on. When on, each posting detected as closed is returned as one row with change_type closed, closed_at, closed_reason (ats_gone, missed_runs, or not_seen_days), and closed_confidence (high, medium, or low). When off, closures are still recorded but not returned. |
| `closed_after_misses` | integer | no | Read only when Track Postings is on. A posting counts as closed (missed_runs, medium confidence) after this many runs in a row that did not return it. A run counts as a miss only when every search that ever returned the posting ran and read its results to the end, so a search cut short never closes a posting. |
| `closed_after_days` | integer | no | Read only when Track Postings is on. A posting not seen for this many days counts as closed (not_seen_days, low confidence). |
| `state_key` | string | no | Read only when Track Postings is on. Names the record that holds this monitor's posting history. Leave empty to derive it from the keywords, sources, and countries, so two different monitors in one account never share history. Set it to keep history when you change the keywords. |
| `sources` | array | no | Job boards, run as an ordered chain. Tier 0, no key: `jobicy`, `remotive`, `arbeitnow`, `themuse`, `remoteok`, `weworkremotely`, `himalayas`. Tier 1: `adzuna` (needs `adzuna_app_id` and `adzuna_app_key`). Tier 2, only for keywords still short: `jobspipe`, `theirstack` (each needs its key) and `google_jobs` (needs `serpapi_key`). A posting on two boards is counted once. Default `["google_jobs"]`. |
| `country` | string | no | Geographic filter, for example United States, United Kingdom, Canada. Default `United States`. |
| `countries` | array | no | Loop these countries in one run. Overrides `country` when set. |
| `lookback_days` | integer | no | Only return postings newer than this many days. Default `30`. |
| `company_size_min` | integer | no | Drop companies with fewer employees than this (applied only when company size is known). |
| `company_size_max` | integer | no | Drop companies larger than this (applied only when company size is known). |
| `exclude_staffing_agencies` | boolean | no | Filter out staffing and recruitment agency postings. Default `true`. |
| `exclude_freelance_marketplaces` | boolean | no | Filter out postings where the company is a freelance marketplace (Upwork, Fiverr, and others). Default `true`. |
| `freelance_marketplaces` | array | no | Company names treated as freelance marketplaces. Default `["Upwork", "Fiverr", "Freelancer", "Toptal", "PeoplePerHour", "Guru", "99designs"]`. |
| `remote_only` | boolean | no | Only return remote postings. Default `false`. |
| `previous_run_date` | string | no | ISO date of your last run, for example 2026-06-01. Only newer postings are emitted, on top of the built in cross run delta cache. |
| `max_results` | integer | no | Upper bound on raw postings pulled before filtering. Higher values cost more. Default `100`. |
| `max_companies` | integer | no | Cap on unique companies enriched per run (firmographics and LinkedIn). Default `40`. |
| `serpapi_key` | string | no | Your SerpAPI key for the `google_jobs` source (free key at serpapi.com, 250 searches a month). |
| `adzuna_app_id` | string | no | Your Adzuna application id for the `adzuna` source. |
| `adzuna_app_key` | string | no | Your Adzuna application key for the `adzuna` source. |
| `jobspipe_key` | string | no | Your JobsPipe key for the `jobspipe` source. Billed by JobsPipe per job returned. |
| `theirstack_key` | string | no | Your TheirStack key for the `theirstack` source. Billed by TheirStack per job returned. |
| `metered_window_days` | integer | no | Ask the metered sources only for postings this many days old or newer, 1 to 7. Default `2`. |
| `enough_new_companies_per_keyword` | integer | no | Stop the chain for a keyword once this many new companies are found. Default `3`. |
| `metered_run_cap` | integer | no | Ceiling per metered source per country per run. Default `50`. |
| `max_charge_usd` | number | no | Optional cost cap in USD for this run. The actor stops before an item that could take its charges past this amount. Omit to rely on the maximum cost per run set in Apify. |

Keys passed as inputs travel in the tool call and stay in the chat transcript.

## Billing

You are charged per result row returned, plus a small actor start fee. Filtered postings are free.

Price per event on the Apify FREE plan, from the live pricing record; paid Apify plans pay less per event.

| Event | Price (USD) |
| --- | --- |
| Actor Start (`apify-actor-start`) | 0.00005 |
| result (`apify-default-dataset-item`) | 0.02 |

Pricing is on the [actor's Apify page](https://apify.com/mambalabs/gtm-job-discovery). Running this server consumes Apify credits.

## What this server does and does not do

It is a thin client for the Apify actor. It passes your input through and returns the actor's output unchanged. Every behavior described above lives in the actor, not here.

Errors are surfaced, never swallowed. An invalid input, an invalid token, an exhausted balance, a timeout, or a run that returns anything other than a dataset all come back as an explicit tool error rather than as an empty result.

## Source

The actor is on the [Apify Store](https://apify.com/mambalabs/gtm-job-discovery). This wrapper is [MIT licensed](LICENSE).

Built by [Mamba Labs](https://apify.com/mambalabs)
