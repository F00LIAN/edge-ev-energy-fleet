# edge-ev-energy-fleet
An edge computing demo that keeps working when the network doesn't. Simulated EV power meters feed a local edge agent that detects anomalies on-site, buffers data through outages, and syncs to a cloud API when the link returns.
**# edge-energy-fleet
 
An edge computing demo that keeps working when the network doesn't. Simulated industrial power meters feed a local edge agent that detects anomalies on-site, buffers data through outages, and syncs to a cloud API when the link returns.
 
> Status: work in progress. Numbers in the Results section are filled in only after I run the tests myself.
 
---
 
## The problem
 
Remote sites such as substations, solar arrays, pump stations and EV charging depots often sit behind cellular or satellite links that are slow, expensive or intermittent. A cloud-only design fails in three ways:
 
1. **Data loss.** If the link drops, readings are gone.
2. **Cost.** Streaming every raw reading over metered links adds up quickly.
3. **Latency.** A fault that needs a response in seconds can't wait on a round trip to the cloud.
 
## What this project does
 
- Simulates N sites, each with a Modbus-style power meter (voltage, current, power, frequency).
- Runs an **edge agent** at each site that:
  - reads the meter,
  - flags anomalies locally (rolling z-score to start),
  - stores readings in a local buffer,
  - forwards to the cloud over MQTT when the link is up.
- Runs a **cloud API** that receives data and exposes fleet status.
- Includes a script that **cuts the network on purpose** so the outage behavior can be measured, not just claimed.
 
## Scope
 
**In scope**
- Local anomaly detection at the edge
- Store-and-forward buffering with ordered replay after reconnect
- Multi-site fleet running in containers, plus one real Raspberry Pi node
- A fleet status view (which sites are online, last seen, backlog size)
- A security model write-up (outbound-only connections, TLS, device identity)
 
**Out of scope (for now)**
- Real customer or employer data. All data here is simulated.
- Production hardening, high availability, multi-tenancy
- Hardware certification or safety-rated control
 
**Planned next**
- Run the edge node under LF Edge EVE-OS (QEMU first, then the Raspberry Pi)
- Local LLM (Ollama) to summarize anomalies at the edge
- Signed container updates and remote rollout
 
## Real-world utility
 
| Situation | How this pattern helps |
|---|---|
| Remote solar or substation site with unreliable cellular | No data lost during outages; backlog drains on reconnect |
| Metered satellite or LTE backhaul | Send anomalies and summaries instead of every raw reading |
| Fault needs a local reaction in seconds | Detection runs on-site, no cloud round trip |
| Hundreds of sites, few operators | One fleet view shows which sites are healthy or lagging |
| Data-residency or sovereignty rules | Raw data can stay on-site; only what's needed leaves |
 
This mirrors the problems edge orchestration platforms address (fleet onboarding, remote app deployment, security without a physical perimeter), at demo scale.
 
## Architecture
 
```
 [Meter simulator] --Modbus/TCP--> [Edge agent] --MQTT--> [Broker] --> [Cloud API] --> [Fleet status]
                                     |  ^
                                     v  |
                              [Local buffer (SQLite)]
                              [Anomaly detector]
```
 
_TODO: replace with a real diagram (draw.io or Mermaid) and add a short note on why each component was chosen._
 
### Key design decisions
 
| Decision | Choice | Trade-off |
|---|---|---|
| Transport | MQTT | Lightweight and built for flaky links; needs a broker |
| Local buffer | SQLite | Simple and durable; not built for very high write rates |
| Detection | Rolling z-score | Easy to explain and run; weaker than a trained model |
| Connections | Outbound only from the edge | No inbound ports to defend at the site |
 
## Getting started
 
### Prerequisites
- Docker and Docker Compose
- Python 3.11+ (for the helper scripts)
- Optional: Raspberry Pi 4 or newer for the real-node test
 
### Run the demo
 
```bash
git clone https://github.com/F00LIAN/edge-energy-fleet.git
cd edge-energy-fleet
docker compose up --build
```
 
This starts the broker, the cloud API, and three simulated sites.
 
Then open the fleet status page at `http://localhost:8000` (port may change; check `docker-compose.yml`).
 
### Simulate a network outage
 
```bash
./scripts/cut_network.sh site-2 60   # cut site-2 from the broker for 60 seconds
```
 
Watch the backlog grow on that site, then drain after the link returns.
 
### Run on a Raspberry Pi
 
_TODO: document after the first Pi run (OS image, agent install, how it joins the fleet)._
 
## Repo layout
 
```
edge-energy-fleet/
  simulator/     meter simulator
  edge-agent/    reader, detector, buffer, forwarder
  cloud-api/     receiver and fleet status
  scripts/       outage and measurement scripts
  docs/          architecture, security notes, results
  docker-compose.yml
```
 
## Results
 
_Fill in after running the tests. Do not publish numbers that were not measured._
 
| Metric | Cloud-only | With edge filtering |
|---|---|---|
| Data sent per site per hour | _TBD_ | _TBD_ |
| Readings lost during a 60 s outage | _TBD_ | _TBD_ |
| Time to drain backlog after reconnect | n/a | _TBD_ |
| Anomaly detection latency | _TBD_ | _TBD_ |
 
## Security notes
 
_TODO: short section covering outbound-only connections, TLS between agent and broker, device identity and credentials, and what a compromised edge node can and cannot reach._
 
## Roadmap
 
- [ ] Simulator and edge agent with local buffer
- [ ] Outage test script and first measurements
- [ ] Architecture diagram
- [ ] Raspberry Pi node
- [ ] EVE-OS lab (QEMU, then Pi)
- [ ] Local LLM anomaly summaries
- [ ] Security write-up
 
## About
 
Built by Julian Sotelo as a hands-on study of edge fleet management. All data is simulated.
