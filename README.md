# PlaDukKhlongToei

A bill-splitting web app designed for Thai users. One person scans the receipt, everyone at the table picks what they ate, and each person pays their share by PromptPay QR. Friends only need the link. They don't need an account or an app.

We built it as a team of seven for the Software Engineering capstone at Chulalongkorn University (ISE), from February to May 2026. I was the lead developer: I designed the architecture and wrote the frontend, backend and deployment.

> **Status:** the app ran in production for the capstone and demo day. The backend is switched off right now to save hosting costs, so there is no live demo at the moment.

## Why we built it

The idea came from eating out with friends. A restaurant bill has VAT and service charge on top, and people eat different dishes, so an equal split is rarely fair. Someone ends up with a calculator and a long LINE thread.

The existing options didn't fit how we actually pay. Some need every friend to install an app or make an account. Some only work inside a LINE group. We wanted one link that works anywhere, and no login for friends.

## How it works

1. The payer takes a photo of the receipt, or just says the order out loud. The app reads every dish, the quantities, VAT, service charge and discounts.
2. The payer shares one link.
3. Everyone opens it and picks what they ate, at the same time, on the same bill.
4. Each person sees their share with VAT and service charge already included, and pays by PromptPay QR.
5. The app checks the transfer slip and marks the payment. People who haven't paid get a reminder.

## The hard part

The hardest part was the user experience, which surprised me. If one person has to enter everything, everyone else stands outside the restaurant waiting. So the bill is real-time: the whole table works on it at once, like a shared board, and every change shows up on every phone. That is what `apps/party` is for.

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
| `apps/party` | PartyKit server that holds the live state of each bill |
| `packages/shared` | Zod schemas and the split calculation, used by both web and server |

The database has 17 tables and three read-only views. The schema diagram is in [`docs/schema-diagram.png`](docs/schema-diagram.png).

The API ran on Fly.io in Singapore as two processes from one image: the HTTP server and the reminder scheduler. Keeping them apart means a busy reminder run can't slow down user requests.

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
