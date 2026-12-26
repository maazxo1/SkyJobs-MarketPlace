<p align="center"><img src=".github/assets/logo.svg" width="96" alt="SkyJobs logo"></p>
<h1 align="center">SkyJobs</h1>
<p align="center">A freelance marketplace where every freelancer gets one bid per job, so it had better be a good one.</p>
<p align="center"><a href="https://sky-jobs-market-place.vercel.app"><b>Open the live site</b></a></p>

![Browsing open briefs](.github/assets/screens/briefs.png)

On most freelance sites, a client posts a job and wakes up to eighty copy-pasted proposals. SkyJobs blocks that in the database: `(job_id, freelancer_id)` is unique, so a second bid on the same brief cannot be saved. The client can answer a bid with a counter-offer, and accepting one writes the contract and opens the order.

The harder part was everything after that. Work arrives late, clients ask for a fourth revision, people disagree about what was promised. Most of the backend exists to handle those days fairly.

The API sleeps when nobody is using it, so the first page of the live site can take a minute to fill in.

## <img src=".github/assets/rules.svg" width="22" align="center" alt=""> House rules

These are enforced by the server, not just shown in the interface.

| Situation | What happens |
|---|---|
| A bid is accepted | The amount is held in an escrow ledger and the order opens |
| The client goes quiet after a delivery | The order completes by itself after 3 days |
| The order completes | 10% goes to the platform, and the rest clears after 7 days |
| Both sides leave a review | Neither can read the other's until both are in, or 14 days pass |
| An order runs overdue | The freelancer loses 10 trust points; on-time work earns 5 |
| There is a dispute | Both sides submit evidence, then an admin splits the money by percentage |

Trust points place each account on a ladder: suspended, new, verified, trusted, top.

## <img src=".github/assets/look.svg" width="22" align="center" alt=""> A look around

| An order, from the client's side | The admin control room |
|---|---|
| ![Order page](.github/assets/screens/order.png) | ![Admin panel](.github/assets/screens/admin.png) |
| **A freelancer's profile** | **The front page** |
| ![Freelancer profile](.github/assets/screens/profile.png) | ![Landing page](.github/assets/screens/landing.png) |

The people and companies in these screenshots come from the seed data.

## <img src=".github/assets/how.svg" width="22" align="center" alt=""> How an order moves

```mermaid
stateDiagram-v2
    [*] --> awaiting_start: bid accepted
    awaiting_start --> in_progress: freelancer starts
    in_progress --> delivered: work submitted
    delivered --> completed: approved, or 3 days pass
    delivered --> revision_requested: client asks for changes
    revision_requested --> delivered: resubmitted
    in_progress --> in_dispute: someone objects
    delivered --> in_dispute
    in_dispute --> resolved: admin splits the money
    resolved --> [*]
    completed --> [*]
```

Deadline extensions and cancellations are requests that the other side has to answer. Fourteen scheduled jobs in [`Backend/src/jobs`](Backend/src/jobs/index.js) handle the timed work: expiring bids, completing quiet orders, clearing payouts, sending reminders and adjusting trust scores.

The frontend is React 19 with Vite and Tailwind. The API is Express 5 on PostgreSQL through Knex, with Joi checking every request body and Socket.IO carrying order messages and notifications.

## <img src=".github/assets/start.svg" width="22" align="center" alt=""> Run it locally

You need Node 18 or newer and PostgreSQL.

```bash
git clone https://github.com/maazxo1/SkyJobs-MarketPlace.git
cd SkyJobs-MarketPlace
npm install && npm run install:all

cp Backend/.env.example Backend/.env      # add your database password and a JWT secret
cp Frontend/.env.example Frontend/.env

createdb skyjobs
npm run migrate --prefix Backend
npm run seed --prefix Backend             # demo users, briefs and orders

npm run dev                               # API on :5000, app on :5173
```

## <img src=".github/assets/config.svg" width="22" align="center" alt=""> Settings

| Variable | Needed? | What it is for |
|---|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | locally | PostgreSQL connection |
| `DATABASE_URL` | when hosted | One connection string that replaces the five above |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | yes | Sign-in tokens; use at least 32 random characters |
| `CLIENT_URL` | yes | The frontend's address, for CORS |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | for uploads | Where files are stored |
| `RESEND_API_KEY`, `EMAIL_FROM` | for email | Outgoing mail |
| `VITE_API_URL` | frontend | Address of the API, ending in `/api/v1` |

## <img src=".github/assets/api.svg" width="22" align="center" alt=""> The API in brief

Everything lives under `/api/v1`. The route files in [`Backend/src/routes`](Backend/src/routes) are the full reference.

| Area | Main routes |
|---|---|
| Accounts | `POST /auth/register`, `POST /auth/login`, `GET /auth/me` |
| Briefs | `GET POST /jobs`, `GET PUT DELETE /jobs/:id`, `GET /jobs/:id/bids` |
| Bids | `GET POST /bids`, `PATCH /bids/:id/accept`, `PATCH /bids/:id/reject`, `POST /bids/:id/counter` |
| Orders | `POST /orders/:id/` followed by `start`, `deliver`, `approve`, `request-revision`, `cancel` or `dispute` |
| Disputes | `POST /disputes/:id/` followed by `respond`, `evidence`, `messages`, `withdraw` or `resolve` |

## <img src=".github/assets/data.svg" width="22" align="center" alt=""> Good to know

- **No real money moves.** Escrow, fees and payouts are recorded in a ledger. A payment provider would plug in there.
- The seed data includes an admin account with a password that anyone can read in this repository. Don't run the seeds on a public server.

## <img src=".github/assets/deploy.svg" width="22" align="center" alt=""> Hosting

The live site runs the frontend on Vercel (root directory `Frontend`). For the API, use any Node host with root directory `Backend`, build command `npm install && npm run migrate` and start command `npm start`. Set `CLIENT_URL` to the frontend's address, or the browser will block its requests.

Built by Group 02 for a Web Engineering course.
