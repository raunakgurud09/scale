<div align="center">

# Scale

**Producer-consumer API — Express enqueues jobs, BullMQ workers process them independently.**

![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-FF4F64?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

The API stays fast. Workers scale independently.

</div>

---

## Architecture

```mermaid
flowchart LR
    C([Client]) -->|HTTP POST| S[Express Server]
    S -->|add job| Q[(BullMQ Queue)]
    Q <-->|backed by| R[(Redis)]
    R -->|dequeue| W1[Worker 1]
    R -->|dequeue| W2[Worker 2]
    W1 & W2 --> D([Job Done])

    style C fill:#238636,color:#fff
    style D fill:#1f6feb,color:#fff
```

The server accepts the request, pushes a job to Redis-backed BullMQ, and returns immediately. Workers run in separate processes — add more workers to scale throughput without touching the API.

### What happens on a signup

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Express server
    participant Q as BullMQ queue (Redis)
    participant W as Worker process

    C->>S: POST /api/user
    S->>S: create user
    S->>Q: add job to "email-queue"
    S-->>C: 201 Created
    Note over C,S: the request is done here
    W->>Q: fetch next job
    Q-->>W: {from, to, subject}
    W->>W: send verification email (about 2 s)
    W->>Q: mark job complete
```

Sending the email inline would hold every signup request open for about two seconds. With the queue, the response time is the cost of one Redis write, and a slow or failing mail provider cannot take the API down with it.

To keep the focus on the queueing pattern, the user store is in memory and the mail send is simulated with a delay.

---

## Stack

| Layer | Tech |
|---|---|
| API | Express + TypeScript |
| Queue | BullMQ |
| Broker | Redis |
| Structure | Yarn workspaces monorepo |

## Project Structure

```
scale/
├── app/
│   ├── server/     # Express API — receives requests and enqueues jobs
│   └── worker/     # BullMQ consumer — processes jobs from the queue
└── packages/
    └── shared/     # Types and utilities shared across server and worker
```

## Getting Started

Requires Redis on `localhost:6379`.

```bash
git clone https://github.com/raunakgurud09/scale.git
cd scale
yarn install
```

```bash
# Terminal 1 — API server
cd app/server && yarn dev

# Terminal 2 — Worker
cd app/worker && yarn dev
```

## License

MIT