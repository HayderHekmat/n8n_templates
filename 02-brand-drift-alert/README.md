# Brand drift alert

This n8n workflow reads the brand identity (name, logo, colours, fonts) of a list of websites once a day and compares each result with the last snapshot it stored. When a field differs, the workflow owner gets one Slack message per site that names the changed fields with their old and new values.

## What makes it different

Snapshot-and-diff workflows exist for prices, tech stacks and page screenshots, but a field-by-field comparison of extracted brand identity (colours, fonts, logo, name) was not found among the n8n templates examined. The comparison runs in n8n against an n8n Data Table, so the history stays in your own instance and does not depend on the actor's cache.

## How it works

1. **Daily 06:00** (Schedule Trigger) starts the run.
2. **Config** (Edit Fields) holds the site list, the Slack channel, the spend cap and the fields to ignore.
3. **Run Brand DNA** (Apify) sends all sites to the actor in one run and returns one item per site.
4. **Load snapshots** (Data Table) reads every stored snapshot row once.
5. **Compare with snapshot** (Code) picks the latest row per site, compares six fields and emits alert, error and snapshot items.
6. **Route by result** (Switch) sends each item to the matching branch.
7. **Post drift alert** (Slack) posts one message per changed site.
8. **Post error notice** (Slack) posts one notice per site the actor reported as an error.
9. **Build snapshot rows** (Code) and **Save snapshot** (Data Table) add a row for each new or changed site.

On the first run no snapshot exists, so every site is stored as the baseline and no message is sent. A site whose fields did not change adds no row and sends nothing.

## Actors used

| Actor | Store link | What it does here | Input fields set | Output fields read |
|---|---|---|---|---|
| `solutionssmart/brand-dna` | https://apify.com/solutionssmart/brand-dna | Extracts the brand identity of each site | `startUrls`, `mode` ("fast"), `output.brandKit` (true), `output.templates` (false), `outputDiff` (false), `forceRefresh` (true), `includeContacts` (false), `respectRobotsTxt` (true) | `type`, `startUrl`, `brandName`, `logoUrl`, `primaryColor`, `colorPalette`, `headingFont`, `bodyFont`, and for error items `error`, `code`, `message` |

The node also sets the run memory to 512 MB and passes the spend cap from **Config** as `maxTotalChargeUsd`.

## Requirements

- An n8n version that has the Data Table node. The Apify node's README states n8n 1.57.0 or higher; the first n8n version with Data Tables was not checked, so confirm that your instance shows "Data tables".
- The community node package `@apify/n8n-nodes-apify`. On self-hosted n8n: Settings > Community Nodes > Install, then enter the package name. On n8n Cloud: search for "Apify" in the nodes panel and install it (an owner or admin must allow verified community nodes). Instructions: https://docs.apify.com/platform/integrations/n8n. The version listed in n8n's verified-node registry when this was written was 0.9.1, and the node parameters are meant to match it; the workflow has not been run against any version yet.
- An Apify account and API token, added as an Apify API credential in n8n.
- A Slack credential that may post to the channel you choose.

## Setup

1. Install `@apify/n8n-nodes-apify` and import `workflow.json`.
2. Create a Data Table named `brand_snapshots` with these text (string) columns: `startUrl`, `capturedAt`, `brandName`, `logoUrl`, `primaryColor`, `colorPalette`, `headingFont`, `bodyFont`.
3. Open **Run Brand DNA** and select your Apify credential.
4. Open **Post drift alert** and **Post error notice** and select your Slack credential in each.
5. Open **Config** and enter your site URLs, Slack channel and spend cap.
6. Run the workflow once by hand. It stores the baseline and posts nothing. Check that `brand_snapshots` now has one row per site.
7. To test an alert, edit the `primaryColor` of one row by hand and run again. You should get one message for that site.
8. Activate the workflow.

## Configuration

| Field | Meaning | Example |
|---|---|---|
| `siteUrls` | Websites to watch, one per line or separated by commas. Duplicates are removed and only the first 20 are sent, which is the actor's limit per run. | `https://example.com` |
| `slackChannel` | Channel that receives alerts and error notices. | `#your-alerts-channel` |
| `maxChargeUsd` | Spend cap for one actor run, in USD. An empty, zero or non-numeric value falls back to 0.10, so the cap cannot be switched off by accident. | `0.10` |
| `ignoreFields` | Comma-separated fields that should not raise an alert. Allowed names: `brandName`, `logoUrl`, `primaryColor`, `colorPalette`, `headingFont`, `bodyFont`. Empty means all six are compared. | `logoUrl` |

The table name `brand_snapshots` is set in **Load snapshots** and **Save snapshot**. Change it in both nodes if you use another name. The schedule is set in **Daily 06:00**.

## Output

One Slack message per changed site per run, for example:

```
Brand drift check: 2 field(s) differ from the stored snapshot for https://example.com
- primaryColor: #aa0000 -> #00aa00
- colorPalette: #000000, #aa0000, #ffffff -> #000000, #00aa00, #ffffff
Previous snapshot: 2026-12-01T06:00:04.120Z. Values are as extracted by the Brand DNA actor; please check the site before acting.
```

One notice per site the actor could not read:

```
Brand drift check: no brand record for https://example.org in this run.
Reason reported by the actor: TIMEOUT: Request timed out
The stored snapshot was left as it is.
```

The Data Table gets a new row for every new or changed site, so it also serves as a change history. The latest row per `startUrl` is the current snapshot.

## Cost

The actor charges $0.003 per result in the default dataset and $0.00001 per GB of memory at the start of a run. In "fast" mode it reads at most 3 pages per site, so the extended-crawl charge (more than 8 pages) does not apply.

- Default configuration, 3 sites: 3 x $0.003 + $0.00001 = $0.00901 per run, about $0.27 for 30 daily runs.
- Maximum of 20 sites: 20 x $0.003 + $0.00001 = $0.06001 per run, about $1.80 for 30 daily runs.

The default `maxChargeUsd` of 0.10 covers the 20-site case. Whether an error item is charged as a result was not confirmed; assume it is. Slack and the Data Table add no per-run fee.

## Limits and responsible use

- The actor reads at most 3 pages per site in "fast" mode. A change on a page it does not visit is not seen. Colours and fonts loaded only inside images or behind a login are not seen either.
- The values are heuristic extractions. A message means the extraction differs from the stored snapshot, not that someone changed the site. Check the site before acting.
- Likely false-alarm sources: a logo file name that changes with each deployment, an A/B test or a cookie banner that changes the detected colours, a page title edit that changes `brandName`, and a field the actor could not detect in one run (shown as `(empty)`). Use `ignoreFields` for fields that prove noisy on your sites.
- The logo URL is compared without its query string, so a logo replaced only through a query-string change is missed. The palette is compared as a set, so a change in colour order alone is ignored.
- Whether two runs on an unchanged site return identical values has not been measured. Run the workflow for a few days before relying on silence as proof of no change.
- A site is matched to its snapshot by the exact `startUrl` text. If you edit a URL in `siteUrls` (for example add a trailing slash), that site is stored as a new baseline.
- If the whole actor run fails, the Apify node stops the workflow and no message is sent. Attach an n8n error workflow if you want to be told.
- More than 20 URLs are cut to the first 20. Split a longer list over two copies of the workflow.
- Watch only your own sites or sites of partners who expect it. The actor respects robots.txt (`respectRobotsTxt` is set to true) and contact extraction is switched off (`includeContacts` false), so no personal data is collected. Messages go only to your own Slack channel; nothing is sent to the watched sites.

## Customization ideas

- Change the trigger hour, or replace the trigger with a weekly schedule if your sites change rarely.
- Send error notices to a different channel by typing a channel into **Post error notice** instead of the Config expression.
- Replace the Slack nodes with an email node if your team does not use Slack.
- Add a short message on the first run that lists the sites stored as baseline.
- Delete old rows from `brand_snapshots` from time to time; only the latest row per site is needed for the comparison.

## Status

This workflow was written against the published actor schema and the documented node parameters. It has not been imported or run yet; test it with a small input before relying on it.

**Before you submit to n8n**

- [ ] Import this exact `workflow.json` into n8n and run it, including every branch described above.
- [ ] Record the n8n version and the Apify node version you tested with in the overview note.
- [ ] Add a screenshot of the workflow (required for templates that use community nodes).
- [ ] Re-export the workflow without credentials.
