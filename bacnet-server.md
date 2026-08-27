# BACnet Network Scanner & Data Logging Server

## Overview

This document describes a BACnet server application that:
1. Discovers BACnet devices on the network (BACnet/IP via UDP broadcast, and optionally BACnet MS/TP via a router)
2. Reads object/property data from discovered devices
3. Persists the collected data into a database for storage, trending, and analysis

## Goals

- Automatically discover all BACnet devices reachable on the local network segment(s)
- Enumerate each device's object list (AI, AO, AV, BI, BO, BV, MSV, Schedule, Trend Log, etc.)
- Periodically poll present values and key properties
- Store readings in a time-series-friendly database schema
- Handle COV (Change of Value) subscriptions where supported, to reduce polling load
- Be resilient to devices going offline/online and to network errors
- Expose basic logging/metrics for operational visibility

## Architecture

```
┌───────────────────────────────────────────────────────────────────────┐
│                        BACnet Server App (Go)                          │
│                                                                          │
│  ┌───────────────┐  ┌────────────────┐  ┌───────────────────┐          │
│  │ Discovery      │  │ Polling /      │  │ Database Reader/   │         │
│  │ goroutine      │─▶│ COV Manager    │─▶│ Writer (readings)  │         │
│  │ (Who-Is/I-Am)  │  │ (goroutine/    │  │                    │         │
│  │                │  │  device)       │  │                    │         │
│  └───────────────┘  └────────────────┘  └───────────────────┘          │
│          │                    ▲                     │                   │
│          ▼                    │ WriteProperty        ▼                   │
│  ┌────────────────────┐  ┌────┴──────────┐  ┌──────────────────────┐   │
│  │ Device Registry     │  │ Write Command  │  │ Command Poller/       │   │
│  │ (in-memory + DB)    │  │ Dispatcher     │◀─│ Listener (LISTEN/     │   │
│  └────────────────────┘  └────────────────┘  │ NOTIFY or polling)    │   │
│                                                └──────────────────────┘   │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                   BACnet Stack (BACnet/IP transport)               │ │
│  └───────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────┘
                 │ UDP 47808 (BACnet/IP)
                 ▼
        ┌─────────────────────┐
        │  Building Network    │
        │  (Devices, Routers)  │
        └─────────────────────┘
```

Two data flows run concurrently:
- **Read path**: Discovery → Polling/COV → readings written to DB.
- **Write path**: A row inserted into a `write_commands` table (or similar) → picked up by the Command Poller/Listener → dispatched as a BACnet `WriteProperty` → result (success/error, priority used) written back to the command row.

## Recommended Tech Stack (Go)

| Component        | Option(s)                                                                 |
|-------------------|----------------------------------------------------------------------------|
| Language          | Go                                                                         |
| BACnet stack      | [`bacnet-go`](https://github.com/absmach/bacnet), [`gobacnet`](https://github.com/alexbeltran/gobacnet), or a custom minimal BACnet/IP stack over `net.UDPConn` (BACnet's binary encoding is straightforward enough to implement the subset you need — Who-Is/I-Am, RPM, WriteProperty, SubscribeCOV — if the existing libraries don't cover everything) |
| Database          | PostgreSQL with TimescaleDB extension, or InfluxDB (time-series native)   |
| DB driver         | `pgx` (PostgreSQL) or `influxdb-client-go` (InfluxDB)                     |
| Scheduler         | Native goroutines + `time.Ticker`, coordinated via channels/`context`     |
| Config format     | YAML (`gopkg.in/yaml.v3`) or `.env`                                       |
| Deployment        | Single static Go binary in a Docker container, run on-prem near the BACnet network (same broadcast domain, or via BBMD/router for remote segments) |

Go is a strong fit here: goroutines map naturally onto "one poller per device" and "one write-listener per pending command," and a single static binary is easy to deploy at the edge, close to the BACnet network.

## Network Scanning (Discovery)

1. Send a global **Who-Is** broadcast (BACnet/IP, UDP port 47808) with no device-instance range to discover all devices on the local broadcast domain.
2. Collect **I-Am** responses: device instance number, max APDU length, segmentation support, vendor ID, and source IP/MAC.
3. For devices across subnets, either:
   - Configure a **BBMD** (BACnet Broadcast Management Device) / Foreign Device registration, or
   - Target known IP ranges with directed Who-Is if broadcast isn't routed.
4. For each discovered device, send a **ReadPropertyMultiple** request for `object-list`, `object-name`, `description`, `model-name`, `vendor-name`, `system-status`.
5. For each object in the object list, optionally read `units`, `description`, and `present-value` to build a full points list.

## Polling & Data Collection

- Maintain a per-device polling interval (configurable, e.g. 30s–5min depending on point type).
- Batch reads using `ReadPropertyMultiple` to minimize network traffic and APDU round trips.
- Where supported, use **COV subscriptions** (`SubscribeCOV`) for real-time updates instead of polling, falling back to polling if COV isn't supported or the subscription lapses.
- Respect each device's max APDU length and segmentation capability to avoid oversized requests.
- Implement retry/backoff for devices that time out; mark them offline after N consecutive failures and periodically re-attempt discovery.

## Writable Objects (Database → BACnet)

Many BACnet objects (Analog Output, Binary Output, Analog Value, Binary Value, Multi-State Value, etc.) are **commandable**: they support a 16-level priority array and a `Relinquish_Default`. Writing to them should go through `WriteProperty` targeting `present-value` with an explicit `priority`, not just the raw value.

### Recommended flow

1. **Identify writable points during discovery**: read `property-list` or attempt to infer from object type; explicitly mark commandable objects (AO, BO, AV, BV, MSV, and any proprietary commandable objects) in the `points` table with `writable = true`.
2. **External systems request a write** by inserting a row into `write_commands` (point, value, priority, optional `release` flag) rather than writing directly to BACnet — this keeps the database as the single source of truth/audit trail and keeps BACnet access centralized in the Go server.
3. **Command Dispatcher** (a goroutine) picks up pending rows (via `LISTEN/NOTIFY` or a short-interval poll), and for each:
   - Builds a `WriteProperty` (or `WritePropertyMultiple`) request for `present-value` at the given `priority`.
   - If `release = true`, writes a `NULL` at that priority to relinquish control back to lower priorities.
   - Sends the request to the device, with retry/timeout handling.
4. **Result handling**: update `write_commands.status` to `success` or `failed` (with `error_message` populated from the BACnet error class/code on failure), and set `completed_at`.
5. **Read-back / confirmation**: after a successful write, optionally issue an immediate `ReadProperty` on `present-value` (and `priority-array` if supported) and log it as a normal reading, so the trend history reflects the change and confirms the device actually applied it.

### Safety considerations for writes

- **Priority discipline**: default to a mid-range priority (e.g. 8, "Manual Operator") unless the caller explicitly needs a higher priority (1–3 are typically reserved for life-safety/emergency overrides — avoid writing there without explicit authorization logic).
- **Authorization**: gate who/what is allowed to insert into `write_commands` (application-level auth, or a restricted DB role) since this table has real physical/operational effects.
- **Validation**: check the value against the object's expected range/units and the device's reported min/max present value (if available) before sending the write.
- **Idempotency & locking**: avoid double-dispatching the same command row (e.g. `SELECT ... FOR UPDATE SKIP LOCKED` when picking up pending commands, or an atomic `UPDATE ... SET status='in_progress' WHERE status='pending' RETURNING *`).
- **Audit trail**: never delete rows from `write_commands`; it's your record of who changed what, when, and whether it succeeded.

## Database Schema (example, relational)

```sql
CREATE TABLE devices (
    device_id       SERIAL PRIMARY KEY,
    instance_number INTEGER UNIQUE NOT NULL,
    ip_address      TEXT NOT NULL,
    vendor_name     TEXT,
    model_name      TEXT,
    device_name     TEXT,
    last_seen       TIMESTAMPTZ,
    online          BOOLEAN DEFAULT TRUE
);

CREATE TABLE points (
    point_id        SERIAL PRIMARY KEY,
    device_id       INTEGER REFERENCES devices(device_id),
    object_type     TEXT NOT NULL,      -- e.g. 'analogInput'
    object_instance INTEGER NOT NULL,
    object_name     TEXT,
    description     TEXT,
    units           TEXT,
    UNIQUE (device_id, object_type, object_instance)
);

CREATE TABLE readings (
    reading_id      BIGSERIAL PRIMARY KEY,
    point_id        INTEGER REFERENCES points(point_id),
    value           DOUBLE PRECISION,
    status_flags    TEXT,
    timestamp       TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- If using TimescaleDB, convert readings to a hypertable for efficient time-series storage:
-- SELECT create_hypertable('readings', 'timestamp');

CREATE INDEX idx_readings_point_time ON readings (point_id, timestamp DESC);

-- Mark which points are writable and track their commandable priority array
ALTER TABLE points ADD COLUMN writable BOOLEAN DEFAULT FALSE;
ALTER TABLE points ADD COLUMN priority_array_supported BOOLEAN DEFAULT FALSE;

-- Table the outside world (UI, another service, an operator) inserts into
-- to request a BACnet write. The server polls or listens on this table.
CREATE TABLE write_commands (
    command_id      BIGSERIAL PRIMARY KEY,
    point_id        INTEGER REFERENCES points(point_id) NOT NULL,
    value           DOUBLE PRECISION,        -- NULL + release=true means "relinquish"
    priority         SMALLINT DEFAULT 8,      -- BACnet priority 1 (highest) - 16 (lowest)
    release         BOOLEAN DEFAULT FALSE,   -- true = relinquish this priority slot
    requested_by    TEXT,                    -- user/system that requested the write
    status          TEXT DEFAULT 'pending',  -- pending | in_progress | success | failed
    error_message   TEXT,
    requested_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_write_commands_status ON write_commands (status) WHERE status = 'pending';
```

Using PostgreSQL's `LISTEN`/`NOTIFY` on insert into `write_commands` (via a trigger) lets the Go server react to new write requests immediately instead of polling the table, while still keeping polling as a fallback safety net.

If using InfluxDB instead, model each reading as a point with:
- **measurement**: `bacnet_reading`
- **tags**: `device_id`, `object_type`, `object_instance`
- **fields**: `value`, `status_flags`
- **timestamp**: reading time

## Configuration Example (YAML)

```yaml
bacnet:
  local_ip: 192.168.1.50
  local_port: 47808
  bbmd: null          # or {address: "192.168.2.255", ttl: 300}
  discovery_interval: 1h
  poll_interval: 60s
  timeout: 5s
  max_retries: 3

writes:
  enabled: true
  dispatch_mode: listen_notify   # or "poll"
  poll_interval: 2s              # fallback poll interval if listen_notify unavailable
  default_priority: 8
  max_priority: 5                # refuse writes at priorities higher than this without extra auth flag

database:
  type: postgresql
  host: localhost
  port: 5432
  name: bacnet_data
  user: bacnet
  password: "${DB_PASSWORD}"
```

## Error Handling & Resilience

- Log all Who-Is/I-Am exchanges and read failures with timestamps.
- Track device online/offline state transitions in the `devices` table.
- Use exponential backoff for repeated failed reads to avoid flooding a struggling device.
- Validate incoming property values against expected data types before writing to the database.
- Guard against duplicate device instance numbers (misconfigured devices) with alerts.

## Security Considerations

- BACnet/IP is largely unauthenticated by design; restrict network access to the BACnet segment via VLAN/firewall.
- If BACnet Secure Connect (BACnet/SC) is available on the devices, prefer it over plain BACnet/IP.
- Store database credentials in environment variables or a secrets manager, not in plaintext config committed to source control.
- Run the server with least-privilege network access (only UDP 47808 and DB port needed).

## Suggested Project Structure (Go)

```
bacnet-server/
├── cmd/
│   └── server/
│       └── main.go             # wires everything together, handles signals/graceful shutdown
├── internal/
│   ├── bacnet/
│   │   ├── client.go           # BACnet/IP transport, encode/decode APDUs
│   │   ├── discovery.go        # Who-Is / I-Am
│   │   ├── read.go             # ReadProperty(Multiple)
│   │   ├── write.go            # WriteProperty(Multiple), priority handling
│   │   └── cov.go              # SubscribeCOV, COV notification handling
│   ├── poller/
│   │   └── poller.go           # per-device polling goroutines, scheduling
│   ├── dispatcher/
│   │   └── dispatcher.go       # picks up write_commands rows, calls bacnet.write
│   ├── store/
│   │   ├── db.go               # pgx connection pool setup
│   │   ├── devices.go          # device CRUD
│   │   ├── points.go           # point CRUD
│   │   ├── readings.go         # batch insert readings
│   │   └── commands.go         # write_commands read/update, LISTEN/NOTIFY
│   └── config/
│       └── config.go           # YAML/env config loading
├── migrations/
│   ├── 001_init_schema.sql
│   └── 002_writable_points_and_commands.sql
├── docker-compose.yml
├── Dockerfile
├── go.mod
├── go.sum
└── README.md
```

## Next Steps

1. Pick the Go BACnet library (start with `gobacnet` or `bacnet-go`; fall back to a hand-rolled minimal BACnet/IP encoder/decoder for any message types they don't cover — WriteProperty support in particular varies across libraries, so verify early).
2. Stand up the database and apply the schema/migrations, including `write_commands` and the `writable` flag on `points`.
3. Implement discovery (`Who-Is`/`I-Am`) and verify it against real devices on the network.
4. Implement the read path: polling loop with `ReadPropertyMultiple` batched per device, writing readings to the database.
5. Implement the write path: the `write_commands` table, the dispatcher goroutine (via `LISTEN/NOTIFY` with polling fallback), and `WriteProperty` calls with correct priority handling and result/status write-back.
6. Add COV subscriptions as a read-path optimization once basic polling works.
7. Add a read-back/confirmation step after writes so trend history reflects operator/database-driven changes.
8. Add monitoring/alerting (device offline, DB write failures, failed BACnet writes, stuck `pending` commands).
9. Add authorization checks around who/what can insert into `write_commands`, and enforce the `max_priority` guardrail from config.
