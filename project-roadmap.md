# RetroWave — Product & Development Roadmap

> **Purpose:** A practical project reference for building RetroWave while learning to become an independent Backend Software Engineer.
>
> **Working principle:** Understand every decision and implementation before accepting it. AI tools may help explain, review, and accelerate work, but they must not replace understanding.

---

## 1. Product vision

RetroWave is a collaborative retrospective board for teams. It helps a team reflect on a sprint, collect feedback anonymously, agree on improvement measures, and preserve the results for future retrospectives.

The core board has three categories:

| Category | Purpose |
|---|---|
| **Positive** | What went well during the sprint? |
| **Negative** | What did not go well? What should improve? |
| **Measures** | What actions should the team take in the next sprint? |

The product should be simple to join: a host creates a board and shares an invitation link. Participants join as guests; conventional user registration is not required for the MVP.

### Product goals

- Make it easy for a team to run a retrospective.
- Allow honest feedback through anonymity between board participants.
- Support live collaboration.
- Help teams turn discussion into concrete improvement measures.
- Keep a history of completed retrospectives and their reports.
- Keep the implementation understandable, maintainable, testable, and suitable for learning real-world backend engineering.

---

## 2. Agreed technology direction

These are the current project choices, not a reason to introduce every technology immediately.

| Area | Current direction |
|---|---|
| Frontend | React + TypeScript |
| Frontend build tooling | Vite (recommended starting point) |
| Backend | NestJS + TypeScript |
| API | REST for normal operations |
| Real-time communication | WebSockets / Socket.IO |
| Database | PostgreSQL |
| Local infrastructure | Docker |
| Frontend tests | Vitest |
| End-to-end tests | Playwright |
| Backend tests | Jest is the current NestJS-oriented proposal; confirm the final test setup before implementation |
| Routing | React Router is the current proposal |
| ORM | Not decided: compare Prisma and TypeORM before choosing |

**Do not add prematurely:** Redis, Kubernetes, microservices, or other infrastructure without a demonstrated requirement. Start with a modular monolith and a clear separation of responsibilities.

---

## 3. Core product rules and behaviour

These rules guide both backend and frontend implementation.

### 3.1 Boards, guests, and access

- A host creates a retrospective board and shares an invitation link.
- Participants join through the link as guests; no normal account registration is required for the MVP.
- A guest session identifies a participant's temporary session on a particular board.
- The host has host permissions and also participates in the retrospective like everyone else.
- The host is included in the participant completion count.
- Host permissions and participant status are separate concepts. Being the host must not make the host's feedback identifiable to other participants.
- A board must not be accessible merely because someone guesses its ID. Use unguessable invitation/access tokens and enforce permissions on the backend.
- No registration does **not** mean no security or authorization.

### 3.2 Anonymity

- Feedback is anonymous to other board participants, including the host.
- The backend may retain a private association between a participant session and its own comments so that the participant can edit or delete their own comments.
- That association must never be exposed through participant/host APIs, PDF reports, logs, or analytics.
- The product promise is anonymity between board participants. Do not claim that anonymity from infrastructure administrators or people with server/database access is technically guaranteed.
- The host must not have an API or UI to look up who authored a comment.

### 3.3 Writing and reveal

- During the writing phase, participants submit feedback.
- Other participants cannot see submissions until the host reveals them.
- Participants may see their own submissions while writing.
- Visibility must be enforced by the backend, not merely hidden in the frontend.
- The host explicitly reveals feedback when the team is ready.

### 3.4 Timer

- The host controls the timer: start, pause, resume, and reset.
- The timer state is stored by the backend (for example, start time, duration, and status).
- The frontend calculates and displays the remaining time using the server-provided state.
- A sound reminder plays with one minute remaining.
- Each participant's browser plays its own reminder. Browser audio may require an initial user interaction to become available.
- Reaching zero does not automatically reveal feedback. The host decides when to reveal it.
- The timer must remain correct if the host refreshes or closes the browser.

### 3.5 Completion tracking

- Participants can mark themselves **Done** or **Not done**.
- The host can see a completion count such as `3 / 8`.
- The denominator is the number of admitted participants, including the host—not the number of invitation links or comments.
- Completion is tracked once per participant, not once per click or comment.
- A participant can change their completion state.
- Proposed behaviour to confirm: editing feedback after marking Done should return that participant to Not done.

### 3.6 Board lifecycle

Current proposed lifecycle:

`CREATED → WRITING → DISCUSSION → COMPLETED`

- The backend owns and validates state transitions.
- The frontend reflects the current board state and only offers actions allowed in that state.
- Once completed, the board is read-only.
- Timer expiry does not itself move the board to the reveal/discussion phase.
- An `ARCHIVED` state may be considered later if the product needs it; it is not required for the first MVP.

### 3.7 Disconnect and recovery

- If a participant disconnects, their session and submitted feedback should remain available so they can reconnect.
- If the host loses the browser session, there should be a secure way to recover host access. The exact recovery mechanism remains to be designed.
- The backend, not an open browser tab, is the source of truth for board state.

### 3.8 PDF report

- A completed retrospective can produce a downloadable PDF report.
- Generate the report on the backend rather than relying on a browser screenshot.
- The report can contain sprint/board metadata, the three feedback categories, agreed measures, and completion information.
- Do not reveal comment authorship in the report.
- Keep the completed board available as a read-only reference.
- A background job for PDF generation can be considered later if report generation becomes slow; it is not necessary to start with one.

---

# 4. Development phases and deliverables

Build in vertical slices where possible: complete a small backend capability, connect it to the frontend, and test the whole behaviour before moving on.

## Phase 0 — Product definition and engineering foundation

**Outcome:** A clear, runnable project foundation with decisions documented. No full product functionality is expected yet.

### Product / documentation
- [ ] Create and maintain `PRODUCT_VISION.md`.
- [ ] Create and maintain this `PRODUCT_ROADMAP.md`.
- [ ] Record significant technical choices in `ARCHITECTURE_DECISIONS.md` (decision, context, alternatives, trade-offs, reason).
- [ ] Define MVP scope and explicitly list what is out of scope.
- [ ] Confirm unresolved decisions listed in Section 6.

### Backend
- [ ] Create the NestJS application.
- [ ] Establish a modular backend structure.
- [ ] Add configuration management using environment variables.
- [ ] Add basic health-check endpoint.
- [ ] Add request validation and a consistent error-response approach.
- [ ] Set up backend linting, formatting, and test commands.
- [ ] Add a basic backend test to verify the application starts and responds.

### Frontend
- [ ] Create the React + TypeScript application using Vite.
- [ ] Set up the initial application entry point and component structure.
- [ ] Set up routing when the first pages are introduced.
- [ ] Establish shared styling and basic responsive layout conventions.
- [ ] Set up linting, formatting, and Vitest.
- [ ] Add a basic frontend test and verify the app starts.

### Infrastructure / repository
- [ ] Create the Git repository and a sensible `.gitignore`.
- [ ] Agree on a folder/repository structure (monorepo or separate repositories still needs a decision).
- [ ] Add Docker-based local development.
- [ ] Run PostgreSQL locally through Docker.
- [ ] Add an example environment file with placeholder values only.
- [ ] Document setup and run instructions in `README.md`.
- [ ] Add a basic CI workflow later in this phase or the next, once local commands are stable.

**Phase 0 exit criteria**
- Frontend and backend start locally.
- PostgreSQL starts locally in Docker.
- Configuration and secrets are not committed.
- Linting and basic tests run successfully.
- The project structure and key decisions are documented.

---

## Phase 1 — Core board and guest participation

**Outcome:** A user can create a board, join it as a guest, and submit feedback in the three categories. Data persists in PostgreSQL. This is the first usable product slice.

### Features delivered
1. Create a retrospective board.
2. Join a board using an invitation link.
3. Establish a guest participant session.
4. Display the three feedback columns.
5. Add, edit, and delete one's own feedback.
6. Enforce anonymous feedback and permissions.
7. Persist board, participants, and feedback.

### Backend work
- [ ] Design the initial PostgreSQL data model.
- [ ] Decide and configure the ORM (Prisma or TypeORM) after comparing trade-offs.
- [ ] Implement board creation and board retrieval.
- [ ] Generate secure, unguessable invitation/access tokens.
- [ ] Implement guest join/session creation and reconnection basics.
- [ ] Model the host separately from participant status/permissions.
- [ ] Include the host as a participant.
- [ ] Implement feedback creation, editing, and deletion.
- [ ] Validate that a participant can edit/delete only their own feedback.
- [ ] Enforce board access and role permissions on every relevant endpoint.
- [ ] Enforce feedback visibility rules on the server.
- [ ] Avoid returning internal author/session mappings in API responses.
- [ ] Add database migrations and seed/development data where useful.
- [ ] Add unit and integration tests for board, guest, feedback, and authorization behaviour.

### Frontend work
- [ ] Build a board creation screen with essential sprint/board details.
- [ ] Build the guest join flow from an invitation link.
- [ ] Store the guest session securely according to the chosen browser/session design.
- [ ] Build the retrospective board layout with Positive, Negative, and Measures columns.
- [ ] Build feedback creation and editing UI.
- [ ] Allow a participant to delete their own feedback.
- [ ] Show the participant's own feedback during the writing phase.
- [ ] Do not display other participants' feedback before reveal.
- [ ] Show clear loading, empty, validation, and error states.
- [ ] Make the board usable on desktop and smaller screens.
- [ ] Add component tests for the core board and feedback flows.

### Phase 1 exit criteria
- A host can create a board and share its invitation link.
- A guest can join without creating a normal account.
- The host can participate as a normal anonymous contributor.
- Participants can create, edit, and delete their own feedback.
- Other participants cannot see feedback before reveal.
- Data survives browser refreshes and server restarts.
- Unauthorized access and editing attempts are rejected by the backend.
- Automated tests cover the important permissions and data rules.

---

## Phase 2 — Live collaboration and retrospective session controls

**Outcome:** Multiple participants can work on the same board together, see permitted updates live, and follow a shared timer and session progress.

### Features delivered
1. Live board updates.
2. Participant presence / connected status (without exposing comment authorship).
3. Host-controlled timer.
4. One-minute sound reminder.
5. Done / Not done completion tracking.
6. Host-controlled reveal and phase transitions.
7. Reconnection and state synchronization.

### Backend work
- [ ] Add WebSocket / Socket.IO support.
- [ ] Authenticate/authorize socket connections using the guest/host session.
- [ ] Define the real-time event contract (event names, payloads, permissions).
- [ ] Broadcast only data that the current board phase permits a participant to see.
- [ ] Persist timer state on the server.
- [ ] Implement host-only start, pause, resume, and reset timer commands.
- [ ] Calculate/derive remaining time from server state rather than trusting a browser interval.
- [ ] Implement host-only reveal and lifecycle transitions.
- [ ] Implement participant completion state and completion count.
- [ ] Ensure each admitted participant is counted once; include the host.
- [ ] Define what happens when participants join late.
- [ ] Re-send/synchronize current board, phase, timer, and completion state after reconnect.
- [ ] Add tests for socket authorization, event visibility, timer commands, and lifecycle transitions.

### Frontend work
- [ ] Connect the board to the WebSocket server.
- [ ] Update the board live when permitted feedback or session state changes.
- [ ] Display participant presence without linking people to anonymous feedback.
- [ ] Build host timer controls.
- [ ] Display the shared countdown based on server state.
- [ ] Play a sound locally when one minute remains.
- [ ] Handle browser audio restrictions gracefully (for example, provide an enable-sound interaction).
- [ ] Build the Done / Not done control.
- [ ] Display completion progress such as `3 / 8`.
- [ ] Build host controls for reveal and phase transitions.
- [ ] Show clear connection/reconnection status.
- [ ] Refresh or reconnect without losing the current board state.
- [ ] Add frontend tests for timer display, completion UI, and real-time state updates.

### Phase 2 exit criteria
- Changes are synchronized between connected participants.
- Participants only receive feedback they are allowed to see.
- The host alone can control the timer and reveal/phase transitions.
- Timer state remains correct after refresh/reconnection.
- One-minute reminder works where browser audio is enabled.
- Completion counts are correct and include the host.
- Reconnecting participants receive the current server state.

---

## Phase 3 — Completion, PDF reporting, and retrospective history

**Outcome:** A team can finish a retrospective, preserve its results, download a report, and refer to previous boards.

### Features delivered
1. Complete a board.
2. Make a completed board read-only.
3. Generate and download a PDF report.
4. Preserve completed boards.
5. Browse previous retrospectives.
6. Improve the Measures category into trackable actions (scope to be confirmed).

### Backend work
- [ ] Implement the final board-completion command and permission checks.
- [ ] Reject feedback changes after completion.
- [ ] Design a stable report data model.
- [ ] Generate PDF reports on the backend.
- [ ] Ensure reports never reveal feedback authorship.
- [ ] Provide a secure report download endpoint.
- [ ] Store completed board data and report metadata.
- [ ] Implement a board-history/list endpoint.
- [ ] Add pagination if history can grow.
- [ ] Add tests for read-only behaviour, report contents, report access, and anonymity.
- [ ] Consider background PDF generation only if actual performance needs justify it.

### Frontend work
- [ ] Build the host's complete-retrospective flow with confirmation.
- [ ] Display completed/read-only state.
- [ ] Add a PDF download action.
- [ ] Build a list/history view of previous boards.
- [ ] Build a read-only view for a previous retrospective.
- [ ] Display report generation/download errors clearly.
- [ ] Add tests for completion, history, and download flows.

### Optional action-tracking enhancement
The Measures column can later become a set of improvement actions with:
- [ ] Action description.
- [ ] Owner (if the team wants named ownership; this is separate from anonymous feedback).
- [ ] Due date or target sprint.
- [ ] Status (for example, Open, In progress, Done).
- [ ] Review outcome in the next retrospective.

Keep this enhancement small initially. Do not let action tracking delay the core retrospective and PDF workflow.

### Phase 3 exit criteria
- The host can complete a board.
- Completed boards cannot be modified through the API or UI.
- A PDF can be generated and downloaded.
- The PDF preserves the retrospective content without author identities.
- Previous boards can be found and viewed read-only.

---

## Phase 4 — Product improvements and advanced capabilities

**Outcome:** Improve the usefulness of RetroWave based on real usage rather than adding complexity for its own sake.

Potential features (prioritize based on feedback):

### Product features
- [ ] Voting on feedback or measures.
- [ ] Discussion threads or replies.
- [ ] Reusable retrospective templates.
- [ ] Better action tracking across sprints.
- [ ] Team dashboard.
- [ ] Trends across previous retrospectives.
- [ ] AI-assisted summary of themes and suggested actions, with human review.
- [ ] Export improvements and configurable report layouts.

### Backend improvements
- [ ] Add analytics endpoints only for clearly defined product needs.
- [ ] Add background jobs if a real workload requires them.
- [ ] Add rate limiting and abuse protection to public board/invitation flows.
- [ ] Review database indexes and query performance.
- [ ] Improve structured logging and operational monitoring.
- [ ] Review security, token expiry, session revocation, and data retention.
- [ ] Add performance and load tests for realistic team sizes.
- [ ] Add Redis only if measured requirements justify it.
- [ ] Consider deployment scaling only when actual usage requires it.

### Frontend improvements
- [ ] Improve accessibility and keyboard navigation.
- [ ] Improve mobile/tablet experience.
- [ ] Add dashboard and trend visualizations if supported by product needs.
- [ ] Add template selection and configuration.
- [ ] Add clear AI-summary review and approval UI if AI features are introduced.

### Delivery / operations
- [ ] Deploy to a production-like environment.
- [ ] Set up CI/CD.
- [ ] Configure secure secrets and environment-specific settings.
- [ ] Add monitoring, error tracking, backups, and restore procedures.
- [ ] Document deployment and operational recovery.

**Phase 4 exit criteria:** Features are prioritized using evidence, security and performance are tested, and the application can be operated reliably in its intended environment.

---

# 5. Cross-cutting engineering standards

These apply in every phase.

## Backend quality
- Keep controllers thin; put business rules in services/domain logic.
- Validate all external input at the API boundary.
- Enforce authorization and lifecycle rules on the server.
- Use database constraints and transactions where appropriate.
- Keep secrets and sensitive tokens out of source control and logs.
- Return deliberate, consistent API responses and errors.
- Avoid exposing internal database entities directly without considering the API contract.
- Write tests for business rules, permissions, and failure cases—not only happy paths.

## Frontend quality
- Keep components focused and reusable where reuse is real.
- Separate UI state from server state where appropriate.
- Treat backend responses as the source of truth for permissions and board state.
- Handle loading, empty, error, and disconnected states.
- Do not rely on frontend hiding as a security control.
- Make the interface accessible and responsive.

## Testing strategy
- **Unit tests:** individual functions, services, and business rules.
- **Integration tests:** API + database behaviour, validation, authorization, and persistence.
- **Component tests:** important React interactions and rendering states.
- **End-to-end tests:** complete user journeys through the running application.
- **Manual exploratory testing:** use it to discover usability issues, not as a replacement for automated coverage.

## Learning and AI-assisted development workflow
For each feature:
1. Describe the user problem and expected behaviour.
2. Agree on acceptance criteria before implementation.
3. Discuss the design and at least one meaningful alternative.
4. Identify the data model, API contract, and permission rules.
5. Break work into small backend and frontend tasks.
6. Implement one small step at a time.
7. Explain every important line, concept, and trade-off.
8. Write or review tests and run them.
9. Review the diff for correctness, security, readability, and unnecessary complexity.
10. Ask yourself: “Could I explain this design and debug it without the AI?”

Use OpenSpec to structure changes/specifications and keep decisions traceable. Keep `openspec/config.yaml` concise and limited to durable project context and guidance; put product vision, roadmap, architecture decisions, and feature-specific requirements in their own documents/specifications.

---

# 6. Decisions still to confirm

Do not silently treat these as settled decisions. Resolve them before the relevant implementation.

| Topic | Current status / question |
|---|---|
| Multiple teams / data isolation | Recommended that one RetroWave installation supports many independent teams/boards. Confirm the intended team/workspace model. |
| Repository structure | Monorepo or separate frontend/backend repositories? |
| ORM | Compare Prisma and TypeORM, then choose. |
| Backend test framework | Confirm Jest or another setup for NestJS. |
| Host recovery | Decide how the host securely recovers access if their browser session is lost. |
| Late joiners | Can guests join after writing starts? If yes, do they count in the completion denominator? |
| Completion after editing | Should editing feedback after marking Done automatically change the participant back to Not done? |
| Guest session storage | Decide token lifetime, browser storage approach, expiry, and revocation. |
| Invitation policy | Decide whether invitation links expire, can be revoked, or can be regenerated. |
| Board retention | Decide how long completed boards and reports are retained and whether hosts can delete them. |
| Measures ownership | Decide whether action owners are named, anonymous, or configurable. |
| Archive state | Decide whether `ARCHIVED` is needed beyond `COMPLETED`. |

---

# 7. Suggested initial domain model (conceptual, not final database schema)

Use this as a discussion aid. Refine it before creating migrations.

- **Board:** title/sprint metadata, lifecycle state, timer state, creation and completion timestamps.
- **Participant:** board membership, guest session identity, participant completion state, connection/presence information.
- **Board access / invitation:** secure token or token hash, permissions, expiry/revocation metadata.
- **Feedback item:** board, category (`POSITIVE`, `NEGATIVE`, `MEASURE`), content, timestamps, and a private owner/session association for own-item permissions.
- **Action item (later enhancement):** measure/action, optional owner, target date/sprint, status.
- **Report (if persisted):** board reference, generated file metadata, creation timestamp.

Important modelling principle: a board role (such as `HOST`) is not the same thing as whether a person is participating or has marked the retrospective Done. Keep permissions, participant membership, and completion status as separate concepts.

---

# 8. Definition of done for every feature

A feature is not complete just because the UI appears to work.

- [ ] The user problem and acceptance criteria are clear.
- [ ] Backend behaviour and validation are implemented where required.
- [ ] Authorization and data privacy are enforced by the backend.
- [ ] Frontend behaviour is connected to real API/server state.
- [ ] Loading, empty, error, and edge cases are considered.
- [ ] Relevant unit, integration, component, or end-to-end tests pass.
- [ ] Linting and type-checking pass.
- [ ] The code has been reviewed and unnecessary complexity removed.
- [ ] Documentation and OpenSpec artifacts are updated where needed.
- [ ] I can explain the implementation, alternatives, and trade-offs in my own words.

---

## 9. Guiding principle

**Build a reliable, understandable product before building an impressive architecture.**

RetroWave is both a product and an engineering learning journey. Prefer a simple design that solves the current requirement, understand its limitations, and evolve it when a real requirement justifies the next level of complexity.

