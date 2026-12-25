<p align="center"><img src="assets/banner.gif" alt="E-commerce Desk. Three stores, one clear next step." width="100%"></p>

<p align="center"><b>The decision desk for brands that sell on Digikala, Okala and Snapp Market.</b></p>

<p align="center"><a href="README.fa.md">فارسی</a> &nbsp;|&nbsp; <a href="#what-it-does">What it does</a> &nbsp;|&nbsp; <a href="#how-it-works">How it works</a> &nbsp;|&nbsp; <a href="#get-access">Get access</a></p>

A brand that sells in three marketplaces has three panels, three sets of numbers and one question every morning: **which problem do I fix first?**

E-commerce Desk puts the three accounts on one screen, ranks today's problems by estimated daily loss, and drafts the next step with its evidence attached. The manager approves, edits or rejects it.

![The daily report with the assistant open](assets/panel-copilot.jpg)

<sub>All pictures use a sample brand and sample data.</sub>

## What it does

| | |
|---|---|
| **Decision inbox** | Stock-outs, over-cap discounts and ad problems in one list, the most expensive first |
| **Drafts with evidence** | Each suggestion shows what was seen, where, when, and how the loss was estimated |
| **Manager's assistant** | Ask in Persian. The answer lists its evidence, anything that contradicts it, and what data is missing |
| **Budget allocation** | Splits a media budget across platforms in three scenarios: conservative, balanced, aggressive |
| **Media plan** | Compares sliders, carousels, store banners and search keywords, then picks the best mix within the budget |
| **Promotion tracking** | Every discount, its history, and whether it is above the approved cap |
| **Market watch** | Price, shelf position, banners and search rank against every rival brand, collected from public pages |
| **Product matching** | Recognises the same product under different titles in different stores |

The panel works in Persian and English, in light and dark. Drafts and the assistant are in Persian.

<details>
<summary><b>More of the panel</b></summary>

**Today's decisions**
![Decision inbox](assets/panel-inbox.jpg)

**Daily report**
![Daily report](assets/panel-dashboard.jpg)

**Budget allocation**
![Budget allocation](assets/panel-allocation.jpg)

</details>

## How it works

```mermaid
flowchart LR
    A["Account reports<br>and public store pages"] --> B["Quality check<br>bad rows set aside"]
    B --> C["Fixed rules<br>compute every number"]
    C --> D["One case<br>per problem"]
    D --> E["Agents collect evidence<br>and write a draft"]
    E --> F{"Manager"}
    F -->|approve or edit| G["Follow-up"]
    F -->|reject| H["History"]
```

Four rules hold everywhere in the product:

1. **Numbers come from code.** The language model is optional and only explains. A text with an unsourced number is thrown away.
2. **Nothing changes by itself.** E-commerce Desk never touches a price, a budget or an order.
3. **A failed page is not a solved problem.** If a store page cannot be read, the case stays open and says so.
4. **People decide.** No agent can approve its own draft or close a case.

**Built with** Python, FastAPI, SQLAlchemy, scikit-learn, React and Docker. It runs on SQLite or PostgreSQL.

## Where it stands

E-commerce Desk is a working early version.

- **Works today:** the full path from data to the manager's decision, the assistant, budget and media planning, and report import from CSV, Excel and JSON.
- **Tried on the live market:** 7 days of collection from three stores, 36,413 product observations.
- **Tested:** more than 700 automated tests.
- **Not there yet:** account sales, stock and ad figures are still sample data, and an approved draft creates a simulated referral, not a real message. Connecting a real seller account is the next step.

## Get access

The source code is private. This page is the public introduction.

1. [Open an access request](../../issues/new?template=access-request.yml) and say who you are and what you need: a demo, a pilot or a code review.
2. We reply on the request.
3. If it is approved, you get access for that purpose only.

Issues are public, so please leave out phone numbers and company secrets.

## Team

[Sobhan Jalalian](https://github.com/sobhanjalalian) builds the product: architecture, agents, data collection, budget engine and panel.
[Daniel Jaafari](https://github.com/Danieljaafari) contributed the assistant's knowledge base, the control engine and the decision-inbox interface.

---

© 2026 Sobhan Jalalian and the project contributors. All rights reserved, see [LICENSE](LICENSE). Digikala, Okala and Snapp Market are trademarks of their owners. E-commerce Desk is independent and not affiliated with them.
