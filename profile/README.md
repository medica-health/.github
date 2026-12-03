# MediCare · medica-health

**MediCare** is an online doctor appointment system. Patients find doctors near them, book, cancel and reschedule appointments, and keep their prescriptions in one place. The back end is a set of **Spring Boot microservices** behind one API gateway.

![Repositories](https://img.shields.io/badge/repositories-8-blue)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.2-6DB33F?logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)

```
                    ┌──────────────────────┐
                    │  client-side :3000   │  Next.js · React
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │  api-gateway :8080   │  Spring Cloud Gateway
                    │  JWT check · routing │  CORS · rate limits
                    └──────────┬───────────┘
                               │
     ┌─────────────────┬───────┴─────────┬─────────────────────┐
     │                 │                 │                     │
┌────▼─────────┐ ┌─────▼────────┐ ┌──────▼────────────┐ ┌──────▼──────────────┐
│ auth-service │ │ user-service │ │ clinic-doctor-    │ │ appointment-service │
│ :8081        │ │ :8082        │ │ service :8083     │ │ :8084               │
└──────────────┘ └──────────────┘ └───────────────────┘ └──────────┬──────────┘
                                                                   │ internal API
                                                        ┌──────────▼───────────┐
                                                        │ notification-service │──▶ Resend · Twilio
                                                        │ :8085                │
                                                        └──────────────────────┘

  Shared infrastructure:  PostgreSQL 16 + PostGIS (one schema per service)  ·  Redis 7
```

## Repositories

Each service is its own repository:

| Repository | Port | What it does |
|---|---|---|
| [`client-side`](https://github.com/medica-health/client-side) | 3000 | Next.js web app for patients, doctors and admins. Calls only the gateway |
| [`api-gateway`](https://github.com/medica-health/api-gateway) | 8080 | The single entry point: verifies JWTs, routes `/api/**` to the services, CORS and rate limits (Redis) |
| [`auth-service`](https://github.com/medica-health/auth-service) | 8081 | Accounts and authentication. Owns the `auth` schema and is the only service that issues JWTs |
| [`user-service`](https://github.com/medica-health/user-service) | 8082 | Patient and doctor profiles, receptionist and admin user management. Owns `users` |
| [`clinic-doctor-service`](https://github.com/medica-health/clinic-doctor-service) | 8083 | Clinics, doctors, working hours, free slots and "near me" search (PostGIS). Owns `clinics` |
| [`appointment-service`](https://github.com/medica-health/appointment-service) | 8084 | Booking, cancelling and rescheduling, slot holds (Redis) and prescriptions. Owns `appointments` |
| [`notification-service`](https://github.com/medica-health/notification-service) | 8085 | Email (Resend) and SMS (Twilio) and reminders. Internal only. Owns `notifications` |
| [`.github`](https://github.com/medica-health/.github) | — | This profile, the PR template and the full-stack `docker-compose.yml` |

> `express-api`, `receptionist` and MongoDB are no longer part of MediCare. Those repositories are kept only for reference and will be archived.

### How the services fit together

- Every back-end service is **Spring Boot 4.2 on Java 21** and owns **one Postgres schema**, migrated by its own Flyway scripts. A service never reads another service's tables; it calls that service's API.
- `auth-service` signs JWTs (`sub`, `email`, `name`, `role`). The gateway and the other services only verify them.
- Services call each other on `/api/internal/**` with the shared `API_KEY` in the `X-Api-Key` header. The gateway never routes those paths.
- Redis holds slot holds, the free-slot cache and rate limits. It is never the source of truth: Postgres re-checks every booking.

| Gateway path | Service |
|---|---|
| `/api/auth/**` | `auth-service` |
| `/api/users/**`, `/api/patients/**` | `user-service` |
| `/api/clinics/**`, `/api/doctors/**` | `clinic-doctor-service` |
| `/api/appointments/**`, `/api/prescriptions/**` | `appointment-service` |

## Quick start

**Prerequisites:** Git and Docker with Compose v2.

Clone the repositories side by side into one folder, which the Compose file expects:

```bash
mkdir medicare && cd medicare

for repo in .github client-side api-gateway auth-service user-service \
            clinic-doctor-service appointment-service notification-service; do
  git clone https://github.com/medica-health/$repo.git
done
```

Then start the whole stack from that folder:

```bash
docker compose -f .github/docker-compose.yml --project-directory . up --build
```

| Service | URL |
|---|---|
| Web app | http://localhost:3000 |
| API gateway | http://localhost:8080/api/health |
| Individual services | http://localhost:8081 … 8085 (`/actuator/health`) |
| PostgreSQL + PostGIS | `localhost:5432` |
| Redis | `localhost:6379` |

Put `RESEND_API_KEY` and the `TWILIO_*` variables in a `.env` file in that folder to send real email and SMS; without them, notifications are only logged. Stop the stack with `down`; add `-v` to also delete the database volume.

### Running one service on its own

Start only the databases, then run the app you're working on:

```bash
docker compose -f .github/docker-compose.yml --project-directory . up -d postgres redis
```

| Repository | Needs | Commands |
|---|---|---|
| `client-side` | [Bun](https://bun.sh) 1.3+ | `bun install` → `bun dev` |
| any Spring service | JDK 21 | `./mvnw spring-boot:run` (Windows: `mvnw.cmd`) |

Each repository's README covers its own configuration.

## API conventions

Every service answers `GET /` with `{ "message": "Running" }`, `GET /api/health` with the status of its dependencies, and `/actuator/health/{liveness,readiness}` for probes. Responses share one envelope:

```json
{
  "success": true,
  "message": "API is running successfully",
  "data": { "...": "..." },
  "timestamp": "2026-11-22T10:00:00.000Z"
}
```

Errors use the same envelope with `"success": false`.

## Contributing

Every change goes through a pull request; nobody pushes directly to `main`.

### 1. Pick up the work

Open or pick an issue in the repository you'll change and assign it to yourself, so others know it's taken.

### 2. Pull the latest `main`

```bash
cd appointment-service      # the repository you're working in
git checkout main
git pull origin main
```

### 3. Create a new branch

Branch from the updated `main`. Use a prefix, the issue number and a short description:

```bash
git checkout -b feature/12-user-login
```

| Prefix | Use for |
|---|---|
| `feature/` | new functionality |
| `fix/` | bug fixes |
| `chore/` | dependencies, config, tooling |
| `docs/` | documentation only |
| `refactor/` | code changes with no behaviour change |

### 4. Make your changes

- Keep a branch to one topic. Smaller PRs get reviewed faster.
- Stay inside your service: only touch its own schema, and get other data through the owning service's API.
- A new public endpoint also needs a route in `api-gateway`; service-to-service endpoints go under `/api/internal/**`.
- Never commit `.env` files or other secrets.

Run the checks for the repository you changed:

| Repository | Commands |
|---|---|
| `client-side` | `bun run lint` and `bun run build` |
| any Spring service | `./mvnw test` |

### 5. Commit

Write a short summary line in the imperative mood, and reference the issue:

```bash
git status                  # see what changed
git add <files>
git commit -m "Add login endpoint" -m "Refs #12"
```

### 6. Stay up to date with `main`

If `main` has moved on while you were working, rebase your branch onto it:

```bash
git fetch origin
git rebase origin/main
# fix any conflicts, then:
git add <files>
git rebase --continue
```

### 7. Push your branch

The first push creates the branch on GitHub and links it to your local branch:

```bash
git push -u origin feature/12-user-login
```

After that, a plain `git push` is enough. If you rebased a branch you had already pushed:

```bash
git push --force-with-lease
```

Only force-push your **own** feature branch, never `main`.

### 8. Raise the pull request

**On GitHub:** open the repository, click **Compare & pull request** on the banner for your branch, set the base to `main`, and click **Create pull request**.

**Or from the terminal** with the [GitHub CLI](https://cli.github.com):

```bash
gh pr create --base main --fill          # add --draft if it isn't ready for review
```

Fill in the [PR template](https://github.com/medica-health/.github/blob/main/PULL_REQUEST_TEMPLATE.md):

- **What** changed and **why**
- **How to test** it
- `Closes #12` to link and auto-close the issue
- Screenshots for UI changes
- Links to related PRs in other repositories, if the change spans several

### 9. Review and merge

- Request at least **one reviewer**. Answer every comment with a fix or a reply.
- Push follow-up commits to the same branch; the PR updates automatically.
- Once it's approved and CI passes, use **Squash and merge** and delete the branch.

Then clean up locally:

```bash
git checkout main
git pull origin main
git branch -D feature/12-user-login     # -D because squash merges aren't seen as merged by Git
```

## Tech stack

| Layer | Technology |
|---|---|
| Web app | Next.js 16, React 19, TypeScript, Tailwind CSS v4, Bun |
| Gateway | Spring Cloud Gateway, Spring Security |
| Services | Spring Boot 4.2, Java 21, Spring Data JPA, Flyway, Spring Security, Maven |
| Data | PostgreSQL 16 + PostGIS, Redis 7 |
| Notifications | Resend (email), Twilio (SMS) |
