# PollWave — Live Polling & Q&A App
### Technical Spec

---

## 1. Context & Problem Statement

**Why build this?**

Getting a live, honest read on a room full of people is surprisingly hard. A speaker asking "show of hands" gets biased, low-resolution answers (people copy their neighbor, quiet people don't raise their hand). Tools like Slido or Mentimeter solve this well but are closed products — there's no lightweight, self-hosted way to spin up a room, collect anonymous votes, and show live results without an account or a paid plan.

**User pain points this solves:**
- **Hosts** (instructors, speakers, meeting facilitators) need a fast way to gauge a room in real time without interrupting the flow of a session, and without every participant needing to sign up for something
- **Participants** want a frictionless way to weigh in — join via a code or link, vote, done. No account, no app install
- **Anonymity matters** — participants are more honest when their vote isn't tied to their identity in front of the group

**Secondary purpose (project-level, not product-level):** this build is also a vehicle for rebuilding hands-on Node.js/Express + Socket.io + Redis + PostgreSQL practice, and for re-establishing a disciplined git/GitHub workflow (feature branches, conventional commits, PRs, squash-merges) after time away from regular project work.

**Use Cases**

Covered by v1 scope:
- **Classroom/lecture checks** — instructor polls comprehension mid-lecture, students vote anonymously from phones, instructor adjusts pacing live
- **Conference/meetup talks** — speaker polls the audience's opinion or experience level, results shown on the shared screen in real time
- **Team meetings/standups** — quick temperature-check votes without derailing into a long discussion
- **Workshops/training sessions** — facilitator runs a quick quiz-style poll between sections to check retention
- **Live events/panels** — MC polls the room for icebreakers or audience sentiment between segments

Would need extensions beyond v1 (see Section 2, Non-Goals):
- **Q&A/audience questions** — participants submit questions instead of voting, others upvote the ones they want answered (Phase 7)
- **Icebreaker word clouds** — free-text answers visualized as a word cloud
- **Trivia/quiz mode with scoring** — timed polls with a correct answer and a leaderboard

---

## 2. Goals & Non-Goals

### Goals (v1)
- Host can create a room and get a shareable join code/link
- Participants can join a room with no account, from any device with a browser
- Host can publish a multiple-choice poll; participants vote once per poll
- All connected clients (host + participants) see vote tallies update live, without refreshing
- Host can close a poll and open a new one within the same room
- Basic persistence — rooms, polls, and votes survive a server restart (Postgres), even though live state is ephemeral (Redis)
- One vote per participant per poll, enforced server-side

### Non-Goals (v1) — explicitly deferred
- **User accounts / authentication** — rooms are protected by a host token, not a login system
- **Q&A / free-text question submission with upvoting** — the "Q&A" half of the product concept; deferred to a later phase (see Section 5, Phase 7) since it changes the data model (free-text + ranking instead of fixed options)
- **Word cloud / free-text visualization polls** — different results-rendering path, deferred
- **Quiz mode with correct answers + scoring/leaderboard** — deferred
- **Horizontal scaling / multi-instance deployment** — the Redis pub/sub layer is built to make this *possible* later, but running multiple server instances behind a load balancer is not a v1 requirement
- **Mobile app** — browser-only
- **Poll editing after publish** — a published poll's options are immutable; host closes and creates a new one instead

---

## 3. Architecture & Data Flow

### 3.1 System Overview

**Clients** (2 roles, same connection types)

```
┌───────────────┐                       ┌───────────────┐
│    Host UI    │                       │ Participant UI │
│   (browser)   │                       │   (browser)    │
└───────┬───────┘                       └───────┬───────┘
        │  REST (create/fetch room)             │
        │  Socket.io (publish/close poll)        │  Socket.io (join, vote)
        └───────────────────┬────────────────────┘
                             │
                             ▼
```

**Server** (single Express process, v1)

```
                    ┌───────────────────────────────┐
                    │           Express App          │
                    │                                 │
                    │  ┌───────────────────────────┐  │
                    │  │      Sockets Layer          │  │   ◀── emits events
                    │  │  (room:join, poll:*,        │  │       back out to
                    │  │   vote:cast handlers)       │  │       clients
                    │  └─────────────┬───────────────┘  │
                    │                │                   │
                    │                ▼                   │
                    │  ┌───────────────────────────┐  │
                    │  │      Services Layer         │  │
                    │  │  (room / poll / vote logic) │  │
                    │  └──────┬───────────────┬──────┘  │
                    └─────────┼───────────────┼─────────┘
                              │               │
                write/read   │               │  publish event /
                              ▼               ▼  read presence
                  ┌─────────────────┐  ┌──────────────────┐
                  │   PostgreSQL     │  │       Redis        │
                  │ durable state:   │  │ ephemeral state:   │
                  │ rooms, polls,    │  │ pub/sub broadcast,  │
                  │ votes            │  │ room presence       │
                  └─────────────────┘  └────────┬───────────┘
                                                  │
                                     subscriber rebroadcasts
                                     message to Sockets Layer,
                                     which emits to all clients
                                     in that room (see Section 3.2)
                                                  │
                                                  ▼
                                    (back up to Sockets Layer above)
```

**Flow in words:** both UIs talk to the same Express app — REST for one-off requests (create/fetch room), Socket.io for anything real-time (join, publish/close poll, cast vote). The Sockets Layer delegates business logic to the Services Layer, which reads/writes durable state in Postgres and publishes real-time events to Redis. A Redis subscriber (running in the same process, in v1) picks up published events and hands them back to the Sockets Layer, which emits them to every client in the room — this round trip through Redis is what makes the design ready for multiple server instances later (Phase 4), even though only one instance runs in v1.

### 3.2 Data Flow — casting a vote (the critical path)

1. Participant's client emits `vote:cast` over their existing socket connection with `{pollId, optionId}`
2. Socket handler validates: poll exists and is `open`, `optionId` is a valid option, participant hasn't already voted on this poll (checked via `participant_id` + unique constraint)
3. Vote is written to Postgres (`INSERT INTO votes ...`)
4. Service recomputes tallies for the poll (`SELECT option_id, COUNT(*) FROM votes WHERE poll_id = $1 GROUP BY option_id`)
5. Server publishes `poll:results` to the room's Redis channel (`room:{code}:events`)
6. Every server instance subscribed to that channel (just one, in v1) receives the message and re-emits `poll:results` to all sockets joined to that Socket.io room
7. Host and all participants' UIs update the live results bar chart

### 3.3 REST API

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/rooms` | none | Create room → `{code, hostToken}` |
| GET | `/rooms/:code` | none | Fetch room + current open poll (page load / rejoin) |
| GET | `/rooms/:code/polls/:pollId/results` | none | Fetch results (fallback if a socket event was missed) |

### 3.4 Socket Events

| Event | Direction | Payload | Notes |
|---|---|---|---|
| `room:join` | client → server | `{code, participantId}` | `participantId` generated client-side, persisted in `localStorage` for rejoin |
| `room:state` | server → client | `{poll, participantCount}` | sync on join |
| `poll:publish` | host → server | `{hostToken, question, options}` | rejected if `hostToken` doesn't match room |
| `poll:opened` | server → all clients | `{poll}` | |
| `vote:cast` | client → server | `{pollId, optionId, participantId}` | |
| `poll:results` | server → all clients | `{pollId, tallies}` | |
| `poll:close` | host → server | `{hostToken, pollId}` | |
| `poll:closed` | server → all clients | `{pollId, finalTallies}` | |

### 3.5 Database Schema (PostgreSQL)

**rooms**
| column | type | notes |
|---|---|---|
| id | uuid pk | |
| code | varchar(8) unique | short join code, indexed |
| host_token | varchar | secret, never exposed to non-host clients |
| created_at | timestamp | |
| status | enum(`active`,`closed`) | |

**polls**
| column | type | notes |
|---|---|---|
| id | uuid pk | |
| room_id | uuid fk → rooms, indexed | |
| question | text | |
| options | jsonb | array of `{id, label}` |
| status | enum(`draft`,`open`,`closed`) | |
| created_at | timestamp | |

**votes**
| column | type | notes |
|---|---|---|
| id | uuid pk | |
| poll_id | uuid fk → polls, indexed | |
| option_id | varchar | must match an id in the parent poll's `options` |
| participant_id | uuid | client-generated, anonymous |
| created_at | timestamp | |

Constraint: `UNIQUE(poll_id, participant_id)` — enforces one vote per participant per poll at the DB level, not just in application logic.

### 3.6 Redis Keys

| Key pattern | Type | Purpose | TTL |
|---|---|---|---|
| `room:{code}:events` | pub/sub channel | broadcast poll/vote events across instances | n/a |
| `room:{code}:participants` | set | connected participant IDs, for live count | refreshed on heartbeat, evicted on disconnect |

---

## 4. Security & Failure Handling

### 4.1 Authentication / Authorization
- No user accounts. **Host identity = possession of `hostToken`**, issued on room creation and never displayed to participants. The host's client stores it (e.g. in `localStorage`); it's sent with every host-only action (`poll:publish`, `poll:close`)
- Any socket action that mutates poll state server-side re-validates the `hostToken` against the room record — never trust the client's claim of being the host from UI state alone
- **Participant identity** is a client-generated UUID, not tied to any account — sufficient for one-vote-per-poll enforcement, not for real identity/security guarantees. This is an intentional trade-off: anonymity is a goal, not a gap

### 4.2 Rate Limiting
- **Room creation**: rate-limited per IP (e.g. 10 rooms/hour) to prevent spam room floods
- **Vote casting**: rate-limited per `participant_id` per poll (e.g. reject if a vote for the same poll was already recorded — the DB unique constraint is the real backstop; a socket-level check is the fast-path rejection to avoid unnecessary DB round trips)
- **Poll publish**: rate-limited per `hostToken` to prevent accidental rapid-fire poll creation from a buggy client/double-click

### 4.3 Edge Cases
| Case | Handling |
|---|---|
| Participant votes twice (double-click, reconnect) | DB unique constraint rejects the second insert; server responds with current tally instead of an error state |
| Participant joins after a poll is already open | `room:state` on join includes the currently open poll, so late joiners can still vote |
| Host disconnects mid-poll | Poll stays open — the poll's lifecycle lives in Postgres, not in the host's socket connection. Host can reconnect and still close it via `hostToken` |
| Participant disconnects mid-vote | Vote either completed (in DB) or didn't — no partial-vote state possible since it's a single insert |
| Two votes race for the same participant/poll | DB unique constraint is the source of truth; whichever insert wins, the second is rejected — no lost-update problem |
| Room code collision on creation | Generation retries with a new code on unique-constraint violation |
| Invalid/expired room code on join | Server responds with an explicit `room:not_found` event; client shows a clear error, not a silent hang |
| Redis connection drops | Pub/sub broadcast fails soft — log the error, but don't crash the poll-casting flow; results remain fetchable via the REST fallback endpoint (Section 3.3) until Redis recovers |

### 4.4 Rollback Strategy
- Each phase (see Section 5) is merged via its own PR — a broken phase can be reverted independently via `git revert` on its merge commit without touching unrelated code
- Database migrations are additive and reversible (each migration has a corresponding down-migration) so a bad schema change in one phase can be rolled back without data loss in unrelated tables
- No destructive migrations (dropping columns/tables) until the phase that introduced them has been stable for at least one subsequent phase

---

## 5. Milestones & Deliverables

Each phase = one feature branch → one PR (with a real description + manual test notes) → squash-merge into `main` → tag when the phase's done-criteria is met.

### Phase 0 — Scaffolding (`chore/project-setup`)
**Checklist:**
- [ ] Repo init, `package.json`, ESLint/Prettier config
- [ ] Folder structure: `src/routes`, `src/sockets`, `src/db`, `src/services`
- [ ] Express server boots with a `/health` route
- [ ] Postgres connection + migration tool (e.g. `node-pg-migrate`)
- [ ] Redis connection
**Testing criteria:** `npm run dev` boots without error; `/health` returns `200`; startup logs confirm DB and Redis connections succeeded

### Phase 1 — Room Creation (`feat/room-creation`)
**Checklist:**
- [ ] `rooms` table + migration (up/down)
- [ ] `POST /rooms` — generates unique code + host token
- [ ] `GET /rooms/:code`
- [ ] Room-creation rate limiting (Section 4.2)
**Testing criteria:** creating a room via curl/Postman returns a code + host token; fetching by code returns the room; hitting the rate limit returns a clear 429

### Phase 2 — Socket Transport (`feat/socket-transport`)
**Checklist:**
- [ ] Socket.io wired into the Express server
- [ ] `room:join` handler joins the socket to a Socket.io room keyed by code
- [ ] Redis-backed participant presence set, with heartbeat/disconnect cleanup
- [ ] `room:state` emitted on join
- [ ] `room:not_found` emitted for invalid codes (Section 4.3)
**Testing criteria:** two browser tabs joined to the same code both see a live participant count that updates on join/leave; joining an invalid code shows an explicit error, not a hang

### Phase 3 — Live Voting (`feat/live-voting`)
**Checklist:**
- [ ] `polls` + `votes` tables + migrations
- [ ] `poll:publish` — validates `hostToken`, persists poll, broadcasts `poll:opened`
- [ ] `vote:cast` — validates poll is open + option is valid, persists vote respecting the unique constraint, recomputes tallies, broadcasts `poll:results`
- [ ] `poll:close` — validates `hostToken`, marks closed, broadcasts `poll:closed` with final tallies
- [ ] Double-vote and race-condition handling verified (Section 4.3)
**Testing criteria:** host publishes a poll in one tab; votes cast in two other tabs update a live bar chart in all three tabs; attempting a second vote from the same participant is rejected without an error state; killing and restarting the server preserves poll/vote history

**→ Tag `v0.1.0` here — core voting loop complete.**

### Phase 4 — Redis Pub/Sub Broadcast (`feat/redis-pubsub`)
**Checklist:**
- [ ] Replace direct `io.to(room).emit(...)` calls with publish-to-`room:{code}:events` → subscriber rebroadcasts to local sockets
- [ ] Soft-fail handling if Redis is unreachable (Section 4.3)
**Testing criteria:** end-to-end behavior is identical to Phase 3, but pub/sub messages are observable in logs — this is the change that would let a second server instance join later without further rework

### Phase 5 — Minimal Frontend (`feat/minimal-frontend`)
**Checklist:**
- [ ] Host view: create room, publish poll, watch live results, close poll
- [ ] Participant view: join by code, see current poll, vote, watch live results
- [ ] Clear error states for invalid codes, closed rooms, already-voted
**Testing criteria:** the full host + participant flow is usable from a browser with no API client tool required

**→ Tag `v0.2.0` here — usable end-to-end product.**

### Phase 6 — Polish & Hardening
**Checklist:**
- [ ] Reconnect handling — participant refreshes mid-poll and rejoins with the same `participant_id` from storage
- [ ] Rate limiting on vote casting and poll publish (Section 4.2), if not already fully wired
- [ ] README with setup + local dev instructions
- [ ] Simple deploy (Railway/Render/Fly.io)
**Testing criteria:** refreshing mid-poll doesn't lose the participant's voted state or let them double-vote; a fresh clone of the repo can be running locally by following only the README

### Phase 7 — Q&A / Upvoting (stretch, out of v1 scope — see Section 2)
**Checklist:**
- [ ] `questions` table (free-text submissions per room) + `question_votes` (upvotes)
- [ ] Submit + upvote socket events, sorted-by-votes live view
**Testing criteria:** deferred until Phases 0–6 are stable

---

## 6. Definition of Done (v1)

A host can create a room, publish a multiple-choice poll, and watch votes from multiple connected participants update live — persisted in Postgres, broadcast via Redis pub/sub, over Socket.io — with rate limiting, host-token authorization, and graceful handling of double-votes, disconnects, and invalid room codes, with no manual DB queries required to see it work end-to-end.
