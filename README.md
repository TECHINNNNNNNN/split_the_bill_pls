# PlaDukKhlongToei

**Real-time, collaborative bill splitting, designed for Thai users.** Live at [pladuk.online](https://pladuk.online).

The whole table opens one link and splits the bill together. Every tap shows up on every phone at once, like a shared FigJam board, so nobody stands outside the restaurant waiting while one person types everything in. A table finishes in a minute or two instead of ten. Friends need only the link: no account, no app.

| Share one link | Everyone edits live | Fair split with VAT |
|:---:|:---:|:---:|
| <img src="docs/screenshots/01-room.jpg" width="240" alt="Room screen with a QR code and three members joined" /> | <img src="docs/screenshots/02-bill.jpg" width="240" alt="Bill editor with scanned dishes, who shares each dish, and another member's live cursor" /> | <img src="docs/screenshots/03-totals.jpg" width="240" alt="Service charge, VAT, total and what each person pays" /> |
| **Pay by PromptPay QR** | **Track who has paid** | **All settled** |
| <img src="docs/screenshots/04-pay.jpg" width="240" alt="A friend's screen with a PromptPay QR for their exact share" /> | <img src="docs/screenshots/05-tracking.jpg" width="240" alt="The payer's tracking screen with unpaid, claimed and confirmed members" /> | <img src="docs/screenshots/06-settled.jpg" width="240" alt="All settled screen" /> |

One person scans the receipt and the app reads every dish, VAT and service charge. Each person picks what they ate and pays their exact share by PromptPay QR. The app checks the transfer slip and reminds late payers on LINE.

We built it as a team of seven for the Software Engineering capstone at Chulalongkorn University (ISE), from February to May 2026. I was the lead developer: I designed the architecture and wrote the frontend, backend and deployment, 570+ commits in the ten weeks of the capstone.

## Why we built it

The idea came from eating out with friends. A restaurant bill has VAT and service charge on top, and people eat different dishes, so an equal split is rarely fair. Someone ends up with a calculator and a long LINE thread.

The existing options didn't fit how we actually pay. Some need every friend to install an app or make an account. Some only work inside a LINE group. We wanted one link that works anywhere, and no login for friends.

## How it works

1. The payer takes a photo of the receipt, or just says the order out loud. The app reads every dish, the quantities, VAT, service charge and discounts.
2. The payer shares one link.
3. Everyone opens it and picks what they ate, at the same time, on the same bill.
4. Each person sees their share with VAT and service charge already included, and pays by PromptPay QR.
5. The app checks the transfer slip and marks the payment. People who haven't paid get a reminder.

## Real-time collaboration (the hard part)

The hardest part was making the bill live. If one person has to enter everything, everyone else waits. So the whole table had to be able to work on the same bill at the same moment without ending up with different versions of it.

- **One live room per bill.** Each bill has its own WebSocket room (`apps/party`, PartyServer on Cloudflare Workers). The room holds the current state of the bill: sections, items and who shares each item.
- **The server is the single source of truth.** Phones never send their own copy of the bill. They send small intents such as "add this item" or "give Mint one more share". The room applies them one at a time and broadcasts the new state to everyone, so two people editing at once can't leave the table with different bills.
- **Presence and live cursors.** You see who else is in the bill and where their cursor is.
- **Late joiners catch up at once.** A phone that connects halfway through gets the full current state on connect.
- **The API talks to the room too.** When the backend finalizes a bill or confirms a payment, it pushes that event into the room with a shared secret, and every phone moves to the next screen together.
- **Locking.** Once the payer finalizes, the room rejects further edits until the bill is reopened.

Third-party login and LINE notifications were also hard, mostly because the documentation is thin.

## Features

- **Receipt scanning.** A vision model turns a receipt photo into items, quantities and prices, and detects VAT, service charge and discounts.
- **Voice input.** Describe the order in Thai, English or a mix. The audio is transcribed and parsed into the same structure as a scanned receipt.
- **Real-time bill.** Everyone edits the same bill at once over WebSockets. A dish can be shared between people in unequal portions.
- **Split calculation.** VAT, service charge and discounts are distributed in proportion to what each person ate. The calculation lives in one shared package, so the preview in the browser and the final numbers on the server can't disagree. It has unit tests.
- **PromptPay QR.** Each person gets a QR code for their exact amount. It works with every Thai bank.
- **Slip verification.** The app reads the QR on the transfer slip and confirms the amount through a verification API. If that fails, the payer can confirm by hand.
- **Reminders.** A scheduler sends reminders to people who haven't paid, through LINE first and web push as a fallback.
- **Login for the payer.** Google, GitHub, Discord, GitLab or LINE. The app also runs inside LINE through LIFF.
- **Insights.** A spending dashboard, plus an assistant that answers questions about your own bills. Its SQL is restricted to `SELECT`, runs as a read-only database role with a timeout, and can only see three views.

## Architecture

A TypeScript monorepo (pnpm and Turborepo).

| Path | What it is |
|---|---|
| `apps/web` | Next.js frontend |
| `apps/server` | Hono API on Node.js, Drizzle ORM, PostgreSQL on Neon, better-auth. A second process runs the reminder scheduler. |
| `apps/party` | Real-time server (PartyServer on Cloudflare Workers) that holds the live state of each bill |
| `packages/shared` | Zod schemas and the split calculation, used by both web and server |

The database has 17 tables and three read-only views. The schema diagram is in [`docs/schema-diagram.png`](docs/schema-diagram.png).

The API runs on Fly.io in Singapore as two processes from one image: the HTTP server and the reminder scheduler. Keeping them apart means a busy reminder run can't slow down user requests.

## Running it locally

```bash
pnpm install
pnpm dev      # web on :3000, plus the API and the real-time server
pnpm test
```

You need a PostgreSQL database and your own keys for the services the app talks to: the login providers, LINE, the vision and transcription models, slip verification and web push. The variable names are read in `apps/server/src` and `apps/web`. I haven't written a one-command setup yet.

## More

- [`pladukPRD.md`](pladukPRD.md): the product requirements document we wrote before coding
- [`way-of-work.md`](way-of-work.md): how the team used branches, issues and pull requests

## Team

Seven students from Chulalongkorn University ISE. I led development. The rest of the team worked on receipt and slip reading, design, testing, reports and user research.
