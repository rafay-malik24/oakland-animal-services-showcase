# Architecture

This page covers the container (C2) and component (C3) views of the Oakland Animal Services portal, the request lifecycle, authentication and roles, the data and key design, deployment, and the frontend structure. The system context (C1) view is in the [overview](overview.md#architecture).

Everything here describes the code in the [source repository](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services) as of the end of the Spring 2026 term. Where the code has moved on from an ADR or an older diagram, this page follows the code.

## Containers (C2)

```mermaid
flowchart LR
    people(["Volunteers, staff, admins"])
    qr["Printed kennel QR codes"]
    subgraph portal["OAS Portal"]
        spa["React SPA<br/>runs in the browser"]
        api["Express API<br/>Node.js, TypeScript"]
    end
    ddb[("DynamoDB<br/>Users, RefreshTokens,<br/>Notes, ActivityLog,<br/>PetCompatibility")]
    rgp["RescueGroups API proxy"]
    rg[("RescueGroups<br/>animals and journals")]
    llm["OpenAI API<br/>gpt-4o-mini"]

    people -->|scan| qr
    qr -->|"URL with species and kennel"| spa
    people -->|"sign in and browse"| spa
    spa -->|"REST, JSON, Bearer JWT"| api
    api -->|"AWS SDK v3"| ddb
    api -->|"HTTPS with bearer token"| rgp
    rgp --> rg
    api -->|"chat completion"| llm
```

The system has two containers of our own.

The React SPA is a Create React App build. It handles sign-in state, routing by URL query parameters, the animal pages, the note forms, the duplicate-note search, the activity log and user management screens, and QR label generation. QR codes and PDFs are generated in the browser.

The Express API is a TypeScript server that owns authentication, role checks, validation, rate limiting, the audit log and all calls to outside services. With `SERVE_FRONTEND=true` it also serves the built SPA, so one container can handle both.

Around them are three outside systems. DynamoDB holds the portal's own data. RescueGroups is where the shelter's animal records already live, reached through a proxy endpoint with a bearer token. ADR-003 notes that shelter data from PetPoint reaches RescueGroups in fields whose names do not match their contents. OpenAI generates the note summaries.

The team's original C2 drawing labeled the website as Electron.js. The code is a React web app that runs in the browser, so this diagram shows a React SPA.

## Components of the API (C3)

```mermaid
flowchart TD
    spa["React SPA"]
    subgraph api["Express API"]
        mw["Global middleware<br/>JSON, cookies, rate limit"]
        routes["Routers<br/>auth, users, activity, pets,<br/>notes, summarize, search"]
        guard["authenticate<br/>requireStaff, requireAdmin"]
        ctrl["Controllers<br/>Zod checks, role rules"]
        svc["Services<br/>auth, notes, summarize"]
        sel{"USE_AWS_NOTES"}
        ddbrepo["DynamoDB repositories<br/>notes, users, tokens,<br/>activity, compatibility"]
        rgrepo["RescueGroups repositories<br/>pets, journal notes"]
        audit["logActivity<br/>fire and forget"]
        llmc["LLMClient<br/>OpenAI summarizer"]
    end
    ddb[("DynamoDB")]
    rg["RescueGroups API"]
    openai["OpenAI API"]

    spa --> mw --> routes --> guard --> ctrl
    ctrl --> svc
    ctrl -->|"pets"| rgrepo
    ctrl -->|"users, activity, compatibility"| ddbrepo
    ctrl --> audit
    svc -->|"notes"| sel
    sel -->|"true"| ddbrepo
    sel -->|"false"| rgrepo
    svc -->|"users, tokens"| ddbrepo
    svc --> llmc
    audit --> ddbrepo
    ddbrepo --> ddb
    rgrepo --> rg
    llmc --> openai
```

The API follows the layering described in the team's Developer's Guide. Routers wire paths to middleware and handlers. Controllers parse and validate input with Zod, apply role rules that depend on the target record (for example, staff may only manage volunteer accounts), call a service or repository, and write an audit entry. Services hold the logic that spans more than one call: sign-in and token rotation, note access, and building the summary prompt. Repositories hold the DynamoDB and RescueGroups calls.

Notes have two interchangeable repository sets behind one interface. A small selector module picks the DynamoDB repositories or the RescueGroups journal repositories at startup from the `USE_AWS_NOTES` setting. If the setting is missing, the code defaults to DynamoDB. The example configuration and the README set it to use RescueGroups journals. Users, refresh tokens, the activity log and pet compatibility always live in DynamoDB.

### API routes

All routes are under `/api`. Apart from login, refresh and logout, every route runs the `authenticate` middleware: it checks the JWT, rejects expired volunteers, and blocks accounts that still must change their password. The full route reference is in [API.md](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services/blob/main/docs/API.md).

| Area | Routes | Purpose |
|---|---|---|
| Auth | login, refresh, logout, current user, change password | Sessions with a short-lived access token and a rotating refresh cookie |
| Animals | all animals (paged), one animal's profile, animals at a kennel, compatibility record | Read animal data from RescueGroups; the kennel route is the QR code target |
| Notes | list, create and delete observer (medical) and behavior notes, per animal or overall | The core care-notes workflow |
| Note review | set Raised or Resolved, add or edit a staff follow-up comment | Staff and admin only |
| AI | summarize an animal's notes | Rate-limited separately because each call costs money |
| Search | server-side similar-note search | Kept in the API, though the UI now matches in the browser |
| Activity | filtered, paged audit log | Staff see note events, admins see everything |
| Users | list, create, update, delete, reset password, CSV batch import, bulk updates and tags | Staff manage volunteers, admins manage every role |

## Request lifecycle

```mermaid
flowchart TD
    req["HTTP request"] --> parse["JSON body and cookie parsing"]
    parse --> gl{"General rate limit"}
    gl -->|over| r429["429 Too Many Requests"]
    gl -->|ok| route["Matched router"]
    route --> auth{"authenticate"}
    auth -->|"bad or expired JWT"| r401["401"]
    auth -->|"volunteer expired"| r401
    auth -->|"must change password"| r403["403"]
    auth -->|ok| role{"requireStaff<br/>on staff routes"}
    role -->|"volunteer or device"| r403
    role -->|ok| ctrl["Controller<br/>Zod validation, role rules"]
    ctrl -->|invalid| r400["400"]
    ctrl --> svc["Service and repository"]
    svc --> res["JSON response"]
    ctrl -.-> log["logActivity<br/>async audit write"]
```

A few details the diagram leaves out:

- The general limiter keys on the user ID when one is known and falls back to the client IP. DELETE requests skip it so bulk deletes from the UI are not throttled.
- Login has its own limit and does not run `authenticate`. Neither do refresh and logout, which rely on the httpOnly refresh cookie instead.
- The summarize route adds a stricter limit per user or IP, because each call costs money and takes several seconds (ADR-012).
- Audit entries are written without awaiting the database. A failed write is logged to the server console and does not fail the request.

## Authentication and roles

### Tokens and sessions

The team chose a short-lived access token with a long-lived refresh token (ADR-004).

- The access token is a JWT that expires after 15 minutes. It carries the user ID, username, role, device name, volunteer expiry and the must-change-password flag. The SPA keeps it in a module variable and in `sessionStorage` and sends it as a Bearer header.
- The refresh token is a random UUID stored in the `RefreshTokens` table and sent to the browser as an httpOnly, `SameSite=Strict` cookie that lasts 30 days. The cookie is marked secure in production. Every refresh deletes the old token and issues a new one. For 15 seconds after rotation, the API still accepts the old token, using an in-memory list.
- Changing a password deletes every refresh token for that user, which signs them out on all devices.

```mermaid
sequenceDiagram
    participant S as React SPA
    participant A as Express API
    participant T as RefreshTokens table

    S->>A: API call with an expired access token
    A-->>S: 401
    S->>A: POST /api/auth/refresh with the httpOnly cookie
    A->>T: Look up the refresh token
    alt token valid and account active
        A->>T: Delete the old token and store a new one
        A-->>S: New access token and rotated cookie
        S->>S: Continue with the new token
    else missing, expired or volunteer expired
        A-->>S: 401 and the cookie is cleared
        S->>S: Log out or show the expired-account screen
    end
```

### Account lifecycle

```mermaid
stateDiagram-v2
    state "Must change password" as MustChange
    state "Active" as Active
    state "Expired" as Expired
    [*] --> MustChange : account created or password reset
    MustChange --> Active : user sets a new password
    Active --> MustChange : staff or admin resets the password
    Active --> Expired : volunteer expiry date passes
    Expired --> Active : expiry date extended
    Active --> [*] : account deleted
```

New staff, volunteer and admin accounts start with a temporary password and must set their own at first sign-in. Until they do, every authenticated route except change-password returns 403. Device accounts skip this step because a shared tablet is not one person. Volunteer expiry is checked at login, on every authenticated request and on every refresh. Only volunteer accounts expire.

One bootstrap admin comes from environment configuration, is never stored in the database, and cannot change its password in the portal. Additional admins can be created in the portal by an admin.

### What each role can do

Each role sees a different set of screens and actions:

| Capability | Volunteer | Device | Staff | Admin |
|---|---|---|---|---|
| View animals and notes, create notes, AI summaries | Yes | Yes | Yes | Yes |
| Author shown on a new note | Own username | Typed name plus device label | Own username | Own username |
| Change medical note status, add staff comments | No | No | Yes | Yes |
| Delete notes | Own behavior notes | No | Yes | Yes |
| Activity log | No | No | Note events | All events, including account and password events |
| Manage accounts | No | No | Volunteers only | All roles |
| Kennel locations and QR label export | Yes | Yes | Yes | Yes |

ADR-004 explains the device role. Shared tablets get their own login so staff do not sign in and out between people. Each note on a tablet must carry a person's name of at least two characters, and the API stores the author as that name followed by the device label in parentheses.

## Data and key design

DynamoDB is schemaless, so the useful view is the tables, their keys and the access patterns they serve. All tables use pay-per-request billing and are created by an idempotent `create-tables` script.

| Table | Partition key | Sort key | Secondary indexes | Holds |
|---|---|---|---|---|
| `Notes` | `petId` (number) | `timestamp` (string) | `id-index` on `id`; `noteType-index` on `noteType` and `timestamp` | Medical (observer) and behavior notes in one table, told apart by `noteType` = `OBSERVER` or `BEHAVIOR` |
| `Users` | `username` (string) | none | `userId-index` on `userId` | Accounts: bcrypt hash, role, optional device name, tag and volunteer expiry, must-change-password flag |
| `RefreshTokens` | `tokenId` (string) | none | `userId-index` on `userId` | One item per signed-in session, with its expiry |
| `ActivityLog` | `pk` (always `ALL`) | `sk` = timestamp and log ID | none | Audit entries: actor, action, tag, small JSON payload |
| `PetCompatibility` | `petId` (number) | none | none | Compatibility answers for kids, cats and dogs |

```mermaid
flowchart LR
    q1["Notes for one animal"] --> k1["Notes<br/>Query on petId"]
    q2["One note by ID"] --> k2["Notes<br/>Query id-index"]
    q3["All notes of a type, paged"] --> k3["Notes<br/>Scan with noteType filter"]
    q4["Sign in by username"] --> k4["Users<br/>Get on username"]
    q5["Load user by ID"] --> k5["Users<br/>Query userId-index"]
    q6["Refresh a session"] --> k6["RefreshTokens<br/>Query on tokenId"]
    q7["Sign out everywhere"] --> k7["RefreshTokens<br/>Query userId-index"]
    q8["Audit log, newest first"] --> k8["ActivityLog<br/>Query pk ALL, descending"]
    q9["Compatibility for an animal"] --> k9["PetCompatibility<br/>Get on petId"]
```

Some notes on this design:

- ADR-005 described separate tables for observer and behavior notes. The code later merged them into one `Notes` table with a `noteType` attribute and a shared repository base class.
- A note's numeric ID is its creation time in milliseconds plus a small random number. Deleting by ID first looks the note up on `id-index` to find its partition and sort key, then deletes it. ADR-005 lists this two-step delete as a cost.
- Paging through all notes of a type uses sequential scans, which ADR-005 also lists as a known cost. The common path, one animal's notes, is a single query on the partition key.
- The activity log puts every entry in one partition, with a sort key that starts with the timestamp. A query on that partition returns entries in time order. Tag, actor, action and date filters run as a filter expression, and pages are cut in memory.
- ADR-004 described the user record keyed by `userId`. The code keys `Users` by lowercased `username`, so login is a single get, and looks up by ID through a secondary index.

### Medical note status

```mermaid
stateDiagram-v2
    [*] --> RAISED : note created
    RAISED --> RESOLVED : staff or admin marks it resolved
    RESOLVED --> RAISED : staff or admin reopens it
```

A medical observation starts as Raised. Staff and admins toggle it. They can also attach one staff comment, which records who wrote it and when, and who last edited it. That status is how a volunteer can see that a concern was already handled, which was one of the project's original problems.

### Animal data from RescueGroups

- Animal profiles are read from the RescueGroups API and mapped to internal `Pet` and `PetLocation` types in one repository. Fields the shelter repurposed are renamed there (ADR-003). For example, the handler level color is stored in an "other names" field and the kennel location in the summary field.
- The API keeps an in-memory index of all available animals for 60 seconds, which it uses for kennel lookups. Kennel lookup results are also cached per kennel, with a default lifetime of one hour. A stale entry is returned immediately and refreshed in the background, and `?refresh=true` bypasses the cache. The SPA has a refresh button on the kennel page for that.
- The SPA caches the animal list for one minute.

When notes are stored in RescueGroups, each note becomes a journal entry on the animal. The note's title, content, author, status and staff comment are serialized as JSON with a source tag and a schema version, and each note kind uses its own journal entry type.

### AI summaries

The summarize endpoint loads the animal's behavior notes, observer notes or both, as the user chooses. It formats each note as one line with title, content, timestamp, author and, for medical notes, status and staff comment. It then sends those lines to OpenAI's `gpt-4o-mini` with a system prompt that asks for a short summary of patterns, triggers and health concerns, at a low temperature with a capped output length. The user's question is passed as the instruction. The call sits behind an `LLMClient` interface, so another provider can be swapped in by implementing one method. The audit log records each summary request with the animal ID and the prompt length, not the prompt itself.

## Deployment (Docker)

```mermaid
flowchart LR
    subgraph compose["docker-compose for development"]
        app["app<br/>built from the Dockerfile"]
        dl[("dynamodb-local<br/>named volume")]
        da["dynamodb-admin<br/>table browser"]
    end
    app -->|"waits for health check"| dl
    da --> dl

    subgraph image["Dockerfile, two stages"]
        b1["Build stage<br/>install, compile TypeScript,<br/>build React"]
        b2["Runtime stage<br/>production deps, dist,<br/>React build"]
    end
    b1 --> b2
```

docker-compose runs three services for development:

- the official DynamoDB Local image, with a named volume for persistence and a health check
- a DynamoDB admin web UI for browsing tables
- the app itself, which starts only after DynamoDB reports healthy

Developers run the table script once against DynamoDB Local before first use.

The Dockerfile has two stages on a slim Node base image. The build stage installs backend and frontend dependencies, compiles the TypeScript to `dist/`, and builds the React app. The runtime stage installs only production dependencies and copies in the compiled API and the React build. Setting `SERVE_FRONTEND=true` makes Express serve the React build, with a fallback to `index.html` for client-side routes. Otherwise the frontend can be hosted as static files and pointed at the API.

The repo's README documents the steps for running against real AWS DynamoDB: real credentials, the regional endpoint, and `NODE_ENV=production` so the refresh cookie is marked secure. The source and docs do not say whether or where the portal runs in production, so this page does not either.

## Frontend structure

```mermaid
flowchart TD
    app["App.jsx<br/>auth state, URL routing, theme"]
    apijs["api.js<br/>fetch calls, token, caches"]
    hooks["hooks.js<br/>useResponsive, useFocusTrap,<br/>useEscapeKey"]
    subgraph screens["screens"]
        login["LoginScreen"]
        force["ForcePasswordChangeScreen"]
        expired["ExpiredAccountScreen"]
        home["HomeScreen"]
        locs["LocationsPage"]
        act["ActivityLogScreen"]
        um["UserManagementScreen"]
    end
    subgraph comps["components"]
        pick["AnimalSelection"]
        portalc["Portal and DesktopPortal"]
        notes["notes folder<br/>cards, create modals,<br/>SimilarNotesPreview"]
        summary["SummaryTab"]
        qrm["QRCodeModal"]
    end
    search["utils/noteSearcher.js<br/>keyword and Levenshtein matching"]

    app --> login
    app --> force
    app --> expired
    app --> home
    app --> locs
    app --> act
    app --> um
    app --> pick
    app --> portalc
    portalc --> notes
    portalc --> summary
    portalc --> qrm
    notes --> search
    home --> apijs
    portalc --> apijs
    um --> apijs
    portalc --> hooks
```

`App.jsx` is about 280 lines (ADR-009). It owns the session (current user, access token), the dark mode setting, and routing. Routing reads URL query parameters, with no router library:

| URL | Screen |
|---|---|
| `/` or `/?page=N` | Home: all animals, paginated |
| `/?type=<species>&location=<kennel>` | Animals at a kennel. This is what a QR code opens |
| `/?petId=<id>` | One animal's page, with Summary, Medical and Behavior tabs |
| `/?view=locations` | Kennel locations, CSV upload and QR label export |
| `/?view=activity` | Activity log (staff and admin) |
| `/?view=users` | User management (staff and admin) |

Before any of those, `App.jsx` decides between the login screen, the forced password change screen and the expired-account screen.

Other notes on the frontend:

- Each screen owns its data with `useState` and `useEffect`. Shared behavior lives in custom hooks rather than global state (ADR-010).
- `api.js` holds the access token in a module variable. On a 401 it calls back into `App.jsx`, which tries one silent refresh before logging out. If the error says a volunteer account has expired, `App.jsx` shows the expired-account screen instead.
- Theme colors are CSS custom properties in `styles/variables.css`, with a dark set under `[data-theme="dark"]`. Shared classes live in `styles/global.css`, and each component has its own stylesheet next to it (ADR-008). The theme choice is saved in `localStorage`.
- The duplicate-note search is written in TypeScript in the backend source and compiled to `utils/noteSearcher.js` for the browser. Create-note modals run it on a debounce against the notes already loaded for the animal (ADR-002).
- Modals trap focus and close on Escape, and tabs and dialogs carry ARIA roles.
- RescueGroups may give a birthdate, an age in the description text, or only a general age group. Utility functions turn whichever exists into a display age such as "2y 10m/o", or into the general age group with its range.

## Known gaps

These come from the code and the team's Developer's Guide:

- There are no automated tests.
- Notes do not update live. Other users' changes appear after a refresh.
- The duplicate-note search exists as TypeScript and as a compiled JavaScript copy, which must be kept in sync by hand (ADR-002).
