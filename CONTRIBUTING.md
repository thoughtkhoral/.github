# Contributing to ThoughtKhoral

Thank you for helping improve ThoughtKhoral. The project uses specifications as
durable memory and as the source of truth for implementation and generated
documentation.

**Primary early contribution:** concept buy-in feedback and clearly articulated
ideas—especially the many-human / many-agent conference-room ambition, goals and
decisions, agent roles, and skill patterns. You do **not** need to write code or
edit `.ai/specs` to help. Read
[concept and engagement](https://github.com/thoughtkhoral/thought-khoral/blob/main/docs/concept-and-engagement.md)
first when proposing product direction.

## Start with an issue

Open an issue in the repository that owns the affected behavior. Use the issue
form that best matches the request:

- feature or capability request;
- defect or test failure;
- documentation correction;
- protocol or compatibility change;
- architecture or governance proposal; or
- deployment and operational problem.

For idea and direction feedback, prefer a feature or architecture/governance
issue and state the intended outcome in plain language. Include the user
outcome, affected repository, relevant version or contract, reproduction
details, and acceptance evidence where applicable. Maintainers may move an
issue to the repository with the correct ownership.

## Specification-first flow

1. Maintainers triage the issue and decide whether it is accepted, needs more
   evidence, deferred, or closed.
2. An accepted issue is converted into a maintainer-authored What, How, or
   Decision update.
3. The specification is reviewed and approved before implementation begins.
4. Implementation, tests, and generated documentation reference the issue and
   governing specification.
5. The change is released by the repository that owns the artifact.

Contributors do not need to edit `.ai/specs` directly. Maintainers may invite a
contributor to submit an implementation pull request after the issue and
specification are ready. Pull requests must reference the accepted issue and
governing specification.

## Pull requests

Start a focused topic branch from the current `origin/main` in the owning
repository. Include tests or verification commands and the tested revision.
Explain any compatibility, security, operational, or documentation impact.
Keep credentials, private data, generated CI artifacts and unrelated formatting
out of the PR.

Before merging, the maintainer checks for dependencies on the remote topic
branch. Protect any branch still needed by name from automatic deletion, or
move its dependencies to a durable reference before merging. After merging,
verify the result on `main` and retire the remote topic branch once its
dependencies have cleared. Each checkout owner removes their own clean, unused
worktree and local branch. Record the owner, pinned revision, purpose and
retirement condition for retained branches or worktrees. Keep exact release and
acceptance evidence available through durable refs or verified archives.
[Git workflow and repository maintenance](https://github.com/thoughtkhoral/thought-khoral/blob/main/.ai/specs/how/git-workflow.md)

## Security

Do not report vulnerabilities in a public issue. Follow [SECURITY.md](SECURITY.md)
for private reporting guidance.
