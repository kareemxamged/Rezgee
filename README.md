# Rezgee

An Islamic matrimony platform in Arabic and English, live at **[rezgee.com](https://rezgee.com)**. The first version is from July 2025.

![Rezgee home page in English](images/home.webp)

I built it, from the database to the screens. This page is written for someone who wants to see how I work: what I used, why I chose it, and how the parts fit together. The source code stays private because Rezgee is a running product and people share very personal details on it.

## What people do on it

Members write a profile, search with filters, like each other and chat live. A member can link an account for a parent or relative, who joins in with their own login. Paid plans have daily limits, and an admin runs the members, articles, plans, newsletters and identity checks from one panel.

## What I used, and why

| Part | Tool | Why this one |
|---|---|---|
| Screens | React 19, TypeScript, Vite | A profile has dozens of optional fields. Types tell me which one I forgot before a member finds out. |
| Data, login and live chat | Supabase (PostgreSQL) | Chat, accounts and access rules sit in one place, so there is one backend to look after. |
| Access rules | Row Level Security | The rule is written next to the data it protects. The database history holds 59 migration files. |
| Two languages | i18next | Each language has its own address, `/ar` and `/en`, so a shared link opens in the language it was sent in. |
| Forms | React Hook Form and Zod | Long forms, with every field checked before it is sent. |
| Payments | Telr, PayTabs, bank transfer | Members can pay by card, or send a transfer that an admin confirms. |
| Payment server | A small Node.js service | Telr takes live requests only from a fixed address, so this service sits on a server and talks to it. |

## Three decisions I would talk about in an interview

**Family is part of the product.** In many homes a parent has a say in the marriage. Sharing one password between two people was the easy answer and a bad one. So a relative gets a separate account, and the link starts working only after it is approved.

**A person checks the documents.** Members can upload papers to show who they are. An admin reads them and approves the badge by hand.

**Arabic was not added at the end.** The pages and the members' area were laid out for right to left and left to right from the start.

![Rezgee in Arabic](images/arabic.webp)

## In this repository

- [`structure/folders.md`](structure/folders.md): how the project is organised.
- [`structure/flows.md`](structure/flows.md): two journeys drawn step by step, linking a relative and getting the badge.

If you are hiring and want to see the code itself, write to me and I will open it on a call.

Kareem Amged, [kareemamgad.com](https://kareemamgad.com), kareem@kareemamgad.com
