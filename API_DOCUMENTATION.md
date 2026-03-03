# Frontend-Backend Interface Specification

This document describes the API contract between the React frontend and the backend for the FitPro Ultima Laser project. It mirrors the mocked services in `src/services/*` and the TypeScript types in `src/types/index.ts`. When the backend is implemented, its endpoints should return the same data shapes to ensure the frontend works without modification.

---

## Data Types

```ts
// src/types/index.ts
export interface User {
  name: string;
  email: string;
  role: string;
  licenseExpiration: string;
}

export interface CalibrationData {
  laserPower: number;
  opticalScan: number;
  temperature: string;
}

export interface LaserParameters {
  nm808: number;
  nm980: number;
  nm1064: number;
  pulseWidth: number;
}

export type TreatmentMode = 'auto' | 'semi-auto' | 'manual';
export type LaserRunState = 'standby' | 'ready';

export interface SystemStatus {
  connected: boolean;
  laserModuleTemp: number;
  vacuumLock: boolean;
  target: boolean;
  targetedFollicles: number;
}

export interface HardwareDetails {
  efLaserSerial: string;
  pcSerial: string;
}

export interface SoftwareDetails {
  firmwareVersion: string;
  guiVersion: string;
}
```

---

## Authentication

| Verb | Path               | Body                     | Success (200)       | Notes |
|------|--------------------|--------------------------|---------------------|-------|
| POST | `/api/auth/login`  | `{ email: string, password: string }` | `User` object | any credentials accepted in mock |
| POST | `/api/auth/logout` | _none_                  | 204 No Content      | clears session |

*Frontend use*: `LoginScreen` → `authService.login`; successful return triggers `loginSuccess(user)` and navigation to Settings.

---

## Configuration & GUI Updates

| Verb | Path                         | Body/Query                   | Success             |
|------|------------------------------|------------------------------|---------------------|
| GET  | `/api/config`                | _none_                       | `{ …config… }` or `null` |
| POST | `/api/config`                | `{ …config… }`               | 204                 |
| GET  | `/api/gui/check-update`      | _none_                       | `{ hasUpdate: boolean; version: string }` |
| POST | `/api/gui/download`          | _none_                       | stream/zip w/ progress events |

- `saveConfiguration`/`loadConfiguration` persist user settings.
- `checkGUIVersion` returns whether an update exists.
- `downloadGUIUpdate` is long-running; the client provides a callback to display `progress` (0–100 %).

---

## Hardware Control & Status

| Verb | Path                         | Body                        | Success                     |
|------|------------------------------|-----------------------------|-----------------------------|
| POST | `/api/hardware/parameter`    | `{ name: keyof LaserParameters, value: number }` | 204 |
| POST | `/api/hardware/mode`         | `{ mode: TreatmentMode }`   | 204                         |
| POST | `/api/hardware/runstate`     | `{ state: LaserRunState }`  | 204                         |
| GET  | `/api/hardware/ping`         | _none_                      | `{ ok: boolean }`           |
| GET  | `/api/hardware/status`       | _none_                      | `SystemStatus` object       |

> Additional endpoints you may implement:
> `GET /api/hardware/calibration` → `CalibrationData`
> `GET /api/hardware/details` → `{hardware:HardwareDetails,software:SoftwareDetails}`

### Behaviour Expectations

- **Errors**: any failure returns `4xx`/`5xx` with a JSON error message; slices catch and dispatch `showError`.
- **Heartbeat**: frontend polls `/ping` every few seconds and displays an alert when `ok===false`.

---

## Request & Response Examples

```http
POST /api/auth/login
Content-Type: application/json

{"email":"user@test.com","password":"abc123"}

HTTP/1.1 200 OK
Content-Type: application/json

{"name":"Judit Pinter","email":"user@test.com","role":"Operator","licenseExpiration":"XX Day(s)"}
```

```http
POST /api/hardware/parameter
{"name":"nm808","value":750}

HTTP/1.1 204 No Content
```

```http
GET /api/hardware/status
HTTP/1.1 200 OK
Content-Type: application/json

{
  "connected": true,
  "laserModuleTemp": 22.3,
  "vacuumLock": false,
  "target": true,
  "targetedFollicles": 4
}
```

---

## Redux Slice Integration

Each slice imports the corresponding service and handles loading/errors:

- `authSlice` – login/logout
- `settingsSlice` – calls `/config` on save/load
- `laserSlice` – sends parameter, mode and state updates
- `systemSlice` – heartbeats + status fetches; dispatches `showError`
- `uiSlice` – drives update modal/loader based on `checkGUIVersion` result

The UI never talks directly to the backend; it only dispatches slice actions.

---

## Backend Design Notes

1. Maintain identical input/output shapes to the mocks to keep the frontend unchanged.
2. Simulate delays or failure rates only during development; the real backend should be deterministic.
3. Authentication can later switch from mock to Supabase/OAuth; the API contract remains the same.
4. GUI update download might be implemented as a WebSocket or server-sent-events stream to report progress.

---

With this documentation you’ve got a complete, parameter-by-parameter contract for building the real backend. The frontend is already wired to it; just implement the endpoints and replace the mock modules.
