# Catalyst

**Find the smallest useful contribution to a community project.**

Catalyst turns a community plan into an inspectable constraint model. Organizers review roles, supplies, time, and requirements, then run a deterministic solver to see what is feasible, what is missing, and which proposed contribution would close the gap.

[Live workspace](https://catalyst-luiscontrerasus-glitch.vercel.app/) · [Video walkthrough](https://youtu.be/8FPt2KOD-jI) · [Architecture](docs/ARCHITECTURE.md) · [Solver evaluation](docs/evaluations/solver-latest.md)

![Catalyst workspace showing an analyzed project plan](docs/screenshots/jakarta/after/workspace-desktop.jpg)

## Try it

Open a fictional project and inspect its feasibility result. Preview a suggested repair, then apply it to see the constraint that changes. A shared room lets invited contributors add their own availability, skills, or supplies. The organizer controls project requirements and invitations.

## Implementation

```mermaid
flowchart LR
    A["Manual plan or optional Gemini draft"] --> B["Organizer review"]
    B --> C["Typed constraint model"]
    C --> D["Exact search"]
    D --> E["Independent certificate verification"]
    E --> F["Explain result and bounded repair options"]
    G["Invited room contributions"] --> C
```

The solver, certificate verifier, bounded repair search, optional AI drafting, room reducer, and interface are separate modules. Gemini drafts structured proposals for review. A proposal must be approved before it becomes solver input. Shared rooms use revision checks and retry deduplication, with local SQLite or managed libSQL storage. [AI design and disclosure](docs/AI_DISCLOSURE.md) · [Deployment](docs/DEPLOYMENT.md)

## Evidence and limitations

| Archived solver check | Result |
| --- | ---: |
| Defined scenario outcomes | 19/19 |
| Seeded comparisons against an independent oracle | 200/200 |
| Defined repairable fixtures with a verified repair | 12/12 |

The exact solver handles a specialist-ordering fixture missed by first-fit greedy. The bounded repair search can miss useful bundles outside its candidate space. The fixtures are synthetic and do not measure community outcomes or production scalability. Hosted room API and persistence checks are documented. Same-room collaboration through two independently authenticated hosted browser interfaces remains unverified. [Evaluation details](docs/evaluations/solver-latest.md) · [Production evidence](docs/PRODUCTION_VERIFICATION.md)

## Run locally

Use Node.js 24.

```sh
npm ci
npm run dev
```

Open [localhost:3100](http://127.0.0.1:3100). Manual planning and sample scenarios need no API key. Configure optional Gemini or managed storage with [.env.example](.env.example) and the [deployment guide](docs/DEPLOYMENT.md).

```sh
npm test
npm run typecheck
npm run lint
npm run evaluate
```

## Attribution

Luis Contreras conceived and directed Catalyst, established its product and technical priorities, reviewed iterations, and recorded the narration. OpenAI Codex substantially assisted architecture, implementation, testing, and documentation. Optional runtime drafting uses Gemini. [AI disclosure](docs/AI_DISCLOSURE.md) · [Asset credits](docs/ASSET_CREDITS.md)
