# ThoughtKhoral

ThoughtKhoral is a human-led collaborative workspace where people and
role-specific AI agents deliberate together while humans retain authority over
room context and decisions.

The project is organized as independently versioned repositories. Its current
focus is a technical MVP for governed, real-time rooms and human-controlled
decisions, alongside experimental Codex and Pi agent integrations.
ThoughtKhoral is in active development and welcomes technical evaluation and
feedback. The [project home](https://github.com/thoughtkhoral/thought-khoral)
and [repository map](https://github.com/thoughtkhoral/thought-khoral/blob/main/docs/repository-map.md)
describe the architecture and cross-project boundaries.

<a id="what-the-mvp-demonstrates"></a>

## What can be demonstrated

- **Two people in a governed room.** Join the same room, exchange room-wide or
  targeted messages, and reload to see the history each person can access.
  Use `/decisions` to confirm or edit a decision and show the audit trail for
  deletion.
- **Two people continuing a conversation with Pi.** One person starts with the
  Pi selector and the other addresses `@pi-agent` about an earlier message.
  In the live browser fixture with a self-hosted model, both people saw each
  reply exactly once, including after reload.
- **A shared Codex conversation.** Synthetic UI tests cover continuation and
  starting a fresh agent thread while keeping the room history. A separate
  two-person browser check verified access, delivery rules, and defaults with
  provider access blocked. Live Codex turns remain open.
- **Two people working with the Brief and Reference Agents.** One person
  publishes a room-wide brief and the other asks the Reference Agent for a
  cited summary by brief ID. The Brief Agent can also delegate a summary to
  the Reference Agent. In the packaged room v2 rehearsal, both people saw the
  same ordered events after reload, and targeted messages stayed private.
  [Room v2 rehearsal](https://github.com/thoughtkhoral/thought-khoral-platform/blob/595fd84201a0a17b3097884db346a4406386a516/docs/room-v2-rehearsal-2026-12-08.md)

[Workspace demo summary](https://github.com/thoughtkhoral/thought-khoral/blob/main/README.md#what-can-be-demonstrated) · [Demo walkthroughs](https://github.com/thoughtkhoral/thought-khoral/blob/main/docs/usage-examples.md#multi-human-demo-paths)

<a id="current-state-status-reviewed-2026-11-19"></a>
<a id="current-state-status-reviewed-2026-11-20"></a>

## Current implementation status

Generated 2026-12-08

The governed-room MVP, controlled room v2 profile, and experimental Codex
and Pi integrations are available on their owning repositories' `main`
branches. The workspace guide records the verified source and rehearsal inputs.
[Workspace guide](https://github.com/thoughtkhoral/thought-khoral/blob/main/docs/workspace-status.md) · [Compatibility matrix](https://github.com/thoughtkhoral/thought-khoral/blob/main/docs/compatibility-matrix.md)

| Area | Verified or implemented | Remaining boundary |
| --- | --- | --- |
| Governed-room MVP | Authenticated rooms, ordered events, mention-aware delivery, human `/decisions` and audited deletion. The default deterministic-stack smoke passed at its recorded source inputs. | Local development evidence; no production acceptance. |
| Controlled room v2 | Two Keycloak users verified skill admission, cited summaries, one-hop delegation, targeted-message privacy, ordered replay, and v1 fallback. The merge smoke test also verified the participant drawer at four widths. | Verified with the opt-in, disposable Compose profile. |
| Codex conversation POC | Explicit human targeting, authorized room history, shared continuation and fresh-session controls. A provider-isolated browser retry passed four checks with two fixture humans and zero Codex turns. | Live-turn matrix and aggregate Task 9 review remain open. |
| Pi room text turns | Two Keycloak fixture users completed live turns against a self-hosted model in a local packaged Compose fixture and replayed both persisted replies. | Rehearse Pi and Action Items together with two humans. |
| Native Codex worker | Linux AMD64/ARM64 tests passed on Rust 1.85.0 and 1.93.1: 46 tests per cell. Both package-policy captures passed using the pinned Rust 1.93.1 builder. | Worker/package evidence does not establish live account access or full room-stack acceptance. |
| Contracts | The room v2 release adds skill invocation and agent delegation. Conversation v1.1.0 is published, and the separate Pi room text-turn schema is integrated. | Each agent profile follows its own acceptance track. |
| Memory engine | Incubating room-scoped, in-memory ingestion/provenance proof with fixture extraction and an inactive draft adapter. | No active memory proposer, Codex memory integration, Cognee or durable storage. |
| Specifications and docs | Workspace and component specs identify published artifacts, canonical checkouts and candidates. Link checks cover all eight components. | Verification evidence stays attached to its original source and environment. |

The [retained native worker run](https://github.com/thoughtkhoral/thought-khoral-codex-agent/actions/runs/44604155672)
passed all four native compiler cells and both package/capture jobs. The
[approved native acceptance record](https://github.com/thoughtkhoral/thought-khoral-codex-agent/blob/main/.ai/specs/how/linux-worker-acceptance.md)
retains exact source, lock, proof and artifact identities. The
[published documentation check](https://github.com/thoughtkhoral/.github/actions/runs/46575157936)
passed across all eight components.

<a id="next-verification-milestone"></a>

### Next verification milestones

Codex Task 9 proceeds to the live multi-human matrix, including an intervening
room fact, restart and continuation, a fresh session, settings restoration and
tool and egress checks. The next Pi demo rehearsal pairs it with the Action
Items Agent in one room with two humans.
[Codex acceptance plan](https://github.com/thoughtkhoral/thought-khoral/blob/main/.ai/specs/how/codex-room-conversations-implementation-plan.md) · [Capability roadmap](https://github.com/thoughtkhoral/thought-khoral/blob/main/docs/roadmap.md)

Image publication and production verification remain separate gates. Open
remote-agent admission is deferred. The former `Decision:` prefix
parser is retired; human actions retain authority over active decisions.

## Start with the MVP

If you are evaluating the system for the first time, follow the repositories in
this order:

1. **Run it:** start with the [local MVP platform](https://github.com/thoughtkhoral/thought-khoral-platform).
2. **Use it:** explore the [workspace UI](https://github.com/thoughtkhoral/thought-khoral-workspace-ui).
3. **Trace it:** inspect the [room gateway](https://github.com/thoughtkhoral/thought-khoral-room-gateway), which owns the authenticated event boundary.
4. **Verify it:** read the [contracts](https://github.com/thoughtkhoral/thought-khoral-contracts), the compatibility authority for the room protocol.

The repository READMEs contain setup and verification details. The workspace
demo guide covers room v2, the deterministic agents, Pi, and the planned Pi and Codex
rehearsal. [Demo guide](https://github.com/thoughtkhoral/thought-khoral/blob/main/docs/usage-examples.md#multi-human-demo-paths)

<a id="active-mvp-repositories"></a>
<a id="incubating-work"></a>

## Active component repositories

| Repository | Stage | Owns |
| --- | --- | --- |
| [Platform](https://github.com/thoughtkhoral/thought-khoral-platform) | MVP | Rootless local Compose, development identity, and Kubernetes manifest validation. |
| [Workspace UI](https://github.com/thoughtkhoral/thought-khoral-workspace-ui) | MVP | Browser chat, agent task updates, and human decision controls. |
| [Room Gateway](https://github.com/thoughtkhoral/thought-khoral-room-gateway) | MVP | Authenticated rooms, agent admission, event persistence, and replay. |
| [Contracts](https://github.com/thoughtkhoral/thought-khoral-contracts) | MVP | Versioned schemas, protocol documentation, and compatibility fixtures. |
| [Agent Gateway](https://github.com/thoughtkhoral/thought-khoral-agent-gateway) | Incubating | Reference and Brief Agent dispatch, plus opt-in Codex and Pi mediation. |
| [Codex Agent](https://github.com/thoughtkhoral/thought-khoral-codex-agent) | Incubating | Independent Codex worker for history-aware room turns. The browser fixture passed without model turns. |
| [Pi Agent](https://github.com/thoughtkhoral/thought-khoral-pi-agent) | Incubating | Independent Pi SDK worker, standalone tests, and container build for the opt-in room profile. |
| [Memory Engine](https://github.com/thoughtkhoral/thought-khoral-memory-engine) | Incubating | In-memory room ingestion and provenance. Cognee and durable storage remain deferred. |

## Feedback is welcome

The most useful feedback is concrete: an unclear project boundary, a missing
verification step, a protocol or security concern, an unexpected MVP behavior,
or a high-value next step. Open an issue in the repository that owns the
behavior and include enough context to reproduce or evaluate it. See the
[contribution guide](https://github.com/thoughtkhoral/.github/blob/main/CONTRIBUTING.md)
for the issue-first, specification-driven workflow. Accepted issues become
approved specification updates before implementation and supporting
documentation.
