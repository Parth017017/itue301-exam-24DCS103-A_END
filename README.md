# SwiftParcel — ITUE301 Set A

SwiftParcel is a React + Express + MongoDB courier booking and tracking system.

## Project structure

- `frontend/`: React (Vite), Context API, React Router
- `backend/`: Express REST API, Mongoose, JWT, caching and events
- `Postman_SwiftParcel.json`: importable API collection
- `Report_[RollNo]_SetA.html`: printable report template

## Configuration

1. Copy `backend/.env.example` to `backend/.env`.
2. Set `MONGO_URI`, `JWT_SECRET`, and optionally `PORT=5000`.
3. Copy `frontend/.env.example` to `frontend/.env.local`.
4. Install and run:

```powershell
npm run setup
npm run dev
```

Frontend: `http://localhost:5173`  
Backend health: `http://localhost:5000/api/v1/health`

Fallback commands:

```powershell
npm start --prefix backend
npm run dev --prefix frontend
```

## Database setup

For local MongoDB, start MongoDB and use `mongodb://127.0.0.1:27017/swiftparcel`.
For MongoDB Atlas, place the Atlas connection string in `MONGO_URI`.

```powershell
npm run seed
npm run create-agent
```

Before running `npm run create-agent`, supply `AGENT_PASSWORD` locally (minimum 16 characters) and optionally `AGENT_EMAIL` through the process environment or ignored `backend/.env`. The script has no default password. Do not put credentials in source files or commit `.env`.

## MongoDB seed

The seed script creates three hubs, including one inactive hub.

## API maturity

This API reaches Richardson Maturity Model **Level 2**. It uses resource-oriented URLs and HTTP verbs/method semantics, and it returns appropriate status codes. It does not implement standardized hypermedia controls (Level 3).

## Lazy bundle evidence

| Build state | Main JS bundle |
|---|---:|
| Before lazy loading | Not captured (project started with lazy loading already implemented) |
| After lazy loading | Main bundle: **268.96 kB** (`index-C9AUVPJn.js`); Agent chunk: **2.49 kB** (`AgentPanel-CzDDetQA.js`) |

The `AgentPanel` is a separate Vite chunk. Open `/agent` to verify it downloads only when the route is opened in DevTools with Slow 3G.

Screenshot checklist:
1. Run `npm run build` and capture chunk output.
2. Open DevTools Network, throttle Slow 3G, load `/`, and verify no Agent chunk.
3. Open `/agent` and capture the Agent chunk request.

## Cache benchmark

Start the API, call `GET /api/v1/hubs` six times, and run `node backend/scripts/cacheBenchmark.js`.

| Sample | X-Cache | Time |
|---|---|---:|
| 1 | MISS | 74.501 ms |
| 2 | HIT | 5.079 ms |
| 3 | MISS | 11.640 ms |
| 4 | HIT | 5.601 ms |
| 5 | MISS | 11.495 ms |
| 6 | HIT | 4.572 ms |

Measured on 2026-12-08 using `GET http://127.0.0.1:5000/api/v1/hubs`, Node.js HTTP timing and verified `X-Cache` headers after 61-second TTL waits. MISS average: 32.545 ms; HIT average: 5.084 ms. Full evidence is in `docs/cache-benchmark.md` and `docs/cache-benchmark.csv`.

## Event-driven processing

Booking emits `parcel-booked` and returns immediately. The listener logs `[NOTIFY] start` and, two seconds later, `[NOTIFY] done`. The request logger timestamped response should appear before notification completion.

## Scaling analysis

With three instances behind a load balancer, `node-cache` is instance-local, so cached hubs and invalidations are inconsistent across instances. The in-process `EventEmitter` only reaches listeners in the same process and can lose work across restarts or instances. Use Redis (or another shared cache) for hubs and a durable broker such as RabbitMQ or Kafka for parcel notifications. Stateless services should not keep business state or background jobs only in process memory.

## API endpoints

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/v1/auth/register` | Public |
| POST | `/api/v1/auth/login` | Public |
| GET | `/api/v1/hubs` | Public |
| PATCH | `/api/v1/hubs/:id` | Agent |
| POST | `/api/v1/parcels` | Customer/Agent/Admin |
| GET | `/api/v1/parcels/my` | Authenticated |
| PATCH | `/api/v1/parcels/:id/cancel` | Owner |
| PATCH | `/api/v1/parcels/:id/status` | Agent |

## Testing

```powershell
npm test
npm run build
```

Latest verified result:
- Frontend production build passed.
- Backend Node test runner: 7 tests passed, 0 failed.
- Backend JavaScript syntax checks passed.
- MongoDB/Postman integration remains external until `backend/.env` contains a valid `MONGO_URI`.

Database-dependent tests require `MONGO_URI` and a running MongoDB instance.
