# Delivery Planner

A simple tool to help plan project delivery within dynamic teams, built with Timefold Solver.


<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/screenshots/plan.png">
  <img src="docs/screenshots/hero.gif" alt="Animation in five steps: add teams and their sizes; add projects with priorities and deadlines; add tasks, each with its effort, the most people on it at once, how much of it can be split between them, and what it waits for; click Plan; see that everything is done on Mar 19 with both deadlines met, who works on what and when, and how busy each team is.">
</picture>

<sub>Enter your teams, projects and tasks, click **Plan**, and get a schedule with finish dates.</sub>

It answers questions like:

- **When can we realistically deliver?** Each project's finish date, based on the estimates and the team as it grows.
- **Where would more people help?** How many people to add, in which team, and which projects finish sooner.
- **What happens if priorities change?** Which deliveries move, and by how much.

### What-if scenarios

Add up to 4 scenarios per plan with different team sizes, estimates, priorities or deadlines, and compare finish dates and missed deadlines side by side.

#### Sample: What if we add one more developer?

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/screenshots/hero.png">
  <img src="docs/screenshots/what-if.gif" alt="Animation: a scenario adds one developer to the same plan and is planned again. Everything is done on Mar 8 instead of Mar 19, 9 working days earlier, and all four projects finish sooner. The timeline shows every task before and after, and the Dev team goes from 82% to 68% busy.">
</picture>

<sub>Same plan, one more developer: everything is done 9 working days earlier.</sub>

See [sample use cases](#sample-use-cases).

## Prerequisites

| Install | Why | Check |
|---|---|---|
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine with Compose) | Runs the database, API and UI | `docker compose version` |
| `make` | Runs the commands below. Already on macOS and Linux. Without it, run `docker compose --profile dev up` instead of `make dev`. | `make --version` |

## Quick start

```bash
make dev
```

Open http://localhost:55173. The UI is ready when the API logs `Listening on: http://0.0.0.0:8080`.

The first start adds **Sample roadmap** and plans it, so you can look around straight away.

To plan your own work:

1. Click **New plan**.
2. On **Setup**, fill in teams, projects and tasks.
3. Click **Plan** (between **Setup** and **Schedule**). The timeline appears under **Schedule**.

| Command | What it does |
|---|---|
| `make dev` | Starts everything, with hot reload |
| `make stop` | Stops everything (your data stays) |
| `make sample` | Adds another copy of the sample plan (the app must be running) |
| `make test` | Runs the backend tests (needs `make dev` running, for the database) |

## How the planner decides

The planner uses [Timefold Solver](https://github.com/TimefoldAI/timefold-solver) to try many ways of assigning people to tasks, and keeps the best plan it finds. A plan is better if it has, in this order:

1. **Fewer late days.** Every deadline counts, so a P2 deadline can push a P1 project later.
2. **Higher priorities done sooner.** P1 projects finish as early as possible, then P2, down to P5.
3. **Everything done sooner.**

Good to know:

- **Only working days count** (Monday to Friday). A task starts once the tasks it waits for are done and its "not before" date has passed.
- **More people isn't twice as fast.** By default 80% of a task can be split between people, so 20 person-days with 2 people take 12 days, not 10. This follows [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law).
- **Planning again never makes it worse.** With the same inputs, the solver starts from the previous plan.
- **It searches for up to 30 seconds**, and stops after 10 seconds without improvement. To change this, set `SOLVER_TIME_LIMIT` and `SOLVER_UNIMPROVED_LIMIT` in `.env` (copy `.env.example`) and run `make dev` again.


## Sample Use Cases

Three questions from the **Sample roadmap** that `make dev` adds on first start, and how the planner answers them.

### When will we deliver all projects, and what's holding us back?

![Base schedule: everything done Mar 19, 2027 with 2 of 2 deadlines met, and the By team view showing Dev busy almost every day while PO and QA have spare capacity.](docs/screenshots/team-load.png)

**Mar 19, 2027, with both deadlines met. Dev is the bottleneck:** 82% busy until everything is done, while PO (17%) and QA (29%) have room to spare.

### Where would one more FTE help?

![Overview of Base, +1 Dev, +1 QA and Billing first: finish dates, deadlines met, each project's finish per scenario, and each team's load.](docs/screenshots/overview.png)

**Add a developer, not a tester.** +1 Dev finishes everything 9 working days earlier. +1 QA leaves the finish date unchanged, because QA was never the constraint.

### What if Billing module is prioritized?

![Billing first compared with Base: Billing finishes 26 working days earlier while the Customer portal relaunch finishes 21 working days later.](docs/screenshots/priorities.png)

**Billing finishes 26 working days sooner, and the Customer portal relaunch slips 21 days.** The portal still meets its May deadline, so the swap is safe.

## Development

| What | Where |
|---|---|
| UI (Vite, hot reload) | http://localhost:55173 |
| API (Quarkus dev mode) | http://localhost:58080/api/scenarios |
| Java debugger | localhost:55005 |
| Postgres | localhost:55432 (user and password `planner`) |

- Edits in `backend/` and `frontend/` show up without restarting.
- If the UI misses file changes, set `VITE_USE_POLLING=true` in `.env`.
- All ports can be changed in `.env` (see `.env.example`).
- The UI says *plan* and *scenario*; the code and API say `scenario` and `alternative`.
- A production image (UI and API in one) is drafted in `Dockerfile` but not finished.
- CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs the backend tests and the frontend build, scans the repo and the production image with [Trivy](https://trivy.dev) (fails on fixable HIGH/CRITICAL findings), and smoke-tests that image against Postgres, including a plan run.


## License

[MIT](LICENSE)
