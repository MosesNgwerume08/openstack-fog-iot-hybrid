# Hybrid Cloud Architecture (OpenStack + Fog Computing)

## 1) Design Goal
Build a real-time IoT platform where **on-prem OpenStack** provides core control/data services, while **Fog nodes near devices** perform low-latency filtering, inference, and control.

Target use case: industrial telemetry + safety alarms with sub-100 ms control-loop deadlines.

## 2) Architecture Overview

```mermaid
flowchart LR
    D1[Edge Devices\nSensors + Actuators]
    D2[Gateways\nOPC-UA/Modbus/MQTT]

    subgraph FOG["Fog Layer (Plant/Branch Sites)"]
      F1[Fog Node A\nContainer Runtime + Stream Processor]
      F2[Fog Node B\nLocal TSDB + Rules Engine]
      F3[Local MQTT Broker\nStore-and-Forward]
    end

    subgraph OPENSTACK["On-Prem OpenStack Region"]
      K[Keystone]
      N[Nova]
      NEU[Neutron]
      C[Cinder/Swift]
      SVC[IoT Core Services\nBroker, API, Digital Twin]
      ANA[Analytics/ML + Data Lake]
      OBS[Telemetry/Monitoring]
    end

    subgraph EXT["Optional Public Cloud Burst"]
      BC[Batch Analytics / DR]
    end

    D1 --> D2 --> F1
    F1 --> F2
    F1 --> F3
    F3 --> SVC
    F2 --> SVC
    SVC --> ANA
    ANA --> BC
    K --> SVC
    N --> SVC
    NEU --> SVC
    C --> ANA
    OBS --> SVC
```

## 3) OpenStack On-Prem Building Blocks
- **Keystone**: identity for devices, services, and operators.
- **Nova**: runs IoT microservices, digital twin APIs, model serving, and management plane.
- **Neutron**: tenant segmentation (device, ops, analytics networks), VPN overlays to edge sites.
- **Cinder + Swift**: block/object storage for time-series, model artifacts, and event archives.
- **Octavia (optional)**: load-balancing ingress APIs and MQTT frontends.
- **Telemetry stack (Ceilometer/Aodh/Gnocchi or Prometheus integration)**: autoscaling + SLA alerts.

## 4) Fog Integration Details
- **Device-adjacent compute**: fog nodes execute filtering, windowed aggregation, and rule checks.
- **Hierarchical decisioning**:
  - Level 1 (Fog): immediate actions (shutdown, alarm, local actuation).
  - Level 2 (Cloud/OpenStack): fleet-wide optimization, retraining, compliance reporting.
- **Selective uplink**: send only summarized streams + anomalies to cloud to reduce WAN load.
- **Store-and-forward**: local broker buffers during WAN outages, then syncs to OpenStack.
- **Model lifecycle**: OpenStack trains and versions models; fog nodes receive signed model updates.
- **Time sync & state locality**: NTP/PTP + local state cache to keep deterministic control loops.

## 5) Network and Security Pattern
- mTLS device->fog and fog->OpenStack.
- Per-site VPN/IPSec into Neutron edge router.
- RBAC via Keystone application credentials.
- Signed firmware/model bundles and attestation at fog startup.
- Multi-tenant isolation with dedicated Neutron segments and security groups.

## 6) Real-Time Data Path
1. Device emits telemetry at 10-100 Hz.
2. Fog ingests via local MQTT, normalizes payloads.
3. Fog rules engine decides in milliseconds for safety-critical paths.
4. Non-critical/aggregated data is forwarded to OpenStack IoT core.
5. OpenStack services persist, correlate across sites, and push periodic policy/model updates.

## 7) Simulation Mapping
The included simulation script models:
- edge device assignment to fog nodes,
- per-hop latency (device->fog, fog processing, fog->cloud when escalated),
- cloud-only baseline,
- deadline compliance for real-time decisions.

Run:
```bash
python3 iot_fog_simulation.py --devices 300 --events-per-device 120 --deadline-ms 100 --seed 42
```

## 8) Reflection on Hybrid + Fog Design
- The strongest benefit is **deterministic local response**: fog keeps safety loops independent from WAN variability.
- OpenStack remains crucial for **governance and lifecycle** (identity, data retention, model management).
- The key engineering tradeoff is **state consistency**: fog autonomy improves latency but creates reconciliation work after disconnections.
- Effective fog integration requires explicit control of:
  - placement (which rule/model runs where),
  - data contracts (what stays local vs what is promoted upstream),
  - failure semantics (how long fog runs in isolated mode before policy degrades).
- In practice, a hybrid architecture works best when the cloud is authoritative for policy and history, while fog is authoritative for immediate action.
