# LabTrack v10 - Status Report

Generated: 2026-11-30 05:03:09

Iteration 10 of the LabTrack codebase. Full backend + frontend inventory with issues tracked per layer.

## Backend status

| Component | Count |
|-----------|-------|
| Controllers | 29 |
| Services | 17 |
| Entities | 32 |
| EF Migrations | 10 |
| Test classes | 23 |
| C# files | 350 |
| TODO/FIXME | 0 |

### Controllers (29)

- AiAssistant
- Analytics
- Asset
- Audit
- Auth
- ChainOfCustody
- Communication
- Financial
- IdempotencyRecords
- InstructorCommunication
- Laboratories
- Maintenance
- MaintenanceRecord
- MaintenanceRecords
- Network
- NetworkIncident
- NetworkInfo
- Notification
- PcUsage
- ProblemReport
- Qr
- QrAdmin
- QrSession
- RepairTicket
- Replacement
- ReplacementRecord
- Reservation
- Users
- Workstations

### Services (17)

- AiAssistant
- Analytics
- Asset
- Audit
- Auth
- Communication
- Financial
- Maintenance
- Network
- Notification
- PcUsage
- ProblemReport
- Qr
- RepairTicket
- Replacement
- Reservation
- User

### Entities (32)

- AiChatMessage
- AiChatSession
- Asset
- AuditLog
- AuthSession
- ChainOfCustodyEvent
- Communication
- ComponentReplacement
- DamageAttribution
- FinancialExpense
- FinancialRecord
- IdempotencyKey
- InstructorCommunication
- Laboratory
- MaintenanceRecord
- MaintenanceSchedule
- NetworkDevice
- NetworkIncident
- Notification
- PcTelemetryEvent
- PcUsageLog
- ProblemReport
- QrCode
- QrSession
- RefreshToken
- RepairTicket
- ReplacementRecord
- ReplacementRequest
- Reservation
- User
- Workstation
- WorkstationSession

### Migrations (10)

- 20261024094702_FixShadowColumns
- 20261024094702_FixShadowColumns.Designer
- 20261024162809_AddNetworkDevices
- 20261024162809_AddNetworkDevices.Designer
- 20261024165714_AddPcUsageLogBaseEntityColumns
- 20261024165714_AddPcUsageLogBaseEntityColumns.Designer
- 20261024172815_DropShadowFkColumns-20261025012745
- 20261024172815_DropShadowFkColumns-20261025012745.Designer
- 20261025055855_AddReplacementRecordAndInstructorCommTables
- 20261025055855_AddReplacementRecordAndInstructorCommTables.Designer

## Frontend status

| Component | Count |
|-----------|-------|
| Admin views | 0 |
| Instructor views | 0 |
| Pages | 30 |
| Custom hooks | 3 |
| TS/TSX files | 50 |
| Test files | 0 |
| TODO/FIXME | 0 |

### Admin views (0)


### Instructor views (0)


### Hooks (3)

- useNotificationPolling
- usePcSession
- useRealtime

## Known issues

See the Issues tab. Labels: `backend`, `frontend`, `security`, `testing`, `quality`, `docs`.

## How to run

### Backend

    cd backend/LabTrack.CSharp/src/LabTrack.Api
    dotnet restore
    dotnet run

### Frontend

    cd frontend
    npm install
    npm run dev

### Endpoints

- Frontend: http://localhost:3000
- Swagger:  http://localhost:5000/swagger
- Health:   http://localhost:5000/health/live

---
Generated 2026-11-30 05:03:09
