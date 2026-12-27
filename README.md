# edge-ev-fleet

An edge computing demo for EV fleet charging depots. Each depot runs a local agent that keeps the site under its power cap, detects charger problems on-site, and keeps working when the network doesn't. Data is buffered through outages and synced to a cloud fleet view when the link returns.

> Status: work in progress. Numbers in the Results section are filled in only after I run the tests myself. All data is simulated.

---

## The problem

Fleet operators (delivery vans, school buses, shuttles) charge vehicles overnight at depots. Three things make that hard:

1. **Limited site power.** A depot has one service connection. If every charger runs flat out, the site exceeds its cap, which risks tripped breakers and peak-demand charges.
2. **Vehicles must be ready on time.** A faulted or overheating charger can mean a van that isn't ready at departure.
3. **Unreliable connectivity.** Depots are often in industrial areas with weak cellular or shared Wi-Fi. A cloud-only design stops managing chargers, and loses data, whenever the link drops.

## What this project does

- Simulates several charging depots, each with a set of chargers and plugged-in vehicles.
- Runs an **edge agent** at each depot that:
  - reads charger telemetry (power, state of charge, temperature, status),
  - **enforces the site power cap locally**, sharing power between vehicles,
  - detects faults and overheating on-site,
  - buffers everything in a local database,
  - forwards to the cloud over MQTT when the link is up.
- Runs a **cloud API** that receives data, removes duplicates, and exposes a fleet status view.
- Includes a script that **cuts one depot's network on purpose**, so outage behavior is measured, not claimed.

## Scope

**In scope**
- Site-level load management: keep total charging power under a configurable cap
- Fair power sharing: vehicles with lower state of charge get priority
- Local event detection: charger faults, overtemperature, unusual temperature jumps, cap exceeded
- Store-and-forward buffering with ordered replay and duplicate-safe delivery
- Multi-depot fleet in containers, with one depot's network cut on demand
- Fleet status view: which depots are online, last seen, current load vs. cap, backlog, event history
- Cloud-to-edge command: change a depot's power cap (as in a utility demand-response request)

**Out of scope**
- Real customer, vehicle or employer data
- Billing, payments, driver apps, route planning
- Real charger protocol integration (OCPP is a planned adapter, see below)
- Production hardening, high availability, multi-tenancy

**Planned next**
- OCPP 1.6 adapter in place of the simulated charger interface
- Departure-time awareness: prioritize vehicles that leave soonest
- Run the edge agent under LF Edge EVE-OS (QEMU first, then Raspberry Pi)
- Local LLM (Ollama) to summarize depot events for operators
- Signed container updates and remote rollout

## Real-world utility

| Situation | How this pattern helps |
|---|---|
| Depot service connection is smaller than the sum of its chargers | Local load management keeps the site under the cap, with no cloud needed |
| Peak-demand charges on the utility bill | A lower, flatter site peak; the cap can be lowered remotely |
| Utility asks the site to reduce load at certain hours | The cloud sends a new cap; the edge applies it and keeps it if the link drops |
| Charger faults or overheats overnight | Detected on-site immediately; operators see it in the fleet view |
| Weak or intermittent cellular at the depot | Nothing lost during outages; backlog drains in order after reconnect |
| Many depots, few operators | One fleet view shows which sites are healthy, offline, or behind |

This mirrors problems edge orchestration platforms address (fleet onboarding, remote updates, security without a physical perimeter), at demo scale.

## Architecture

```
 [Depot simulator] --> [Edge agent] --MQTT--> [Broker] --> [Cloud API] --> [Fleet status]
   (chargers,          |  load manager         ^                |
    vehicles)          |  event detector       |                |
                       |  SQLite outbox        +--- commands ---+
                       v                         (set power cap)
                [Local buffer]
```

_TODO: replace with a real diagram (draw.io or Mermaid) once the services exist._

### Key design decisions

| Decision | Choice | Trade-off |
|---|---|---|
| Load control | Runs on the edge, last known cap persisted locally | Fully offline-capable; cap changes from the cloud wait for reconnect |
| Transport | MQTT, QoS 1 | Built for flaky links; at-least-once delivery means duplicates |
| Duplicates | Cloud dedupes on (site, sequence number) | Effectively exactly-once results with simple code |
| Local buffer | SQLite outbox with sequence numbers | Durable across restarts; not built for very high write rates |
| Detection | Hard rules plus rolling z-score on temperature jumps | Easy to explain; weaker than a trained model |
| Connections | Outbound only from the edge | No inbound ports to defend at the depot |

## Getting started

_Commands below are the target; confirm each one on a clean machine before publishing._

### Prerequisites
- Docker and Docker Compose
- Python 3.11+
- Optional: Raspberry Pi 4 or newer for the real-node test

### Run the demo

```bash
git clone https://github.com/F00LIAN/edge-ev-fleet.git
cd edge-ev-fleet
docker compose up --build
```

This starts the broker, the cloud API, and three simulated depots. Open the fleet view at `http://localhost:8000`.

### Simulate a network outage

```bash
./scripts/cut_network.sh site-2 60   # cut site-2 from the network for 60 seconds
```

Watch site-2 keep charging under its cap, its backlog grow, then drain after reconnect.

### Change a depot's power cap from the cloud

```bash
curl -X POST localhost:8000/sites/site-1/command \
  -H 'content-type: application/json' -d '{"cmd":"set_limit","kw":60}'
```

## Repo layout

```
edge-ev-fleet/
  edge-agent/    depot interface, load manager, event detector, outbox, uplink
  cloud-api/     MQTT ingest, dedupe, fleet status, commands
  scripts/       outage and measurement scripts
  tests/         unit tests for load manager, detector, outbox
  docs/          architecture, security notes, results
  docker-compose.yml
```

## Results

_Fill in after running the tests. Do not publish numbers that were not measured._

| Metric | Cloud-only | With edge agent |
|---|---|---|
| Site power peak vs. cap (no load management / with) | _TBD_ | _TBD_ |
| Data sent per depot per hour | _TBD_ | _TBD_ |
| Readings lost during a 60 s outage | _TBD_ | _TBD_ |
| Time to drain backlog after reconnect | n/a | _TBD_ |
| Fault detection latency | _TBD_ | _TBD_ |

## Security notes

_TODO: outbound-only connections, TLS and authentication between agent and broker, device identity, command authorization (who may change a power cap), and what a compromised edge node can and cannot reach._

## Roadmap

- [ ] Depot simulator and load manager
- [ ] Outbox and MQTT uplink
- [ ] Cloud API with dedupe and fleet view
- [ ] Outage test and first measurements
- [ ] Event detection
- [ ] Architecture diagram
- [ ] Docker Compose and cut-network script
- [ ] Raspberry Pi node
- [ ] OCPP adapter
- [ ] EVE-OS lab
- [ ] Security write-up

## About

Built by Julian Sotelo as a hands-on study of edge fleet management. All data is simulated.
