# Design / Project Management System

Internal engineering and design operations platform for creating and maintaining project schedules, tracking daily task execution, managing design failure costs (with 4M root-cause analysis and file attachments), and monitoring personal and departmental KPIs. It is a **Vue 3** single-page application (PrimeVue + Tailwind CSS + Handsontable + Chart.js) backed by **FastAPI** and **Microsoft SQL Server**.

> This document reflects the actual implementation in the repository and explicitly flags incomplete, hardcoded, or ambiguous areas under [Open Questions / Notes for Review](#open-questions--notes-for-review).

---

## 1. System Overview & Purpose

### Core Business & Domain Purpose

The system supports engineering design teams (such as Electrical Design `Design (E)` and Mechanical Design `Design (M)`) across four primary operational areas:

1. **Executive Dashboard (`/`)**: High-level project and task completion distribution, overdue items (`Item_Delay_Date`), and items missing assignee metadata, with a live/demo mode switch and automatic demo fallback when the backend is unreachable.
2. **Project Management (`src/pages/01_ProjectMgm/`)**:
   - **Project Setup (`ProjectCreation.vue`)**: Create projects with main tasks, budgets, quantities, and newline-separated subtasks (pre-populated with standard DE/DM drawing and BOM milestones).
   - **Project Information Grid (`project_info.vue`)**: Spreadsheet-like hierarchical editor (Handsontable) supporting `Project Summary`, `Task Summary`, and `Full Detail` modes, weekend-excluding duration calculations, row insert/delete/bulk-update, and header-row updates.
   - **Daily Task Tracking (`project_daily_tasks.vue`)**: *(Added in latest phase)* Date-filtered daily plan/execution view with date navigation (`Today`, `Prev`, `Next`, `All Dates`), a live KPI ribbon, and inline editing/saving.
3. **Failure Cost (F-Cost) Management (`src/pages/02_Fcost/`)**: *(Added in latest phase)*
   - **Failure Cost Dashboard (`fcostDashboard.vue`)**: Financial and defect analytics (total USD loss, monthly trend, department breakdown, error catalog ranking, and 4M analysis charts) with multi-dimensional filtering and a slide-over detail drawer.
   - **Failure Cost Registry (`fcostList.vue`)**: Paginated, searchable, and filterable list of logged design errors.
   - **Failure Cost Entry (`fcostEntry.vue`)**: Create, edit, and soft-delete failure cost records with cascading department/error-catalog selection, conditional 4M root-cause fields, and multi-file attachment upload/removal stored on disk by `YYYY/MM`.
4. **KPI System (`src/pages/03_KpiSytem/`)**:
   - **Personal KPI (`personalKpi.vue`)**: Per-member task breakdown (`onTime`, `doing`, `delay`, `ahead`, `noPlan`, `notYetStart`) and drill-down modal.
   - **Department KPI (`deptKpi.vue`)**: Aggregated project, main-task, and sub-task KPIs segmented by `Design (E)` and `Design (M)`.

### High-Level Architecture

```mermaid
flowchart LR
    Browser[Vue 3 SPA] --> Router[Vue Router + Generated Pages/Layouts]
    Router --> Guard[Auth & Permission Guard]
    Guard --> Pages[Pages & Feature Components]
    Pages --> Stores[Pinia Stores: auth, failureCost]
    Pages --> Services[API Clients: projectService, fcostService, failureCostService]
    Stores --> Services
    Services -->|JSON / Multipart FormData| API[FastAPI Routes: project_routes.py]
    API --> Middleware[Request & Daily File Logger]
    Middleware --> LogFiles[(backend/app/log/YYYY/MM)]
    API --> Service[ProjectService]
    Service --> Builders[KPI, Dashboard, Fcost & Attachment Builders]
    Service --> FileUtil[file_attachments.py]
    FileUtil --> Disk[(Upload Dir: YYYY/MM)]
    Service --> Repo[ProjectRepository]
    Repo -->|pyodbc / ODBC Driver 18| SQL[(SQL Server: Design_System)]
```

| Layer | Location | Responsibility |
| --- | --- | --- |
| Frontend Bootstrap | [`src/main.js`](src/main.js) | Initializes Vue 3, Pinia, Router, PrimeVue (`Aura` theme, `ToastService`, `ConfirmationService`), and injects `EnCoApiClientService`. |
| Routing & Navigation | [`src/router.js`](src/router.js), [`src/utils/menu.js`](src/utils/menu.js) | Combines `vite-plugin-pages` / `vite-plugin-vue-layouts` routes with explicit F-Cost & daily-task redirects, enforces auth/permission guards, and builds the sidebar menu from `_meta.json` and `<route>` blocks. |
| State Management | [`src/stores/auth.js`](src/stores/auth.js), [`src/stores/failureCostStore.js`](src/stores/failureCostStore.js) | Persists gzip-compressed/Base64 user session in `localStorage`; manages F-Cost master data, filters, pagination, and dashboard state. |
| Frontend Services | [`src/services/projectService.js`](src/services/projectService.js), [`fcostService.js`](src/services/fcostService.js), [`failureCostService.js`](src/services/failureCostService.js) | Wraps `fetch` calls to FastAPI and client-side filtering/aggregation for Failure Cost views. |
| Backend Entry & Config | [`backend/main.py`](backend/main.py), [`backend/app/main.py`](backend/app/main.py), [`backend/app/config.py`](backend/app/config.py) | Configures FastAPI, CORS, request logging middleware, and loads `[DATABASE]`, `[KEY_PW]`, `[FILE_STORAGE]`, and `[API]` from `backend/config.ini` / env vars. |
| API Layer | [`backend/app/api/routes/project_routes.py`](backend/app/api/routes/project_routes.py), [`dependencies.py`](backend/app/api/dependencies.py), [`schemas.py`](backend/app/models/schemas.py) | Defines all HTTP endpoints, parses JSON/multipart payloads, injects per-request `ProjectService`, and validates Pydantic models. |
| Service & Builders | [`backend/app/services/project_service.py`](backend/app/services/project_service.py) & `*_builder.py` | Orchestrates project/F-Cost/auth workflows, transforms raw SQL rows into KPI/dashboard/attachment payloads, and coordinates file storage. |
| Repository & DB | [`backend/app/repositories/project_repository.py`](backend/app/repositories/project_repository.py), [`database.py`](backend/app/core/database.py) | Opens per-request `pyodbc` connections (ODBC Driver 18) and executes SQL Server stored procedures and `DS_PM_Item` queries. |

---

## 2. Project Structure & Module Responsibilities

```text
.
├── index.html                                  # HTML shell ("Project Management System")
├── package.json                                # Frontend dependencies & Vite scripts
├── vite.config.js                              # Vite config; reads [API] link_access from backend/config.ini
├── tailwind.config.js / postcss.config.js      # Tailwind CSS & PrimeUI styling config
├── src/
│   ├── main.js                                 # App entry, PrimeVue, Pinia, Router, EnCoApiClientService
│   ├── App.vue                                 # Root <RouterView /> + global <Toast />
│   ├── router.js                               # Generated routes + F-Cost/daily-tasks aliases + auth guard
│   ├── layouts/
│   │   ├── default.vue                         # Main shell: collapsible sidebar, PanelMenu, logout confirm
│   │   └── authentication.vue                  # Centered auth layout for /login
│   ├── stores/
│   │   ├── auth.js                             # User login/logout, gzip+Base64 localStorage, hasPermission()
│   │   └── failureCostStore.js                 # F-Cost master data, records, pagination, filters, dashboard
│   ├── services/
│   │   ├── projectService.js                   # Project, Auth, KPI, Dashboard, and Common Data API calls
│   │   ├── fcostService.js                     # Live FastAPI calls for /fcost/* (including FormData uploads)
│   │   ├── failureCostService.js               # Client-side F-Cost filtering, pagination & dashboard metrics
│   │   ├── Analytics/analyticsService.js       # Static/mock analytics data helper
│   │   └── EnCo/                               # EnCoApiClientService & EnCoCrytoService (legacy/template)
│   ├── mock/
│   │   └── failureCostMockData.js              # Initializes F-Cost master data & errorList via /fcost/commondata
│   ├── utils/
│   │   └── menu.js                             # Builds PanelMenu tree from generated routes + _meta.json
│   ├── pages/                                  # File-based routes (vite-plugin-pages)
│   │   ├── index.vue                           # Executive Dashboard (/) with Live/Demo switch
│   │   ├── 01_ProjectMgm/
│   │   │   ├── _meta.json                      # Menu label: "Project Management"
│   │   │   ├── ProjectCreation.vue             # Create project + main tasks + newline subtasks
│   │   │   ├── project_info.vue                # Full Handsontable grid (Project/Task/Full modes)
│   │   │   └── project_daily_tasks.vue         # Daily task review & editing grid (Actual End / Plan End)
│   │   ├── 02_Fcost/
│   │   │   ├── _meta.json                      # Menu label: "Failure Cost"
│   │   │   ├── fcostDashboard.vue              # F-Cost KPIs, 4 charts, filters, recent incidents
│   │   │   ├── fcostList.vue                   # Paginated F-Cost registry + detail drawer
│   │   │   └── fcostEntry.vue                  # Create / edit / delete F-Cost record + file attachments
│   │   ├── 03_KpiSytem/                        # (Renamed from 02_KpiSytem)
│   │   │   ├── _meta.json                      # Menu label: "KPI System"
│   │   │   ├── deptKpi.vue                     # Department KPI dashboard
│   │   │   └── personalKpi.vue                 # Personal KPI dashboard & member modal
│   │   ├── System/
│   │   │   ├── _meta.json                      # Hidden from sidebar
│   │   │   ├── login.vue                       # /login + inline Change Password form
│   │   │   ├── 403.vue / 404.vue               # Forbidden & Not Found pages
│   │   ├── Analytics/, Monitoring/, EnCo/, Info/, Settings/
│   │   │   └── ...                             # Hidden/stubbed template or admin-only routes
│   └── components/
│       ├── Dashboard/DashboardDataTable.vue    # Missing-assignee & overdue task tables on /
│       ├── FailureCost/                        # FailureCostFilter, KpiCards, Charts, Table, DetailDrawer
│       ├── KPI_System/                         # Dept & Personal KPI cards, charts, tables, modals
│       ├── Monitoring/, Analytics/             # X6 machine nodes & StatCard components
└── backend/
    ├── main.py                                 # Exports `app` for Uvicorn (`uvicorn main:app`)
    ├── config.ini                              # Local INI config (gitignored; required by backend & Vite)
    ├── requirements.txt                        # fastapi, python-multipart, uvicorn, sqlalchemy, pyodbc, pymssql
    └── app/
        ├── main.py                             # FastAPI app, CORS origins, logging middleware, router
        ├── config.py                           # Loads config.ini & env vars (DB, key, file dir, API URL)
        ├── api/
        │   ├── dependencies.py                 # `get_project_service()` per-request DB -> Repo -> Service
        │   └── routes/project_routes.py        # All FastAPI endpoints
        ├── core/
        │   ├── database.py                     # `get_db_connection()` context manager (ODBC Driver 18)
        │   ├── exceptions.py                   # `ServiceError(message, status_code)`
        │   └── middleware.py                   # HTTP access log & daily business log (`PM_log_tracking_*.log`)
        ├── models/schemas.py                   # Pydantic request/response models
        ├── repositories/project_repository.py  # SQL Server stored procedures & direct SQL on DS_PM_Item
        ├── services/
        │   ├── project_service.py              # Business orchestration, status logic, file handling
        │   ├── attachment_data_builder.py      # Normalizes attachment metadata & builds download URLs
        │   ├── fcost_data_builder.py           # Aggregates /fcost/commondata multi-condition payload
        │   ├── personal_kpi_builder.py         # Aggregates personal KPI metrics from raw KPI rows
        │   ├── dept_kpi_builder.py             # Builds hierarchical Project -> MainTask -> SubTask KPIs
        │   └── dashboard_builder.py            # Computes dashboard progress buckets (0%, 1-25%, ..., 100%)
        ├── utils/
        │   ├── file_attachments.py             # Saves/resolves F-Cost uploads under <upload_dir>/YYYY/MM/
        │   └── security.py                     # Reversible XOR hex password encryption
        └── log/                                # Auto-created daily logs: YYYY/MM/PM_log_tracking_YYYY_MM_DD.log
```

---

## 3. End-to-End Process Flows (Code-Level)

### 3.1 Request Lifecycle, Authentication & Permissions

1. **Frontend Guard (`src/router.js`)**:
   - Before every route navigation, `router.beforeEach` checks `authStore.isAuthenticated` (loaded from `localStorage.getItem('user_data')`, which stores gzip-compressed, Base64-encoded JSON via `pako`).
   - Unauthenticated users are redirected to `/login`; authenticated users visiting `/login` are redirected to `/`.
   - If `to.meta.permission` is defined, `authStore.hasPermission(to.meta.permission)` checks whether `user.userConfig` contains **at least one** matching permission code (OR logic); otherwise the user is redirected to `/403`.
2. **Login Flow (`src/pages/System/login.vue` -> `POST /Common/Login`)**:
   - In `import.meta.env.DEV`, `authStore.login()` supports two local mock accounts (`dev`/`dev` with `['EXAMPLE_OTHER_PERMISSION', 'admin']`, and `test`/`test` with `[]`). Note that `dev`/`dev` does not set `employeeId`, which blocks `fcostEntry.vue` on mount.
   - Real login posts `{ ldapName: "Local", userId, password }` to `POST /Common/Login`.
   - `ProjectService.login()` encrypts the password via `encrypt_password()` in [`backend/app/utils/security.py`](backend/app/utils/security.py) (XOR against `[KEY_PW] key`, default `"LSELECTRIC"`, uppercase hex).
   - `ProjectRepository.check_login()` executes `EXEC DS_PM_Check_User_Login ?, ?` and `EXEC DS_PM_Get_Permission_Codes ?`, splitting `permission_codes` by `;` into `userConfig` and returning `userId`, `displayName`, `email`, `userConfig`, and `employeeId`.
3. **Backend Per-Request Lifecycle**:
   - [`backend/app/core/middleware.py`](backend/app/core/middleware.py) (`register_request_logging`) intercepts non-`OPTIONS` requests, inspects `query_params` (`userId`/`user_id`) or the JSON request body to infer `user_id`, times the request, and logs `IP | User | Method | Path | Status | Duration` to `backend/app/log/YYYY/MM/PM_log_tracking_YYYY_MM_DD.log`.
   - [`get_project_service()`](backend/app/api/dependencies.py) opens a fresh `pyodbc` connection via `get_db_connection()`, instantiates `ProjectRepository(conn)` and `ProjectService(repository)`, and closes the connection when the request completes.

#### Frontend Permission Codes

| Permission Code | Where Enforced | Grants Access To |
| --- | --- | --- |
| `DS_PMS_PC` | `ProjectCreation.vue` route meta & sidebar | Project Setup (`/01_ProjectMgm/ProjectCreation`) |
| `DS_PMS_PI` | `project_info.vue` & `project_daily_tasks.vue` route meta & sidebar | Project Info Grid & Daily Tasks |
| `DS_PMS_PI_M` | `project_info.vue` & `project_daily_tasks.vue` (`cells`, `beforeBeginEditing`, `beforeRemoveRow`, `beforeChange`, `calculateAndSave`) | Deleting rows and editing existing `plan_start` / `plan_end` values on persisted rows |
| `DS_PMS_PK` | `personalKpi.vue` route meta & sidebar | Personal KPI page |
| `DS_PMS_DK` | `deptKpi.vue` & `02_Fcost/*` (`["DS_PMS_DK", "admin"]`) route meta & sidebar | Department KPI & Failure Cost pages |
| `admin` | `02_Fcost/*`, `EnCo/Test.vue`, `Monitoring/Machine.vue` | Failure Cost module & hidden admin pages |

---

### 3.2 Project Creation Flow

```mermaid
sequenceDiagram
    participant UI as ProjectCreation.vue
    participant Svc as projectService.createProject
    participant API as POST /projects
    participant PS as ProjectService.create_project
    participant Repo as ProjectRepository
    participant DB as SQL Server

    UI->>UI: Validate general (no, projectNumber, projectName) & items (main_task, budget)
    UI->>Svc: createProject({ general, items, userId })
    Svc->>API: POST /projects
    API->>PS: create_project(payload, userId)
    PS->>Repo: check_duplicate_task(no, items)
    Repo->>DB: EXEC USP_DS_Check_Duplicate_Task project_id, main_task
    alt Any main_task exists
        PS-->>API: ServiceError(400, "Main task: ... existed")
    else No duplicates
        PS->>Repo: create_project(no, projectNumber, projectName, userId)
        Repo->>DB: EXEC [Design_System].[dbo].[USP_PM_Create_Project]
        DB-->>Repo: "Project created successfully"
        PS->>PS: Split item.subtasks on "\n" into ordered rows (ord_no = 1..N)
        PS->>Repo: insert_project_items(no, rows, userId)
        Repo->>DB: INSERT INTO [Design_System].[dbo].[DS_PM_Item] (executemany)
        PS->>PS: log_daily() project creation & row count
        PS-->>UI: { success: true, message, id }
    end
```

---

### 3.3 Project Maintenance & Daily Tasks (`project_info.vue` & `project_daily_tasks.vue`)

Both [`project_info.vue`](src/pages/01_ProjectMgm/project_info.vue) and [`project_daily_tasks.vue`](src/pages/01_ProjectMgm/project_daily_tasks.vue) load flat detail rows via `GET /projects/details` (`EXEC [Design_System].[dbo].[USP_PM_Get_Project_Detail]`) and transform them client-side with `buildProjectHierarchy()` into three row types:

- `project` (`is_header: true`, `rowType: 'project'`) — aggregated project summary
- `task` (`is_header: true`, `rowType: 'task'`) — aggregated main-task summary
- `detail` (`is_header: false`, `rowType: 'detail'`) — persisted `DS_PM_Item` rows (`id_item` present) or newly inserted unsaved rows

**Derived Calculations (Frontend)**:
- **Progress (`getRowProcess`)**: `100` if `plan_start`, `plan_end`, `actual_start`, and `actual_end` are all non-empty; otherwise `0`.
- **Duration (`calculateDays` / `calculateUniqueActiveDays`)**: Counts **weekdays only** (excludes Saturday `6` and Sunday `0`) between start and end dates; header rows count unique active weekdays across child rows.
- **Row/Header Status (`getTaskStatus` / `getHeaderStatus`)**: `No plan` -> `Not yet start` -> `Doing` -> `Delay` (if `actual_end > plan_end`) or `On Time` (note: `"Ahead of schedule"` is commented out in the grid UI and mapped to `"On Time"`).

**Mutation Tracking & Save Order (`calculateAndSave`)**:
1. **Row Deletions (`beforeRemoveRow` -> `POST /project-items/delete`)**: Requires `DS_PMS_PI_M`. Tracks `id_item` in `deletedItemIds`. Confirms via `window.confirm()`, blocks batches of `>= 500` items, and sends comma-separated `item_ids` to `EXEC USP_DS_PM_Delete_Item_Data ?, ?`.
2. **Row Insertions (`afterCreateRow` -> `POST /project-items/insert`)**: Copies `project_id`, `project_number`, `project_name`, `task_no`, `main_task` from the preceding row and increments `order_no`. On save, `ProjectService.insert_project_row()` sorts by `order_no`, groups consecutive `order_no` rows sharing `(project_id, task_no, main_task)` into batches, serializes each batch to JSON, and executes `EXEC [Design_System].[dbo].[USP_PM_Insert_Row_Data_Batch] ?`.
3. **Detail Bulk Updates (`afterChange` -> `PUT /project-items/bulk-update`)**: Tracks modified `id_item` values in `changedRows` and sends `ProjectItemUpdate[]` to `ProjectRepository.bulk_update_items()` (`UPDATE [Design_System].[dbo].[DS_PM_Item] ... WHERE id_item=?` via `executemany`).
4. **Header Updates (`afterChange` on `is_header` -> `PUT /project-items/header-update`)**: Editing `main_task`, `qty`, `budget`, or `actual_cost` on a header row adds the row to `modifiedHeaderRows` (and `main_task`, `qty`, and `actual_cost` also propagate to child detail rows). On save, `ProjectRepository.update_header_project()` runs `EXEC [Design_System].[dbo].[USP_PM_Update_Project_Header] ?, ?, ?, ?, ?, ?, ?` inside a transaction, rolling back if any call returns `Code != 200`.

**Daily Task Filtering (`project_daily_tasks.vue`)**:
- Defaults `selectedDate` to today (`YYYY-MM-DD`) and exposes `Prev`, `Next`, `DatePicker`, `Today`, and `All Dates` controls.
- `rebuildTableData()` filters `rawRows` by `toDateString(row.actual_end) === targetDate` before calling `buildProjectHierarchy()`. *(See [Open Questions / Notes for Review](#open-questions--notes-for-review) regarding `dateStats` and empty-state text referencing `plan_end`.)*

---

### 3.4 Failure Cost (F-Cost) Workflow & Attachment Storage

```mermaid
sequenceDiagram
    participant UI as fcostEntry.vue / fcostList.vue
    participant Store as useFailureCostStore
    participant Svc as fcostService.js
    participant API as FastAPI (/fcost/*)
    participant PS as ProjectService
    participant FS as file_attachments.py
    participant DB as SQL Server

    Note over UI,DB: 1. Initial Load (Master Data + Error List)
    UI->>Store: fetchMasterData() / fetchRecords()
    Store->>Svc: POST /fcost/commondata { userId, condition? }
    API->>PS: FcostDataBuilder + AttachmentDataBuilder.enrich_rows()
    PS->>DB: EXEC USP_PM_FC_Get_Common_Data (All_Departments, Error_Catalog, 4M, All_Projects, All_Users, Error_List)
    DB-->>UI: Master data + records with public downloadUrl attachments

    Note over UI,DB: 2. Create / Edit Record with Attachments
    UI->>Svc: POST /fcost/createlistitem OR PUT /fcost/editerrorlist (multipart/form-data: payload JSON + files[])
    API->>PS: create_failure_cost_list / update_failure_cost_list
    PS->>DB: EXEC USP_PM_FC_Create_List_Item / USP_PM_FC_Update_Error_List
    alt Uploads provided & SP succeeded
        PS->>FS: save_attachment(upload) -> <upload_dir>/YYYY/MM/<uuid4><ext>
        PS->>DB: EXEC USP_PM_FC_Insert_Error_Attachments
    end
    alt removedAttachmentFileNames provided (Edit only)
        PS->>DB: EXEC USP_PM_FC_Remove_Error_List_Attachments
    end
    PS-->>UI: { success, data, attachmentsSuccess? }
```

Key implementation details in the F-Cost module:
- **Client-side querying (`failureCostService.js`)**: `getFailureCosts()` fetches `Error_List` via `POST /fcost/commondata` (cached master data loaded once via `initializeFailureCostMockData()`), then applies date range, department, project, PIC, checker, error catalog, 4M, status, keyword search, and pagination in the browser.
- **Conditional 4M Rule (`fcostEntry.vue`)**: When the selected `analysis4MId` matches `"customer comments (khách hàng comments)"` (case-insensitive), the **Correction**, **Root Cause**, and **Prevention** fields are hidden and excluded from required-field validation.
- **Attachment Enrichment & Download**: `AttachmentDataBuilder.enrich_rows()` parses single-file fields, JSON arrays, or comma-separated `FileNames`/`FilePaths`/`FileSizes`/`ContentTypes` returned by SQL Server, strips internal server paths, and synthesizes `downloadUrl` using `get_api_base_url()` + `/fcost/attachments/{stored_name}?download_name={fileName}`. `resolve_stored_attachment()` safely prevents path traversal and searches `<upload_directory>` (including `YYYY/MM` subdirectories) for `{stored_name}`.

---

### 3.5 Project Summary, KPI & Executive Dashboard Aggregation

- **Project Status Summary (`GET /projects/summary`)**: `ProjectService.get_project_summary()` executes `USP_PM_Get_Project_Summary`, groups rows by `project_id`, computes earliest `plan_start` / `actual_start` and latest `plan_end` / `actual_end`, and classifies each project using `_get_project_status()`:

| Condition | Status | Included in `completed_projects` |
| --- | --- | --- |
| No `plan_start` and no `plan_end` | `No plan` | No |
| No `actual_start` and no `actual_end` | `Not yet start` | No |
| `actual_start` present, no `actual_end` | `On going` | No |
| `actual_end > plan_end` | `Delay` | Yes |
| `actual_end < plan_end` | `Ahead of schedule` | Yes |
| Other completed `actual_end` | `On Time` | Yes |

- **KPI Builders (`GET /kpi/personal`, `GET /kpi/dept`)**: Both endpoints execute `EXEC [Design_System].[dbo].[USP_PM_Get_KPI_Summary] 'Get_all'`.
  - `PersonalKPIBuilder` aggregates counts per `assignee` (case-insensitive key) and computes `totalSummary`.
  - `DeptKPIBuilder` groups rows into `Project -> MainTask -> SubTask` hierarchies and aggregates subtask counts for `Design (E)` and `Design (M)`.
- **Executive Dashboard (`src/pages/index.vue`)**: Calls `GET /dashboard/summary` (`DashboardBuilder` buckets `progress` into `0%`, `1-25%`, `26-50%`, `51-75%`, `76-99%`, `100%`), `GET /dashboard/itemmissing`, and `POST /projects/commondata` (`condition: "Item_Delay_Date"`). If live loading fails, it displays an error banner and switches to `Demo Dataset`.

---

## 4. Data & Integration Touchpoints

### 4.1 Backend API Surface

All endpoints are mounted directly at the root (no `/api` prefix) in [`backend/app/api/routes/project_routes.py`](backend/app/api/routes/project_routes.py):

| Method | Path | Request Payload / Query | Response / Purpose |
| --- | --- | --- | --- |
| `GET` | `/health` | — | Health check (`{"status": "ok"}`). |
| `GET` | `/testconnection` | — | Runs `get_project_details()` to verify SQL Server connectivity. |
| `POST` | `/Common/Login` | `LoginRequest` (`ldapName`, `userId`, `password`) | Authenticates user and returns `user` + `userConfig` permissions. |
| `POST` | `/changeuserpw` | `ChangePasswordRequest` (`userId`, `currentPassword`, `newPassword`) | Updates user password via `USP_DS_PM_ChangeUserPassword`. |
| `POST` | `/projects` | `ProjectPayload` (`general`, `items`, `userId`) | Creates project header and splits newline subtasks into `DS_PM_Item`. |
| `GET` | `/projects/details` | *(Frontend sends `?userId=...`; ignored by handler)* | Returns all project detail rows from `USP_PM_Get_Project_Detail`. |
| `GET` | `/projects/summary` | *(Frontend sends `?userId=...`; ignored by handler)* | Returns aggregated project status counts. |
| `POST` | `/projects/commondata` | `FailureCostResponse` (`userId`, `condition`) | Runs `USP_PM_Get_Common_Data` (used with `condition: "Item_Delay_Date"`). |
| `POST` | `/project-items/delete` | `DeleteRowRequest` (`item_ids`, `user_id`) | Deletes comma-separated item IDs via `USP_DS_PM_Delete_Item_Data`. |
| `POST` | `/project-items/insert` | `list[InsertRowRequest]` | Groups consecutive `order_no` items and calls `USP_PM_Insert_Row_Data_Batch`. |
| `PUT` | `/project-items/bulk-update` | `list[ProjectItemUpdate]` | Bulk-updates `DS_PM_Item` rows by `id_item`. |
| `PUT` | `/project-items/header-update` | `list[dict]` (`project_id`, `task_no`, `main_task`, `qty`, `budget`, `actual_cost`, `user_id`) | Transactional header update via `USP_PM_Update_Project_Header`. |
| `GET` | `/kpi/personal` | *(Frontend sends `?userId=...`; ignored by handler)* | Returns `totalSummary`, `personalKpiSummary`, `personalKpiDetail`. |
| `GET` | `/kpi/dept` | *(Frontend sends `?userId=...`; ignored by handler)* | Returns `deptKpiSummary`, `deptKpiDetail`. |
| `GET` | `/dashboard/summary` | *(Frontend sends `?userId=...`; ignored by handler)* | Returns task count buckets from `USP_PM_Dashboard_Summary`. |
| `GET` | `/dashboard/itemmissing` | *(Frontend sends `?userId=...`; ignored by handler)* | Returns rows missing assignee data (`USP_PM_Get_Item_Missing_Data`). |
| `POST` | `/fcost/commondata` | `FailureCostResponse` (`userId`, `condition?`) | If `condition` omitted, returns full F-Cost bundle via `FcostDataBuilder`; else queries single condition. |
| `POST` | `/fcost/createlistitem` | JSON or `multipart/form-data` (`payload` JSON + `files[]`) | Creates F-Cost record and saves uploaded attachments. |
| `PUT` | `/fcost/editerrorlist` | JSON or `multipart/form-data` (`payload` JSON + `files[]`) | Updates F-Cost record, saves new attachments, and removes listed filenames. |
| `PUT` | `/fcost/delerroritem` | `dict` (`errorId`, `updatedBy`) | Soft-deletes/removes F-Cost record via `USP_PM_FC_Remove_Error_List`. |
| `GET` | `/fcost/attachments/{stored_name}` | Optional `?download_name=...` | Streams stored attachment file from upload directory (`FileResponse`). |

### 4.2 SQL Server Contracts (Referenced in `ProjectRepository`)

Database schemas and stored-procedure definitions are external to this repository. [`ProjectRepository`](backend/app/repositories/project_repository.py) depends on the following objects in SQL Server (`Design_System.dbo`):

- **Direct Table Access**: `DS_PM_Item` (`INSERT` during project creation; `UPDATE ... WHERE id_item=?` during bulk update).
- **Project & Auth Stored Procedures**: `USP_DS_Check_Duplicate_Task`, `USP_PM_Create_Project`, `USP_PM_Get_Project_Detail`, `USP_PM_Get_Project_Summary`, `USP_DS_PM_Delete_Item_Data`, `USP_PM_Insert_Row_Data_Batch`, `USP_PM_Update_Project_Header`, `DS_PM_Check_User_Login`, `DS_PM_Get_Permission_Codes`, `USP_DS_PM_ChangeUserPassword`, `USP_PM_Get_KPI_Summary`, `USP_PM_Dashboard_Summary`, `USP_PM_Get_Item_Missing_Data`, `USP_PM_Get_Common_Data`.
- **Failure Cost Stored Procedures**: `USP_PM_FC_Get_Common_Data`, `USP_PM_FC_Create_List_Item`, `USP_PM_FC_Update_Error_List`, `USP_PM_FC_Remove_Error_List`, `USP_PM_FC_Insert_Error_Attachments`, `USP_PM_FC_Remove_Error_List_Attachments`.

### 4.3 Configuration & Environment Variables

#### Backend (`backend/config.ini` + Environment Overrides)

`backend/config.ini` is **gitignored** (`.gitignore`) and read by both [`backend/app/config.py`](backend/app/config.py) and [`vite.config.js`](vite.config.js):

```ini
[DATABASE]
server = localhost
database = Design_System
username = your_db_user
password = your_db_password
port = 1433

[KEY_PW]
key = LSELECTRIC

[FILE_STORAGE]
upload_directory = D:\Workplace\03_Testing\PM_System\Failure_Cost_File

[API]
link_access = http://127.0.0.1:8000
```

| INI Section / Key | Env Variable Override | Default | Purpose |
| --- | --- | --- | --- |
| `[DATABASE] server` | `DB_SERVER` | `localhost` | SQL Server host |
| `[DATABASE] database` | `DB_NAME` | `master` | Target database name |
| `[DATABASE] username` | `DB_USERNAME` | `""` | SQL Server login user |
| `[DATABASE] password` | `DB_PASSWORD` | `""` | SQL Server login password |
| `[DATABASE] port` | `DB_PORT` | `1433` | SQL Server port (note: `database.py` connection string does not append `port`) |
| `[KEY_PW] key` | *(None — see note below)* | `LSELECTRIC` | XOR key for password encryption (`config.py` calls `os.getenv("", ...)`!) |
| `[FILE_STORAGE] upload_directory` | `FCOST_UPLOAD_DIRECTORY` | `D:\Workplace\03_Testing\PM_System\Failure_Cost_File` | Root directory for F-Cost attachments (`YYYY/MM/<uuid4><ext>`) |
| `[API] link_access` | `API_BASE_URL` | `""` | Backend base URL used to construct attachment `downloadUrl` links |

> **Important Vite Coupling**: [`vite.config.js`](vite.config.js) reads `backend/config.ini` (`[API] link_access`) at build/dev startup to define `import.meta.env.VITE_API_BASE` whenever `process.env.VITE_API_BASE` is unset. If `backend/config.ini` is missing or lacks `[API] link_access`, `npm run dev` / `npm run build` will throw an error unless `VITE_API_BASE` is set in the shell.

#### Frontend Environment Variables & CORS

- `VITE_API_BASE`: Used by `projectService.js`, `fcostService.js`, and `stores/auth.js` (auto-populated by `vite.config.js` from `backend/config.ini` `[API] link_access` or `process.env.VITE_API_BASE`).
- `VITE_API_BASE_URL`: Used only by `EnCoApiClientService` in [`src/main.js`](src/main.js) (defaults to `"http://localhost:5067"`).
- **CORS**: Allowed origins are hardcoded in [`backend/app/main.py`](backend/app/main.py) (`localhost:5173`, `localhost:8000`, and internal IPs `10.13.227.253`, `10.13.227.119`). Add your dev/prod origin there if running on a different host/port.

---

## 5. Local Setup & Developer Onboarding Guide

### Prerequisites

- **Node.js & npm** (compatible with Vite 5 / Vue 3.5)
- **Python 3.10+** (code uses `dict | list` union types)
- **Microsoft ODBC Driver 18 for SQL Server** installed on the backend host
- Network access to the SQL Server instance hosting `Design_System` and its stored procedures

### Installation & Running Locally

1. **Create `backend/config.ini`** using the template in [Section 4.3](#backend-backendconfigini--environment-overrides) with your SQL Server credentials and `[API] link_access = http://127.0.0.1:8000`.
2. **Start the Backend**:
   ```powershell
   Set-Location backend
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   uvicorn main:app --reload --host 127.0.0.1 --port 8000
   ```
3. **Start the Frontend** (from repository root in a second terminal):
   ```powershell
   npm install
   npm run dev
   ```
4. **Build & Preview Production Bundle**:
   ```powershell
   npm run build
   npm run preview
   ```
   Build output is written to `dist/`.

### Verification & Smoke Checks

- **Backend Health & DB**: Hit `GET http://127.0.0.1:8000/health` (`{"status": "ok"}`) and `GET http://127.0.0.1:8000/testconnection` to confirm SQL Server connectivity.
- **Logs**: Inspect `backend/app/log/YYYY/MM/PM_log_tracking_YYYY_MM_DD.log` for request timings and business operation logs.
- **Dev Login**: Open `/login`. In Vite dev mode, `dev`/`dev` logs in with `admin` permission (note: no `employeeId` is populated on mock users, so F-Cost entry creation/edit requires a real SQL Server login with `employeeId`).
- **Automated Tests**: No automated test suite or linter script is currently configured in `package.json` or `backend/`. Verify changes manually across affected UI pages, network payloads, and SQL Server results.

---

## 6. How to Extend / Add New Features

### Adding a New Backend Endpoint

1. **Schema**: Define request/response Pydantic models in [`backend/app/models/schemas.py`](backend/app/models/schemas.py).
2. **Repository**: Add SQL/stored-procedure calls in [`backend/app/repositories/project_repository.py`](backend/app/repositories/project_repository.py), always closing cursors in `finally` and committing/rolling back writes explicitly.
3. **Service / Builder**: Add orchestration in [`backend/app/services/project_service.py`](backend/app/services/project_service.py) (or extract a dedicated `*Builder` class in `backend/app/services/` for complex transformations). Raise `ServiceError(message, status_code)` for business-rule failures.
4. **Route**: Register the route in [`backend/app/api/routes/project_routes.py`](backend/app/api/routes/project_routes.py) with `service: ProjectService = Depends(get_project_service)`.
5. **CORS / Config**: If adding new config keys, expose them via [`backend/app/config.py`](backend/app/config.py) with `os.getenv(...)` fallback.

### Adding a New Frontend Page or Module

1. **Route & Menu**: Create a `.vue` file under `src/pages/<ModuleFolder>/`. `vite-plugin-pages` auto-generates the route, and [`src/utils/menu.js`](src/utils/menu.js) auto-generates the sidebar entry.
   - Add `_meta.json` in the folder to set the group `title` and `icon` (or `"hidden": true`).
   - Add a `<route>{ "meta": { "title": "...", "icon": "...", "permission": ["..."] } }</route>` block to the `.vue` file.
   - If you need custom URL aliases or `:id` params, add redirects in [`src/router.js`](src/router.js).
2. **Service & Store**: Add `fetch` calls in `src/services/` using `import.meta.env.VITE_API_BASE`, and shared reactive state in `src/stores/`.

### Common Pitfalls to Avoid

- **Handsontable Derived vs. Persisted Rows**: Header/summary rows (`is_header: true`) in `project_info.vue` and `project_daily_tasks.vue` do not have an `id_item` and must never be sent to `/project-items/bulk-update` or `/project-items/delete` — they go through `/project-items/header-update`.
- **Single-Row vs. Group Propagation**: Editing `main_task`, `qty`, or `actual_cost` on a header row propagates changes to all detail rows in that group; editing `budget` does not.
- **F-Cost Attachment Deletion**: Deleting an existing attachment in `fcostEntry.vue` passes `fileName` in `removedAttachmentFileNames` to `USP_PM_FC_Remove_Error_List_Attachments`, which marks/removes the DB attachment record; the physical file on disk is not unlinked during removal.
- **Missing `employeeId` in Session**: F-Cost entry/delete operations require `authStore.user.employeeId`; users with stale `localStorage` sessions from before `employeeId` was added must log out and back in.

---

## 7. Security & Operational Constraints

- **Session Storage**: `user_data` in `localStorage` is gzip-compressed + Base64 JSON (`pako`), **not** encrypted.
- **Password Obfuscation**: `encrypt_password()` uses reversible XOR hex encoding, not a cryptographic hash, and currently executes `print(key)` on call.
- **Frontend-Only Authorization**: Route guards and `DS_PMS_PI_M` checks run in the browser; FastAPI endpoints do not validate JWTs or session tokens and rely on trusted internal network access.
- **Database Transport**: `get_db_connection()` sets `Encrypt=no` and `TrustServerCertificate=yes`.
- **Request Logging**: `middleware.py` reads request bodies to extract `userId`; avoid sending sensitive tokens/passwords in unencrypted loggable fields (note `/Common/Login` and `/changeuserpw` bodies are only parsed for `userId`, not logged verbatim).

---

## 8. Open Questions / Notes for Review

The following behaviors/quirks exist in the current codebase and should be reviewed or verified before modifying related modules:

1. **`project_daily_tasks.vue` Date Filter vs. KPI Label Mismatch**: `rebuildTableData()` filters grid rows by `row.actual_end === targetDate` (per commit `bd1a8b4`), whereas `dateStats` (line 368) and the empty-state banner (`Không tìm thấy công việc nào có Plan End vào ngày ...`, line 203) still filter/reference `plan_end`. Additionally, `afterCreateRow` (line 878) calls `setDataAtRowProp(..., 'actual_date', defaultActualDate)` for a non-existent `actual_date` column instead of `actual_end`, though `payloadRow.actual_end` falls back to `defaultActualDate`.
2. **`project_info.vue` Header-Only Save Early Return**: In `project_info.vue` line 232, `calculateAndSave()` checks `if (!hasDeletes && !hasInserts && !hasUpdates)` without checking `headerHasChanges` (unlike `project_daily_tasks.vue` line 489). Saving after editing *only* a header `budget` exits early without calling `saveHeaderItems()`.
3. **`backend/app/config.py` Empty Env Var Key**: `get_key_config()` calls `os.getenv("", section.get("key", "LSELECTRIC"))` (line 34), so no environment variable can override `[KEY_PW] key`.
4. **`ProjectRepository.update_fcost_list` `@UpdatedBy` Parameter**: Line 439 passes `payload.get("createdBy")` to `@UpdatedBy = ?` instead of `payload.get("updatedBy") or payload.get("createdBy")`.
5. **`fcostDashboard.vue` "Reset Mock Data" Button**: Calls `store.resetToInitialDataset()`, which writes `initialFailureCostRecords` to `localStorage`, even though `loadRecords()` in `failureCostService.js` fetches live records from `POST /fcost/commondata` (falling back to `initialFailureCostRecords` only on API error).
6. **Unused Frontend `userId` Query Params & Mixed Base URL Vars**: `GET /projects/details`, `GET /projects/summary`, `GET /kpi/personal`, `GET /kpi/dept`, `GET /dashboard/summary`, and `GET /dashboard/itemmissing` accept no `userId` query parameter in FastAPI even though `projectService.js` sends `?userId=...`. Separately, `src/main.js` still reads `VITE_API_BASE_URL` while all active services read `VITE_API_BASE`.
7. **SQL Server Port & Deployment Infrastructure**: `DB_PORT` is loaded in `config.py` but omitted from the `pyodbc` connection string in `database.py`. No Dockerfile, CI/CD pipeline, automated tests, or SQL migration scripts are present in this repository (`Design_System` stored procedures are managed externally).
8. **Hidden / Stubbed Modules**: `Analytics/Overview.vue`, `Monitoring/Machine.vue`, `EnCo/Test.vue`, `Settings/Profile.vue`, and `Info/**` are marked `hidden: true` and use static/demo or template code.
