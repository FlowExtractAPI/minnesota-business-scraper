**[Minnesota Business Search](https://apify.com/dz_omar/minnesota-business-scraper?fpr=smcx63)** searches the **Minnesota Secretary of State business filings register** and returns each business as clean, structured data. Search by **business name or file number**, exactly as on the state's own search page, and get the **status, business type, MN statute, file number, filing date, renewal due date, registered office and agent, chief executive officer or manager, principal executive office, number of shares, assumed-name applicants, and the full filing and renewal history**.

It is built for **lead generation and sales research**, **KYB and compliance teams**, **process servers and legal work**, and **data teams** who need Minnesota company records in bulk instead of one search at a time on the state website.

## What does Minnesota Business Search do?

- 🔎 **The state's search form, in bulk**: business names with the same "Begins With / Contains", "Active / Inactive" and "Include Prior Names" options, or exact file numbers
- 🏛️ **Registered office and agent**: the registered office address and the registered agent(s), as filed
- 👤 **Officers and offices**: chief executive officer, manager or president with their address, principal executive office, principal place of business, home office of foreign businesses
- 📜 **Full history**: every filing (with its date, effective date and the business names it set) and every annual renewal
- 🧩 **Past the state's 500-result limit**: a "Begins With" search that matches more than 500 names is split automatically until every business is listed
- ✅ **One row per business**: a business found under several names (current, home, prior) is delivered once, with every name that matched

Running it on Apify also gives you **API access**, **scheduling** (re-check a watchlist every week), **integrations** with Make, Zapier, n8n, Google Sheets and webhooks, and exports to **JSON, CSV and Excel**.

### What data can you extract from Minnesota business records?

| Group | Fields |
|---|---|
| 🆔 Identity | business name, name type, the names that matched, file number, record link |
| 📊 Status | status, record status (e.g. "Active / In Good Standing"), filing date, renewal due date, expiration date |
| 🏢 Type and place | business type, MN statute, home jurisdiction, home business name, number of shares, mark type |
| 🏛️ Registered agent | registered agent(s), registered office address, agent and mailing addresses, individual contact for the agent |
| 👤 Officers and offices | chief executive officer, manager or president with address; principal executive office, principal place of business, principal, designated, home and mailing addresses |
| 📝 Assumed names and marks | applicants of an assumed name, markholders of a trademark, comments |
| 📜 History | filing history (filing date, filing, effective date, business names), renewal history |
| 🧭 Context | the search that found the business, record status, source link, time of extraction |

### Why use Minnesota Business Search on Apify?

The state's site shows one business at a time and stops at 500 results per search. This Actor takes a whole list of names or file numbers, goes past that limit, opens every business record for you, and delivers everything as a dataset you can schedule, export or call over the API. A single lookup with the full record costs under one cent.

## How to search Minnesota businesses

1. Click **Try** to open the Actor in Apify Console (or add it to your account).
2. Under **Search by business name**, enter **one name per line**. Pick the **Search scope** (Begins With or Contains), the **Filing status** (Active or Inactive) and whether to include **Prior names**, just like on the state's page.
3. Or under **Search by file number**, enter the Minnesota file numbers you already have (any status).
4. Under **What to include**, keep **Add the full business record** on (the default) for the agent, officers, addresses and history, or turn it off for names, statuses and types only.
5. Set **Maximum businesses** (start small, the default is 50; 0 means no limit) and click **Start**.
6. Download the results from the **Output** tab as JSON, CSV or Excel, or fetch them over the API.

> 💡 Minnesota compares names by their letters and digits only: "Lake Country", "Lake-Country" and "LakeCountry" give the same results, and "&" counts as "and". You can search names and file numbers in the same run; a business found twice is delivered once.

## How much does it cost to search Minnesota businesses?

This Actor uses **pay-per-event** pricing: you pay for businesses delivered, not for compute time.

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Run start (per GB of memory; the default counts as one) | $0.003 | $0.0025 | $0.002 | $0.002 |
| Business found (name, status, type, name type, record link) | $0.001 | $0.0009 | $0.0008 | $0.0007 |
| Full record and history add-on (per business read) | $0.002 | $0.0018 | $0.0016 | $0.0014 |

**Example costs on the FREE plan:**

- One lookup with the full record: $0.003 + $0.001 + $0.002 = **$0.006**
- 100 businesses with the full record: $0.003 + 100 × $0.003 = **$0.303**
- 1,000 businesses with the full record: about **$3.00**
- 1,000 businesses, search results only: about **$1.00**

The add-on is charged only when the record was read: a business whose record could not be read in the run is still delivered and is not charged for it. Set **Max cost per run** in the run options and the Actor stops cleanly at that budget.

## Input and output examples

### Input

```json
{
    "businessNames": ["Medtronic"],
    "searchScope": "BeginsWith",
    "filingStatus": "Active",
    "includePriorNames": "Exclude",
    "includeDetails": true,
    "maxResults": 50
}
```

| Input | What it does |
|---|---|
| `"fileNumbers": ["S-164"]` | Returns the business with this file number, whatever its status |
| `"searchScope": "Contains"`, `"businessNames": ["Bakery"]` | Every business with "Bakery" anywhere in its name |
| `"filingStatus": "Inactive"` | Dissolved, revoked, expired and other inactive businesses |
| `"includePriorNames": "Include"` | Also finds businesses by a name they used before |
| `"includeDetails": false` | Names, statuses and types only (faster, cheaper) |

### Output

One record per business (real output, shortened: two filings and two renewals shown, empty fields left out):

```json
{
    "type": "business",
    "entityName": "Medtronic, Inc.",
    "entityStatus": "Active",
    "entityType": "Business Corporation (Domestic)",
    "nameType": "Minnesota Business Name",
    "matchedNames": [{ "name": "Medtronic, Inc.", "nameType": "Minnesota Business Name" }],
    "fileNumber": "S-164",
    "recordStatus": "Active / In Good Standing",
    "mnStatute": "302A",
    "jurisdiction": "Minnesota",
    "initialFilingDate": "1957-04-23",
    "renewalDueDate": "2027-12-31",
    "numberOfShares": "1,000",
    "registeredAgents": ["Corporation Service Company"],
    "registeredOfficeAddress": {
        "full": "2780 Snelling Avenue N, Suite 101, Roseville, MN 55113, USA",
        "street": "2780 Snelling Avenue N, Suite 101", "city": "Roseville", "state": "MN", "zip": "55113", "country": "USA"
    },
    "officers": [{
        "title": "Chief Executive Officer",
        "name": "Geoffrey S. Martha",
        "address": { "full": "710 Medtronic Pkwy, Minneapolis, MN 55432–5603, USA", "street": "710 Medtronic Pkwy", "city": "Minneapolis", "state": "MN", "zip": "55432-5603", "country": "USA" }
    }],
    "principalExecutiveOfficeAddress": {
        "full": "710 Medtronic Pkwy, Minneapolis, MN 55432–5603, USA",
        "street": "710 Medtronic Pkwy", "city": "Minneapolis", "state": "MN", "zip": "55432-5603", "country": "USA"
    },
    "filingHistory": [
        { "filingDate": "1957-04-23", "filing": "Original Filing - Business Corporation (Domestic)", "effectiveDate": null, "businessNames": [], "notes": [] },
        { "filingDate": "1957-04-23", "filing": "Business Corporation (Domestic) Business Name", "effectiveDate": null, "businessNames": ["Medtronic, Inc."], "notes": [] }
    ],
    "renewalHistory": [
        { "filingDate": "1988-04-15", "filing": "Annual Renewal - Business Corporation (Domestic)" },
        { "filingDate": "1989-01-24", "filing": "Annual Renewal - Business Corporation (Domestic)" }
    ],
    "comments": "Copies in drawer",
    "filingGuid": "dd3c4e28-b5d4-e011-a886-001ec94ffe7f",
    "recordUrl": "https://mblsportal.sos.mn.gov/Business/SearchDetails?filingGuid=dd3c4e28-b5d4-e011-a886-001ec94ffe7f",
    "_meta": {
        "detailStatus": "ok",
        "source": "search",
        "search": { "fileNumber": null, "businessName": "Medtronic", "searchScope": "Begins With", "filingStatus": "Active", "includePriorNames": "Exclude" },
        "sourceUrl": "https://mblsportal.sos.mn.gov/Business/BusinessSearch?BusinessName=Medtronic&IncludePriorNames=False&Status=Active&Type=BeginsWith",
        "scrapedAt": "2026-12-14T17:31:36.343Z"
    }
}
```

Every row carries every field (null when the record does not print it), so CSV and Excel columns line up; the **Businesses**, **Agent, officers and addresses** and **Filing history** tabs of the Output show the columns most people need. Every address keeps all its printed lines plus street, city, state, ZIP and country. A label the register adds later is kept under `otherFields`, never dropped. `_meta.detailStatus` is `ok` (the record is included), `not_requested` (you turned it off), `not_published` (a Bank/Insurance Corporation: the state publishes no record for it), `not_found` (the register no longer holds the record), `unavailable` (it could not be read in this run; the business is still delivered and the add-on is not charged) or `not_charged` (your budget ran out before the add-on).

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[California Business & UCC Lien Search](https://apify.com/dz_omar/california-bizfile-scraper?fpr=smcx63)** | California business entities & UCC liens: status, registered agent and filings |
| **[Delaware Business Search](https://apify.com/dz_omar/delaware-corporations-scraper?fpr=smcx63)** | Registered Agents & Bulk Lookup |
| **[Texas Business Search](https://apify.com/dz_omar/texas-business-scraper?fpr=smcx63)** | Registered Agent, Officers & Locations |
| **[Florida UCC Lien & Business Search](https://apify.com/dz_omar/florida-sunbiz-scraper?fpr=smcx63)** | Florida UCC liens & Sunbiz business records: debtors, secured parties, officers, agent |
| **[realestate.com.au Agents Scraper](https://apify.com/dz_omar/realestate-com-au-agents-scraper?fpr=smcx63)** | Agents & agencies by suburb or postcode: emails, phones, listing counts & median sold price |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Minnesota business records?

The Actor reads information that any visitor can see on the Secretary of State's public business search, without logging in. You are responsible for how you use the data, including privacy and marketing rules such as GDPR, CCPA and anti-spam laws. This is not legal advice.

### Do I need a Minnesota account or a login?

No. You only need your Apify account. There are no cookies, API keys or accounts to set up.

### What can I search for?

The same two searches as the state's page: business name (Begins With or Contains, Active or Inactive, with or without prior names) and file number. Every business type the register holds is included: corporations, LLCs, nonprofits, limited partnerships, LLPs, cooperatives, assumed names, trademarks and more.

### How does it handle very common names?

The state stops every search at 500 results. When a "Begins With" search reaches that limit, the Actor splits it by the next letter or digit of the name until every business is listed. A "Contains" search cannot be split that way; if it is over 500, the run adds a notice row (never charged) saying so, and you can narrow it or use "Begins With".

### Does it include UCC liens?

No. On Minnesota's portal, searching UCC and tax liens by debtor name needs an account with a paid subscription, so this Actor covers the business filings register only.

### How fresh is the data?

Every search and record is read live from the Secretary of State's register at the time of the run.

### Why are the officers or agent empty for some businesses?

Minnesota records only what each business type files: an assumed name lists applicants instead of an agent, many nonprofits and LLCs file no officer, and Bank/Insurance Corporations have no public record page at all. The Actor returns what the state holds.

### Can I use it through the API or on a schedule?

Yes. Start runs from the Apify API, any Apify client, Make, Zapier or n8n, or schedule them in Apify Console, for example a weekly run over your list of file numbers to watch status and renewal dates.

### What happens if a run stops part-way?

Every business is saved as soon as it is read and the run status message says what happened. Businesses already delivered are not delivered or charged again.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only**: data visible to any visitor, no login, no cookies.
- **Rate limiting**: modest request rates with back-off.
- **Data protection**: no storage of personal information or unauthorized data collection.
- **Commercial use**: suitable for business intelligence and research.
- No affiliation with or endorsement by the Minnesota Secretary of State is implied.

---

*Minnesota Business Search by FlowExtract API. Turn any website into structured data.*
