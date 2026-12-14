# ThoughtKhoral organization defaults

This repository is the GitHub organization control plane for ThoughtKhoral. It
provides the public organization profile and default community-health files for
repositories that do not define a more specific version.

Product architecture, specifications, repository status, and generated
cross-project content belong in the
[ThoughtKhoral project home](https://github.com/thoughtkhoral/thought-khoral),
not here.

## Current project status

The organization profile leads with the conference-room concept, lists all
eight component repositories, summarizes reference demos, and points idea
contributors to issues. The project home owns the
[concept and engagement](https://github.com/thoughtkhoral/thought-khoral/blob/main/docs/concept-and-engagement.md)
orientation and exact source applicability.
[Organization profile](profile/README.md) · [Workspace guide](https://github.com/thoughtkhoral/thought-khoral/blob/main/docs/workspace-status.md)

## Contents

- `profile/README.md` — organization landing page;
- `CONTRIBUTING.md` — issue-first contribution workflow;
- `SECURITY.md` — private vulnerability reporting guidance;
- `SUPPORT.md` — repository routing for support issues;
- `ISSUE_TEMPLATE/` — structured issue intake;
- `labels.yml` — the versioned organization label catalog;
- `PULL_REQUEST_TEMPLATE.md` — issue and specification traceability checks.
- `.github/workflows/documentation-links.yml` — checks maintained Markdown
  links in the organization, project home, and eight component repositories on
  organization changes and a weekly schedule.

Changes to these defaults should reference an issue in the `thought-khoral`
repository and be reviewed as organization-governance documentation.

GitHub labels are repository-local settings. Apply the names in `labels.yml` to
each public repository when enabling the issue forms; the issue forms reference
these names exactly.
