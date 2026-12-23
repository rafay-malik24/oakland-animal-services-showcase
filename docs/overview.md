<p align="center">
  <img src="assets/oas-logo.svg" alt="Oakland Animal Services logo: a dog, a rabbit, a cat and the Oakland oak tree in red, green, blue and grey squares" width="180">
</p>

<h1 align="center">Oakland Animal Services Portal</h1>

<p align="center"><b>A web portal that puts a shelter animal's record and care notes one QR scan away from its kennel, built by a four-person student team for Oakland Animal Services.</b></p>

<p align="center">
  <img alt="React 18" src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black">
  <img alt="Express and TypeScript" src="https://img.shields.io/badge/API-Express%20%2B%20TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="AWS DynamoDB" src="https://img.shields.io/badge/data-DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Northeastern CS 2535, Spring 2026" src="https://img.shields.io/badge/Northeastern-CS%202535%20%C2%B7%20Spring%202026-C8102E?style=flat-square">
</p>

<p align="center">
  <a href="#screenshots"><b>Screenshots</b></a> ·
  <a href="#architecture"><b>Architecture</b></a> ·
  <a href="architecture.md"><b>All diagrams</b></a> ·
  <a href="decisions.md"><b>Decisions</b></a> ·
  <a href="#team-and-my-role"><b>My role</b></a> ·
  <a href="../README.md#local-development-setup"><b>Run it locally</b></a>
</p>

<img src="assets/screens/animal-notes.webp" alt="An animal's page: details on the left and the Medical Observations tab on the right, with Raised and Resolved notes and a staff follow-up comment" width="100%">

> This repository has the team's project README as its [front page](../README.md), with screenshots, and this overview with architecture diagrams. The source code is public in the course organization's repository, [cs2535-oakhoury-2026spring/Oakland-Animal-Services](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services), with the full commit history.
>
> This is not an official City of Oakland or Oakland Animal Services repository.

## What it is

Oakland Animal Services (OAS) is the City of Oakland's open-admission animal shelter. Our project definition puts its intake at over 7,000 animals a year. When we started, nearly every process ran on paper. Care information sat on handwritten clipboards at each kennel, hard to read and disconnected from the shelter's databases. Volunteers reported health concerns through a Google Form that fed a spreadsheet, and nobody could see whether a concern had already been reported or treated. Medical staff got the same alert several times, and volunteers were never told when an issue had been resolved.

The portal handles the kennel side of that problem. Each kennel gets a printed QR code that opens the current animal's page on any phone, tablet or computer. Volunteers read the animal's details and log medical observations and behavior notes. Staff and veterinarians review those notes, mark medical concerns as raised or resolved, and add follow-up comments. Admins manage accounts and shared-tablet logins, and anyone signed in can print kennel QR labels. Animal records come from the shelter's existing RescueGroups data, so nobody types them in twice.

We built it in Northeastern University's CS 2535 professional practicum on the Oakland campus in Spring 2026.

## What it does

- Scanning a kennel's QR code lists the animals in that kennel. A kennel can hold more than one animal, such as a litter of kittens, so the page shows each one with a thumbnail and the user picks.
- A paginated home screen lists all animals and can be searched by name or kennel.
- Users log medical observations and behavior notes by typing or by dictating with the browser's speech-to-text.
- While someone writes a note, a Similar Notes panel shows existing notes that match what they are typing, so the same limp is not reported five times. Matching runs in the browser using keyword extraction and Levenshtein distance.
- Medical observations carry a Raised or Resolved status, and staff can attach a follow-up comment to each one.
- An AI summary tab answers a question about an animal using its behavior and medical notes. The user chooses which note types to include.
- Sign-in is role-based, with admin, staff, volunteer and shared-device accounts. Volunteer accounts expire on a set date. On a shared tablet, each note records the name of the person who wrote it.
- An activity log records note changes, account changes, password changes and AI summary requests. It can be filtered and exported to CSV. Staff see note events and admins see everything.
- User management covers account creation, CSV batch import, bulk expiry and tag updates, and password resets that force a new password at the next sign-in.
- A Kennel Locations screen lists occupied kennels, accepts custom locations by CSV, and prints QR labels to PDF with size and paper options.
- Light and dark themes, with separate layouts for phones and desktops.

## Screenshots

These come from the latest code on the course repository's main branch, run against a mock API filled with made-up
animals, people and notes, so no real shelter data appears. The shelter's logo is hidden. The dog silhouette is the
app's own placeholder for an animal without a photo.

<table>
  <tr>
    <td width="50%"><img src="assets/screens/home.webp" alt="Available Animals: a paginated list of animals with kennel, breed and status, and a search box"></td>
    <td width="50%"><img src="assets/screens/similar-notes.webp" alt="Writing a new medical observation about a limp, with a Similar Existing Notes panel highlighting matching words in earlier notes"></td>
  </tr>
  <tr>
    <td>Every animal at the shelter, searchable by name, ID, breed or kennel.</td>
    <td>While a volunteer writes a note, similar earlier notes appear beside it.</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screens/ai-summary.webp" alt="The AI Summary tab: a question about the animal's health and a short generated summary of its notes"></td>
    <td width="50%"><img src="assets/screens/activity-log.webp" alt="The Activity Log with actor, action, date and event-type filters above a list of events"></td>
  </tr>
  <tr>
    <td>An AI summary answers a question from the animal's notes.</td>
    <td>The activity log, filterable and exportable to CSV.</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screens/locations.webp" alt="Kennel Locations: species filters, QR label settings and a preview of a printable sheet of kennel QR codes"></td>
    <td width="50%"><img src="assets/screens/users.webp" alt="User Management: volunteer accounts with tags, expiry dates and edit, reset and delete actions"></td>
  </tr>
  <tr>
    <td>Kennel QR labels, previewed and exported to PDF.</td>
    <td>Accounts with tags, expiry dates and password resets.</td>
  </tr>
</table>

**On a phone, from a kennel's QR code.** Scanning a kennel lists the animals in it, here a litter of four kittens. Then
the animal's page, and a new note with the dictation button and a matching earlier note.

<table>
  <tr>
    <td width="33%"><img src="assets/screens/phone-kennel.webp" alt="After scanning kennel C-04: four kittens to choose from"></td>
    <td width="33%"><img src="assets/screens/phone-animal.webp" alt="A kitten's page on a phone with a Raised sneezing note and a staff comment"></td>
    <td width="33%"><img src="assets/screens/phone-add-note.webp" alt="Adding an observation on a phone, with the microphone button and a similar earlier note highlighted"></td>
  </tr>
</table>

## Architecture

System context (C1). The detailed container (C2) and component (C3) views are in [docs/architecture.md](architecture.md).

```mermaid
flowchart TD
    vol(["Volunteers"])
    staff(["Staff and vets"])
    admin(["Admins"])
    qr["Kennel QR codes"]
    portal["OAS Portal<br/>web app"]
    rg["RescueGroups API<br/>animal records"]
    ddb[("AWS DynamoDB")]
    llm["OpenAI API"]

    vol -->|scan| qr
    staff -->|scan| qr
    qr -->|"opens the kennel page"| portal
    vol -->|"view animals, add notes"| portal
    staff -->|"review and resolve notes"| portal
    admin -->|"manage users and kennels"| portal
    portal -->|"reads animal data"| rg
    portal -->|"users, sessions, notes, audit log"| ddb
    portal -->|"note summaries"| llm
```

The portal is one web app: a React single-page app served to the browser and an Express API written in TypeScript. People reach it in two ways. They scan a kennel's QR code, which opens the app at that kennel, or they sign in and browse.

The shelter's animal records already live in RescueGroups, so the API reads animals from the RescueGroups API through a proxy and renames a few fields the shelter had repurposed. The portal's own data lives in DynamoDB: user accounts, refresh-token sessions and the activity log. Notes go either to a DynamoDB table or into RescueGroups as journal entries, chosen by the `USE_AWS_NOTES` setting. The example configuration ships with journal entries. AI summaries go to OpenAI's API.

## Key flows

Signing in, then opening a staff-only screen:

```mermaid
sequenceDiagram
    actor U as Staff member
    participant S as React SPA
    participant A as Express API
    participant D as DynamoDB

    U->>S: Enter username and password
    S->>A: POST /api/auth/login
    A->>D: Get user by username
    D-->>A: User record with bcrypt hash
    A->>A: Compare hash and check volunteer expiry
    A->>D: Store a new refresh token
    A-->>S: 15 minute access token and httpOnly refresh cookie
    alt mustChangePassword is set
        S-->>U: Forced password change screen
    else normal account
        S-->>U: Home screen with role-based menu
    end
    U->>S: Open Activity Log
    S->>A: GET /api/activity with Bearer token
    A->>A: authenticate verifies the JWT
    A->>A: requireStaff checks the role
    alt staff or admin
        A->>D: Query ActivityLog
        A-->>S: 200 with log entries
    else volunteer or device
        A-->>S: 403 Staff or admin access required
    end
```

A volunteer adds a medical observation from a kennel:

```mermaid
sequenceDiagram
    actor V as Volunteer
    participant S as React SPA
    participant A as Express API
    participant R as RescueGroups API
    participant N as Notes store

    V->>S: Scan the kennel QR code
    S->>A: GET /api/location/{type}/{kennel}
    A->>R: Find animals at that kennel (cached)
    R-->>A: Matching animals
    A-->>S: Animals in the kennel
    V->>S: Pick an animal
    S->>A: GET pet details and observer notes
    A-->>S: Profile and existing notes
    V->>S: Type or dictate an observation
    S->>S: Debounced fuzzy match against loaded notes
    S-->>V: Similar Notes panel
    V->>S: Submit
    S->>A: POST /api/observer-notes
    A->>A: Zod validation and author resolution
    A->>N: Save note with status RAISED
    A->>A: Queue audit log entry without waiting
    A-->>S: Created note
    Note over S,N: Staff later mark it RESOLVED or add a comment
```

The notes store is the DynamoDB `Notes` table or RescueGroups journal entries, depending on configuration. On a shared device account, the API saves the author as the typed name plus the device label.

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | React 18 single-page app (Create React App) | Opens in any phone or tablet browser from a QR scan, with nothing to install |
| Styling | Plain CSS with custom properties, one stylesheet per component | One theme source for light and dark mode, plus native hover and focus states (ADR-008) |
| Frontend state | `useState`/`useEffect`, prop drilling, a few custom hooks | The component tree is shallow, and this adds no dependencies (ADR-010) |
| API | Node.js, Express 4, TypeScript (ES modules) | Layered routes, controllers, services and repositories. The duplicate-note search is written once in TypeScript, and its compiled copy runs in the browser (ADR-002) |
| Validation | Zod | Validates request input and narrows its type in one step (ADR-011) |
| Database | AWS DynamoDB, with DynamoDB Local in Docker for development | Schemaless note records, pay-per-request billing, and a repository layer that keeps the store swappable (ADR-005) |
| Animal data | RescueGroups API through a proxy | The shelter's animal records already live there |
| Auth | 15-minute JWT access tokens, rotating 30-day refresh tokens in an httpOnly cookie, bcrypt | Sessions for individual users and for shared tablets (ADR-004) |
| Abuse limits | express-rate-limit | Caps general traffic, login attempts and paid AI calls (ADR-012) |
| AI summaries | OpenAI `gpt-4o-mini` behind an `LLMClient` interface | The interface lets the team swap the provider without touching callers |
| QR and PDF | `qrcode` and jsPDF, generated in the browser | Batch printing of kennel labels with a preview (ADR-006) |
| Packaging | Multi-stage Dockerfile, docker-compose | One image builds both the API and the React app. Compose runs DynamoDB Local and an admin UI for development |

## Key decisions

The project has 12 architecture decision records, in [docs/adr](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services/tree/main/docs/adr). My summary of each, with context and the options considered, is in [docs/decisions.md](decisions.md).

| ADR | Decision | Why | Tradeoff |
|---|---|---|---|
| 001 | A kennel lookup returns a list of animals and the user picks one | A kennel can hold several animals | One extra tap when there is only one animal, and cached lookups may need a refresh |
| 002 | Duplicate-note matching runs in the browser, with hand-written stemming and Levenshtein distance | No request per keystroke, and dropping the NLP library kept the bundle small | Irregular word forms are not normalized, and the logic lives in both TypeScript and compiled JavaScript |
| 003 | Misused RescueGroups fields are renamed at the API boundary | RescueGroups has no custom fields, so shelter data sat in fields with misleading names | The mapping depends on how the shelter fills those fields |
| 004 | Username and password, short-lived JWT plus refresh cookie, four roles including shared devices | Individual and shared-tablet use without logging in and out between people | Sessions need a refresh-token table, and the bootstrap admin comes from environment configuration |
| 005 | DynamoDB for notes, keyed by animal and timestamp | Flexible note attributes, pay-per-request cost, swappable repository layer | Paging requires sequential scans, and delete by note ID takes two steps |
| 006 | Built-in kennel QR label export with a PDF preview | Scanning beats searching by name at the kennel | More UI state, heavier frontend libraries, and codes tied to the deployment's address |
| 007 | A durable activity log in DynamoDB | Accountability for who changed or deleted what | The table grows quickly, and logging user actions raises privacy questions |
| 008 | CSS custom properties and per-component stylesheets instead of inline styles | One theme file, native pseudo-selectors, shorter components | Two files per component and care with class names |
| 009 | The single `App.jsx`, over 4,000 lines, is split into screens and components | Fewer merge conflicts and readable boundaries | Over 40 files to navigate and props passed through levels |
| 010 | Local state and prop drilling, with no Redux or Context | Flat tree, no new dependencies, data flow easy to trace | Props threaded through components that do not use them |
| 011 | Zod validation at the request boundary | Typed, validated input with clear error messages | Schema boilerplate and parsing on every request |
| 012 | Two rate-limit tiers: 300 requests a minute in general and 6 a minute for AI summaries | Availability, OpenAI cost control, and slower brute-force attempts | Legitimate bulk work can hit the limit, so DELETE requests are exempt |

## Team and my role

We were a team of four. The table summarizes each person's main contributions as they appear in the [course repository's](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services) git history.

| GitHub handle | Main contributions |
|---|---|
| [rafay-malik24](https://github.com/rafay-malik24) | Project management and the relationship with the City and the shelter. Frontend work (details below), the three frontend ADRs, the user guide, and adding the C1, C2 and C3 diagrams to the README |
| [haotian2006](https://github.com/haotian2006) | The largest share of commits. Built the Node and TypeScript project layout; the pet and kennel-location endpoints; the RescueGroups integration with its field remapping, caching and journal-backed note storage; JWT auth with roles and refresh tokens; the activity log; rate limiting; client-side duplicate-note search; the QR generator and Locations page; and user-management extensions such as batch import, bulk updates, tags and CSV export of the audit log. Also wrote most of the ADRs, the API reference and the Developer's Guide |
| [Nofees4Novembah](https://github.com/Nofees4Novembah) | Dockerized the app with a Dockerfile and docker-compose running DynamoDB Local. Built the DynamoDB integration: table scripts, observer and behavior note repositories, and the behavior note service layer. Wrote ADR-005 |
| [gs-shang](https://github.com/gs-shang) | Built the first AI summary feature (route, controller and OpenAI service) and wrote the technical handover section of the README |

I was the overall project manager and led the team's work with the City of Oakland and the shelter.

On the code side I worked on the frontend. I started the React app in March 2026, and in its first week I added API integration, accessibility work, pet and medical-observation cards, load-more paging for long note lists, and role-based permissions on notes. I then connected real RescueGroups animal data and the AI summary tab to the UI, built the home screen and the desktop animal-selection view, added fuzzy-match highlighting to note search, and made dark mode persist across navigation.

In April I built the authentication UI: login, forced password change on first sign-in, and change password. I also built the first versions of the activity log and user management screens, role-based access in the UI, note editing, and the age display, which turns RescueGroups age and date fields into a readable age. After that I split the monolithic `App.jsx`, which had grown past 4,000 lines, into screens and components, and moved styling from inline style objects to CSS custom properties. ADR-008, ADR-009 and ADR-010 record that work.

I made a few small backend additions that the UI needed: the all-animals endpoint behind the home screen and the pet compatibility endpoints. The rest of the backend is my teammates' work, as the table above shows.

## Status

We delivered the project at the end of the Spring 2026 term, and the handover documents were committed in April 2026. According to our project documentation, the handoff included:

- the source code, with setup, environment and deployment instructions ([below](../README.md#local-development-setup))
- a [Developer's Guide](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services/blob/main/docs/DEVELOPER_GUIDE.md) and an [API reference](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services/blob/main/docs/API.md)
- a [user guide](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services/blob/main/docs/user-guide/USER_GUIDE.md) organized by role
- the [architecture decision records](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services/tree/main/docs/adr)
- the C1, C2 and C3 architecture diagrams
- a demo video and an architecture walkthrough video

The Developer's Guide lists open items. There are no automated tests yet, notes from other users appear only after a refresh, and moving summaries from OpenAI to a cheaper model on AWS Bedrock is listed as a possible improvement.

The original project definition had wider objectives. It also covered keeping adoption data, a single-entry visitor check-in with a visible wait list, and a leadership dashboard. This codebase covers the kennel-side objectives: records at the point of care, role-based notes, fewer duplicate medical alerts, and readable summaries of notes. It does not implement the adoption, visitor or dashboard objectives.

## Why this repo exists

My other projects keep their source private and publish showcase repos like this one. This project's code is already public in the course organization. This repo gives the project a place on my profile alongside the others: the team's project README with screenshots, an overview, the architecture redrawn as diagrams, my role on the team, and a link to the [source](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services).

---

The overview, diagrams and decision summaries are by Rafay Malik. The team's project README and the application code belong to their authors and are released under the [MIT License](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services/blob/main/LICENSE) in the source repository (Copyright (c) 2026 cs2535-oakhoury-2026spring).
