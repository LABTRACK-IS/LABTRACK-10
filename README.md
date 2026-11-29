# Capstone Dossier - Iteration 10

**Dossier ID:** `CPD-20261130-010`
**Filed:** 2026-11-30
**Custodian:** Automated Registry
**Milestone:** Tenth and final reference build

---

## Dossier header

This dossier records the complete state of the LabTrack codebase at milestone 10. It serves as the definitive register for custody, future reference, and any handover to successor teams.

Ten iterations have accumulated here. This dossier marks the point where the series becomes a **stable capstone** - a fixed reference from which future work derives.

## Backend register

| Asset | Registered count |
|-------|------------------|
| Controllers | 29 |
| Application services | 17 |
| Domain entities | 32 |
| EF Core migrations | 10 |
| Test classes | 23 |
| C# source files | 350 |
| Open debits (TODO) | 0 |

### Controller entries (29)

- `AiAssistant`
- `Analytics`
- `Asset`
- `Audit`
- `Auth`
- `ChainOfCustody`
- `Communication`
- `Financial`
- `IdempotencyRecords`
- `InstructorCommunication`
- `Laboratories`
- `Maintenance`
- `MaintenanceRecord`
- `MaintenanceRecords`
- `Network`
- `NetworkIncident`
- `NetworkInfo`
- `Notification`
- `PcUsage`
- `ProblemReport`
- `Qr`
- `QrAdmin`
- `QrSession`
- `RepairTicket`
- `Replacement`
- `ReplacementRecord`
- `Reservation`
- `Users`
- `Workstations`

### Service entries (17)

- `AiAssistant`
- `Analytics`
- `Asset`
- `Audit`
- `Auth`
- `Communication`
- `Financial`
- `Maintenance`
- `Network`
- `Notification`
- `PcUsage`
- `ProblemReport`
- `Qr`
- `RepairTicket`
- `Replacement`
- `Reservation`
- `User`

### Entity entries (32)

- `AiChatMessage`
- `AiChatSession`
- `Asset`
- `AuditLog`
- `AuthSession`
- `ChainOfCustodyEvent`
- `Communication`
- `ComponentReplacement`
- `DamageAttribution`
- `FinancialExpense`
- `FinancialRecord`
- `IdempotencyKey`
- `InstructorCommunication`
- `Laboratory`
- `MaintenanceRecord`
- `MaintenanceSchedule`
- `NetworkDevice`
- `NetworkIncident`
- `Notification`
- `PcTelemetryEvent`
- `PcUsageLog`
- `ProblemReport`
- `QrCode`
- `QrSession`
- `RefreshToken`
- `RepairTicket`
- `ReplacementRecord`
- `ReplacementRequest`
- `Reservation`
- `User`
- `Workstation`
- `WorkstationSession`

### Migration lineage (10)

- `20261024094702_FixShadowColumns`
- `20261024094702_FixShadowColumns.Designer`
- `20261024162809_AddNetworkDevices`
- `20261024162809_AddNetworkDevices.Designer`
- `20261024165714_AddPcUsageLogBaseEntityColumns`
- `20261024165714_AddPcUsageLogBaseEntityColumns.Designer`
- `20261024172815_DropShadowFkColumns-20261025012745`
- `20261024172815_DropShadowFkColumns-20261025012745.Designer`
- `20261025055855_AddReplacementRecordAndInstructorCommTables`
- `20261025055855_AddReplacementRecordAndInstructorCommTables.Designer`

## Frontend register

| Asset | Registered count |
|-------|------------------|
| Admin views | 0 |
| Instructor views | 0 |
| Route pages | 30 |
| Custom hooks | 3 |
| TS/TSX files | 50 |
| Test files | 0 |
| Open debits (TODO) | 0 |

### Admin view entries (0)


### Instructor view entries (0)


### Hook entries (3)

- `useNotificationPolling`
- `usePcSession`
- `useRealtime`

## Open investigations

All open work items are tracked in the issue registry with labels: `backend`, `frontend`, `security`, `testing`, `quality`, `docs`.

## Custodian directives

### To activate backend custody

    cd backend/LabTrack.CSharp/src/LabTrack.Api
    dotnet restore
    dotnet run

### To activate frontend custody

    cd frontend
    npm install
    npm run dev

### Registry endpoints

- Frontend : http://localhost:3000
- Swagger  : http://localhost:5000/swagger
- Health   : http://localhost:5000/health/live

---

Filed by automated registry on 2026-11-30 05:05:56
Seal: `CPD-20261130-010`
