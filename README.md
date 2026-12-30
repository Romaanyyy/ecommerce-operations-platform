# E-commerce Intelligence & Operations Platform

**English** · [العربية](README.ar.md)

One place to run an online business that sells several brands, in several countries, on several channels.
Sales, stock, orders, invoices and ads come together in one app, so a team can see what happened and what to do next.

Designed and created by [Romaanyyy](https://github.com/Romaanyyy). Presented to the company Sekem.

> **Every number, brand and person in these pictures is made up.** They come from a demo copy of the app. This repository
> explains the project and holds no source code.

![Sign-in page of the demo](images/sign-in.png)

## Why it matters

An e-commerce team usually works in many separate places: one screen for each store, another for ads, a warehouse system,
invoices in an inbox, and spreadsheets to join them. That costs time and hides problems.

| Without it | With it |
|---|---|
| Each store and currency is checked on its own | One total in US dollars, with every currency under it |
| The ad platform says how well its ads did | Its claim stands beside what the store really sold |
| A product runs out and nobody noticed | An alert says what will run out and how much to order |
| Invoices are compared with orders by hand | The order, the goods received and the invoice are matched line by line |
| Everyone sees everything, or nothing | Each account opens only its own pages, countries and warehouses |

## What it does

### Overview
The day in one page: revenue, orders, stock value, and a list of what needs action, the most urgent first.

![Overview](images/overview.png)
![Revenue by day and what needs action](images/overview-actions.png)

### Sales
Net sales by market, channel, brand and product, compared with the period before and with last year.

![Sales](images/sales.png)

### Digital marketing
Spend and results of every campaign, beside the real sales of the store. Ads are ranked, and the weak ones are listed for review.

![Digital marketing](images/marketing.png)
![The ten best ads and the ads to review](images/marketing-2.png)

### Inventory
Stock in every warehouse and marketplace, its value, what is running low and what is not moving.

![Inventory](images/inventory.png)

### Orders
Every order with its status, where it came from, and which ones are late, cancelled or returned.

![Orders](images/orders.png)

### Invoices
Supplier and customer invoices in one list. A name that is not recognised, or a quantity that does not agree, waits for a person.

![Invoice center](images/invoices.png)

### Procurement
What to order again, how much and from whom, worked out from the speed of sales and the supplier's delivery time.

![Procurement](images/procurement.png)

### Insights and assistant
What changed and what to do about it, and whether a new customer order can be sent in full. Questions can be asked in Arabic or English.

![Insights and order check](images/ai.png)
![The assistant answering a question](images/assistant.png)

### Automation and team
The state of every data source and its last read, and a task board for the team.

![Automation center](images/automation.png)
![Team workspace](images/team.png)

## How it works

```mermaid
flowchart LR
  A[Online stores] --> D[Daily automations]
  B[Ad platforms] --> D
  C[Warehouses, marketplaces and invoices] -.-> D
  D --> E[(One database)]
  E --> F[Access rules per account]
  F --> G[The app]
```

1. Automations read each source on a schedule.
2. The readings are kept in one database, where names and codes are matched to the same product.
3. The database checks what the account may see before any number is sent.
4. The app shows the numbers, the comparison and the next step.

Built with Next.js, FastAPI, Supabase (PostgreSQL) and n8n.

## Where it stands

| Part | State, December 2026 |
|---|---|
| Sales and digital marketing | Working on real data |
| Accounts and access per person | Working |
| Inventory | Being connected to real data |
| Orders, invoices, procurement, team | Designed and shown here on demo data; real sources come next |
| Insights and assistant | Prepared answers in the demo; an AI model comes next |

## Rights

© 2026 Romaanyyy. All rights reserved. Product and company names belong to their owners.
