# Architecture decisions

The project keeps 12 architecture decision records (ADRs) in [adr/](https://github.com/cs2535-oakhoury-2026spring/Oakland-Animal-Services/tree/main/docs/adr). This page restates each one in my own words: context, decision, options considered, reasons and consequences.

Two rules for this page. When an ADR does not list alternatives, I say so, and I only mention alternatives that appear in the ADR text or the git history. When the code changed after an ADR was written, I add a short "Since then" note, and the code is what I describe.

| ADR | Topic | Written by (from git history) |
|---|---|---|
| [001](#adr-001-a-kennel-lookup-returns-a-list-of-animals) | Kennel lookup returns a list of animals | haotian2006 |
| [002](#adr-002-duplicate-note-matching-in-the-browser) | Duplicate-note matching in the browser | haotian2006 |
| [003](#adr-003-normalize-rescuegroups-fields-at-the-api-boundary) | RescueGroups field normalization | haotian2006 |
| [004](#adr-004-authentication-and-authorization) | Authentication and authorization | haotian2006 |
| [005](#adr-005-dynamodb-for-animal-notes) | DynamoDB for animal notes | Nofees4Novembah |
| [006](#adr-006-kennel-qr-code-generation) | Kennel QR code generation | haotian2006 |
| [007](#adr-007-activity-audit-trail) | Activity audit trail | haotian2006 |
| [008](#adr-008-css-custom-properties-instead-of-inline-styles) | CSS custom properties instead of inline styles | rafay-malik24 (me) |
| [009](#adr-009-split-the-single-file-frontend-into-components) | Split the single-file frontend into components | rafay-malik24 (me) |
| [010](#adr-010-local-state-and-prop-drilling) | Local state and prop drilling | rafay-malik24 (me) |
| [011](#adr-011-request-validation-with-zod) | Request validation with Zod | haotian2006 |
| [012](#adr-012-two-tier-rate-limiting) | Two-tier rate limiting | haotian2006 |

Nofees4Novembah first committed ADR-005. It was renumbered later, when the team renamed its decision records from "ARD" to "ADR". ADR-011 and ADR-012 started as drafts in a `pending` folder and were numbered once they were final.

---

## ADR-001: A kennel lookup returns a list of animals

#### Context

The team first assumed each kennel held one animal. Under that assumption, a kennel lookup would return one pet ID and send the user straight to that pet's page. Talking with the shelter, we learned that a kennel can hold several animals, for example a group of kittens or two cats that are bonded.

#### Decision

The location endpoint (`GET /api/location/:petType/:location`) returns an array of the animals in that kennel, each with its ID, name and thumbnail. The app always stays on a selection page, even when the kennel has only one animal, and the user taps the animal they want.

#### Options considered

The two options were redirecting straight to the pet page, which was the original design, and always showing a list.

#### Why

A list handles kennels with more than one animal, and the thumbnails help staff confirm which animal is which.

#### Consequences

Single-animal kennels cost one extra tap. Because kennel lookups are cached, the selection page may show stale data after an animal moves, so the ADR anticipated needing a refresh action.

#### Since then

The final code has a refresh button on the selection page. It bypasses the server's kennel cache with `?refresh=true`.

---

## ADR-002: Duplicate-note matching in the browser

#### Context

Volunteers kept entering the same observation for an animal. Medical staff would see "dog has a limp" reported five times.

#### Decision

As a user types a new note, the text is checked on a debounce against the animal's existing notes, using keyword extraction and fuzzy matching. Likely duplicates are shown before the note is submitted.

The first version ran on the server at `/api/search`, using the `compromise` NLP library for verb and noun normalization and `fastest-levenshtein` for fuzzy matching. After reviewing bundle size and performance, the team moved the logic to the browser:

- Both libraries were removed. Verb stemming for "-ing" and "-ed" and noun singularization for common plural endings are now short hand-written rules.
- Levenshtein distance comes from a port of the MIT-licensed js-levenshtein.
- Matching runs over the notes the pet page has already loaded, so no network request is made per keystroke.
- Tokenized notes are cached in a `Map` for the browser session.
- The logic is maintained in TypeScript and compiled into a JavaScript copy for the frontend, so the Create React App build does not need a TypeScript step.

The server endpoint still exists, but the UI no longer calls it.

#### Options considered

Server-side NLP search on each keystroke, which was the first implementation, against client-side matching over notes already in memory.

#### Why

Client-side matching puts no load on the server and adds no network latency per keystroke. According to the ADR, dropping `compromise` (about 230 KB zipped) kept the frontend bundle at about 64 KB. After the first search, the token cache makes later searches close to instant.

#### Consequences

All of an animal's notes must be loaded before matching can run, which the pet page already does. Irregular forms such as "ran" and "run" or "mice" and "mouse" are not normalized, because the rules only cover common patterns. The TypeScript source and the compiled JavaScript copy have to be kept in sync by hand.

---

## ADR-003: Normalize RescueGroups fields at the API boundary

#### Context

RescueGroups does not support custom fields. So shelter data from PetPoint was stored in RescueGroups fields whose names do not match their contents. Frontend code that read those fields was confusing.

| RescueGroups field | Internal name | What it actually holds |
|---|---|---|
| `animalOthernames` | `otherNames` | Handler level color |
| `animalDistinguishingMarks` | `distinguishingMarks` | Dog-to-dog evaluation category |
| `animalSpecialneedsDescription` | `specialNeeds` | Handling evaluation text |
| `animalSummary` | `summary` | Raw kennel location string |
| `animalRescueID` | `rescueId` | Animal record number |

#### Decision

The fields are renamed in the RescueGroups pet repository, at the point where API responses are mapped to the internal `Pet` and `PetLocation` types.

#### Options considered

The ADR does not list alternatives. Before the change, the raw field names flowed through to the frontend, and that was the source of the confusion.

#### Why

One file knows about the misused fields, and everything downstream reads names that match the data.

#### Consequences

The ADR does not list consequences. The mapping only holds as long as the shelter keeps using those RescueGroups fields the same way.

---

## ADR-004: Authentication and authorization

#### Context

Early on, the shelter was not very concerned about authentication. The team still treated it as important. Individuals needed their own logins, and shared iPads inside the building needed an account that several people could use.

#### Decision

- Users sign in with a username and password. The API returns a JWT access token that lasts 15 minutes and is sent in the `Authorization` header.
- A refresh token is stored in the database and sent to the browser as an httpOnly cookie that lasts 30 days. The browser uses it to get new access tokens silently, so active users stay signed in.
- A password reset or account deletion invalidates that user's refresh tokens. An expired volunteer account cannot refresh.
- Refresh tokens live in their own table, so one user can have several sessions, such as a phone and a desktop.
- There are four roles. Admin comes from environment configuration. Staff are created by an admin and manage volunteers. Volunteers are created by staff or admins and have an expiry date. Device accounts are created by an admin, never expire, and have the same permissions as volunteers.
- On a device account, the person adds their name to each note, and it is saved as their name followed by the device label.
- Three middleware functions enforce access: `authenticate` on every protected route, `requireStaff`, and `requireAdmin`.
- New accounts and password resets use a temporary password that must be changed at the next sign-in, so staff never know a user's real password. Staff can reset volunteer passwords. Only admins can reset staff, device or admin passwords.

#### Options considered

The ADR does not compare authentication schemes. It does weigh a shared-device role against making staff log in and out of shared tablets, and chooses the device role.

#### Why

Each person gets an accountable login and a long-lived session. Shared tablets work without constant sign-in and sign-out. Temporary passwords keep real passwords private.

#### Consequences

The ADR does not list consequences. Keeping refresh tokens in the database means a table, a lookup on every refresh, and cleanup when passwords change.

#### Since then

- Refresh tokens rotate on every use. The previous token is still accepted for 15 seconds.
- A password change ends all of that user's sessions.
- Volunteer expiry is checked on every authenticated request, and at sign-in and refresh.
- The `Users` table is keyed by username, with a secondary index on user ID. The ADR had user ID as the key.
- Admins can create further admin accounts in the portal. The ADR said admin accounts could not be created through the UI.
- Login has its own rate limit (see ADR-012).

---

## ADR-005: DynamoDB for animal notes

#### Context

The portal needed persistent storage for observer (medical) notes and behavior notes written by staff, volunteers and veterinarians. Before, observations were collected in a single spreadsheet, which led to duplicate and redundant entries and cost the medical team time. Veterinarians needed the data to be easy to query and check.

#### Decision

The team chose AWS DynamoDB. Notes are keyed by `petId` as the partition key, which is the RescueGroups animal ID, and `timestamp` as the sort key, so an animal's notes come back in time order. Each note also carries a unique `id`, used to update or delete it, for example to resolve a medical note's status. Repository classes hold the DynamoDB code and keep it out of the controllers. Controllers format input before passing it to the repositories.

#### Options considered

The ADR does not compare databases. In the codebase, the alternative that arrived later is storing notes as RescueGroups journal entries.

#### Why

DynamoDB is schemaless, so note attributes can change without migrations. Pay-per-request billing keeps the cost in line with use. The controller and repository layers make the store replaceable.

#### Consequences

Paging through notes requires sequential scans, and deleting by note ID takes two steps: look the note up, then delete it by its keys.

#### Since then

- The ADR described one table per note type. The code merged them into a single `Notes` table with a `noteType` attribute, an index on `id`, and an index on `noteType` and `timestamp`.
- A `USE_AWS_NOTES` setting can send notes to RescueGroups journal entries instead, behind the same repository interface. That is the kind of replacement the ADR's layering was meant to allow.

---

## ADR-006: Kennel QR code generation

#### Context

Shelter staff and veterinarians working on phones need to reach a kennel's animals quickly. Searching by name or typing URLs is slow and error-prone. The app already routed by `type` and `location` query parameters, so QR codes were a natural fit.

#### Decision

A QR export screen builds the list of kennels from live animal data. Users can filter by species, choose which kennels to include, and set the QR size, paper size and label options. The screen shows a page-accurate PDF preview, and each code encodes the current site address with `/?type=<species>&location=<kennel>`.

#### Options considered

The ADR does not list alternatives beyond the manual lookup it replaces.

#### Why

Scanning is faster than looking an animal up. Printing and reprinting labels in batches saves time. The preview catches layout mistakes before printing.

#### Consequences

Filtering, selection and preview add UI and state complexity. The QR and PDF libraries make the frontend heavier. Large kennel sets can make previews slow. Codes embed the address of the site that generated them, so codes generated in the wrong environment point to the wrong domain.

#### Since then

The Locations screen also accepts a CSV of custom kennel locations.

---

## ADR-007: Activity audit trail

#### Context

Staff need to know who created or deleted a note, when a record changed, and who changed a user's role, for accountability, debugging and compliance. Console logs disappear, so the record had to be durable.

#### Decision

An `ActivityLog` table in DynamoDB. Each entry has an ID, a timestamp, the actor, the action (for example `NOTE_CREATED` or `USER_PASSWORD_CHANGED` in the ADR's examples), a tag for the category, and a JSON payload with extra context. Controllers and services call a shared `logActivity` helper. Staff can see note-related entries, and admins can see everything.

#### Options considered

Ephemeral console logs against a durable store. The ADR rules out console logs.

#### Why

An audit trail lets staff see who did what and discourages careless or malicious changes. If an account is compromised, the log shows what it touched.

#### Consequences

The table grows with every action. The ADR expected each request to pay for a synchronous write. It also notes that logging user actions may need consent or a privacy policy update.

#### Since then

- `logActivity` became fire-and-forget. The write is not awaited, and a failed write is printed to the server log without failing the request.
- Entries use three tags: behavior note, observer note and auth event.
- All entries sit in one partition, with sort keys that start with the timestamp, so the log reads newest first.
- The activity log screen filters by actor, action, tag and date, and exports the filtered entries to CSV.

---

## ADR-008: CSS custom properties instead of inline styles

I wrote ADR-008, ADR-009 and ADR-010 alongside the frontend refactor they describe.

#### Context

The first version of the frontend styled everything with JavaScript inline style objects. That caused four problems:

- Every one of 20 or more components had its own ternaries choosing between light and dark colors.
- Inline styles cannot use `:hover`, `:focus` or keyframe animations, so hover states needed mouse-enter and mouse-leave handlers in JavaScript.
- Style objects added 50 to 150 lines of non-functional code to each component.
- Colors were hard-coded per component with no single source, which led to slight mismatches between screens.

#### Decision

Move to CSS custom properties and external stylesheets:

- Theme variables are defined once in `styles/variables.css`, with dark values under `[data-theme="dark"]`.
- Shared classes such as `.oas-card`, `.oas-btn-primary` and `.oas-modal-overlay` live in `styles/global.css`.
- Each component has its own `.css` file next to it.
- Toggling dark mode sets one attribute on the `<html>` element, and every variable switches without any JavaScript ternaries.

#### Options considered

The ADR compares the inline style objects we had with CSS variables plus external stylesheets. It does not evaluate other styling libraries.

#### Why

Dark mode lives in one file. Hover, focus and animation use native CSS. Component files are shorter and focused on logic. Changing a color in one place updates the whole app.

#### Consequences

Class names need care to avoid collisions. Naming each stylesheet after its component reduces that risk. The migration touched every component file. Developers maintain a `.jsx` file and a `.css` file per component.

---

## ADR-009: Split the single-file frontend into components

#### Context

The original frontend was a single `App.jsx` holding all of the UI: login, home screen, animal portal, note modals, user management, the activity log and more. At its peak it was over 4,000 lines. Several developers editing one file caused constant merge conflicts. Finding a feature meant scrolling through thousands of lines. The ADR also cites render performance, since every state change re-evaluated one large render tree, and the impossibility of testing features in isolation.

#### Decision

The monolith was split into one component per file, organized by role:

- `screens/` holds top-level views tied to the URL, such as the activity log, user management and locations.
- `components/` holds reusable pieces such as the animal portal, animal selection and the user dropdown.
- `components/notes/` groups the note cards and note modals, since they share data shapes.
- Each `.jsx` file has a `.css` file next to it.
- Shared code lives in `api.js`, `hooks.js`, `constants.js` and `utils.js`.

After the split, `App.jsx` handles only authentication state, URL routing and dark mode, in roughly 280 lines.

#### Options considered

Keeping the single file or splitting it by feature and role.

#### Why

Developers working in separate files rarely conflict. Each component can be read on its own. Styles sit next to the components they affect. The folder layout follows the app's navigation, which makes onboarding easier.

#### Consequences

There are more than 40 JSX and CSS files to navigate. Props have to pass through several levels, which ADR-010 addresses. The extraction had to be careful not to break shared state. Import paths are longer and must be updated when files move.

---

## ADR-010: Local state and prop drilling

#### Context

After the split in ADR-009, state had to flow between more than 40 components. The tree is shallow: `App.jsx` handles auth and routing, screens render directly under it, and components nest one or two levels deep at most.

#### Decision

Use local `useState` and `useEffect` with props, and no global state library or Context providers.

- `App.jsx` owns the current user, the access token and the dark mode setting, and passes them to screens.
- Each screen owns its own fetched data. For example, the home screen owns its list of animals.
- Shared behavior lives in custom hooks: `useResponsive`, `useFocusTrap` and `useEscapeKey`.
- API calls live in `api.js`, a plain module that holds the auth token in a module variable, outside React state.

#### Options considered

Redux, a global store with actions and reducers, which the ADR notes adds about 10 KB and a lot of boilerplate. React's Context API. Local state with prop drilling.

#### Why

It adds no dependencies. State sits next to the component that uses it, so data flow is easy to trace. There are no action creators, reducers or providers to write. Hooks share behavior without sharing state.

#### Consequences

Some props, such as `darkMode` and `onLogout`, pass through every screen whether it uses them or not. If the tree grows deeper, prop drilling gets unwieldy. Components can only communicate by lifting state to a common parent.

---

## ADR-011: Request validation with Zod

#### Context

The backend receives request bodies and query parameters that must be validated before use. Without validation, bad input could corrupt data, cause runtime errors, or open security holes such as type confusion.

#### Decision

Validate input with Zod schemas at the request boundary, in the controllers, before any business logic runs. Schemas are defined in `src/models/` and reused.

#### Options considered

The ADR lists three: manual validation in each controller, centralized validation middleware, and a schema library such as Zod, Joi or AJV. It chose Zod.

#### Why

Zod validates and narrows TypeScript types in one step, so validated data is typed. A schema is written once and reused. Its error messages are detailed enough to return to the frontend. Malformed input is caught before it reaches business logic.

#### Consequences

Every request pays a small parsing cost. The team had to learn Zod's syntax and error handling. Schemas add code to maintain. Zod also nudges developers to validate endpoints they might otherwise skip.

#### Since then

Controllers use Zod's safe parsing and return a 400 response with the error tree. A few one-field endpoints, such as the note status and staff comment updates, check their field by hand.

---

## ADR-012: Two-tier rate limiting

#### Context

Without rate limits, one user or attacker could overwhelm the API for everyone, run up OpenAI charges through the summary endpoint, or brute-force passwords and tokens.

#### Decision

Two limits, both returning HTTP 429:

- A general limit of 300 requests a minute per user or IP, applied to every endpoint except DELETE requests, so bulk deletes keep working.
- A summarization limit of 6 requests a minute per user or IP on `POST /api/pets/:petId/behavior-notes/summarize`.

#### Options considered

The ADR does not list alternatives.

#### Why

The limits control cost, keep the API available, and make brute-force attempts impractical. Summaries are slow and paid. Six a minute works out to one summary every ten seconds per user, which the ADR judges a fair wait for staff.

#### Consequences

Legitimate bulk work can hit the general limit. Rate limiting adds code and state to operate. Clients that retry on a poor mobile connection can be throttled unfairly.

#### Since then

- The limiters key on the signed-in user's ID when there is one, and fall back to the client IP.
- Express trusts one proxy hop, so the client IP is read correctly behind the development proxy.
- Login has its own limit of 20 attempts a minute.
