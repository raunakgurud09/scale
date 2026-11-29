# Scale

API throughput at scale using a producer-consumer pattern. An Express API receives requests and queues jobs via BullMQ; dedicated workers pick them up and process them independently. Built as a TypeScript monorepo with Yarn workspaces.

## Architecture

```
client → Express server → BullMQ queue (Redis) → worker processes
```

## Stack

| Layer | Tech |
|---|---|
| API | Express + TypeScript |
| Queue | BullMQ |
| Broker | Redis |
| Structure | Yarn workspaces monorepo |

## Getting Started

Requires Redis running on `localhost:6379`.

```bash
git clone https://github.com/raunakgurud09/scale.git
cd scale
yarn install

# Start API server
cd app/server && yarn dev

# Start worker (separate terminal)
cd app/worker && yarn dev
```

## Project Structure

```
scale/
├── app/
│   ├── server/     # Express API — receives requests and enqueues jobs
│   └── worker/     # BullMQ consumer — processes jobs from the queue
└── packages/
    └── shared/     # Types and utilities shared across apps
```

## License

MIT
