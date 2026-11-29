# 0001. Java and Angular modular monolith, self-hosted on Proxmox

Date: 2026-11-27
Status: accepted

## Context

The brief: an internal tool for the housekeeping and reception teams, tier 1, with a daily cleaning plan and a future Opera integration. Three bounded contexts (`docs/context-map.md`). Java with Angular is chosen to diversify the portfolio toward the most common stack in the local job market. Hosting must cost nothing, and the app must stay up because the plan is generated every morning.

## Decision

| Area          | Choice                                                                                        |
| ------------- | --------------------------------------------------------------------------------------------- |
| Backend       | Java 25 (LTS), Spring Boot 4.2, Maven                                                         |
| Frontend      | Angular 22, Node 24 (LTS), npm                                                                |
| Database      | PostgreSQL 18, migrations with Flyway                                                         |
| Architecture  | Modular monolith: one Spring app, one package per bounded context, layers from `ddd.md`       |
| Repo layout   | One repository: `backend/`, `frontend/`, `compose.yaml` for local and deployed runs           |
| Tests         | JUnit 5, ArchUnit, Testcontainers (real PostgreSQL), Playwright for end to end                |
| Opera         | A port in Front office with a fake adapter until a real integration is needed                 |
| Route planner | Plain Java greedy planner behind a port; a solver library only if R-HK-003 shows it is needed |
| Hosting       | A VM on the home Proxmox server running Docker Compose, published through a Cloudflare Tunnel |

## Options considered

- Spring Boot 4.1: rejected, open-source support ends July 2027; 4.2 runs to the end of 2027.
- PostgreSQL 19: rejected for now, released five days before this decision; upgrade later.
- Angular 23: not available; it is planned for about June 2027 after the move to one major a year, and Angular 22 has 24 months of support.
- Gradle: rejected, Maven is more common locally and its build is declarative.
- Microservices: rejected, three contexts do not justify separate deployments.
- Render or Railway free tier: rejected, free services sleep when idle and the free database expires.
- Oracle Cloud Always Free VM: kept as the fallback if the home server is not reachable enough; the same Compose file runs there.
- Paid VPS: rejected, costs money for no gain over Proxmox at this stage.
- Opening a port on the home router: rejected, the tunnel needs no inbound port and hides the home IP.

## Consequences

- Hosting is free; uptime depends on the home server and its internet line.
- A stable public URL needs a domain managed by Cloudflare (about 10 euros a year); without one, only a temporary tunnel URL.
- The Proxmox VM is isolated from the home network and holds only made-up data.
- Revisit hosting if the app gets real users (tier 2) or the home server proves unreliable.
- JDK 25 and Node 24 are set up at runbook C1, on the host or in containers; C1 also adds `backend/pom.xml` and `frontend/package.json` to `permissions.ask`.
