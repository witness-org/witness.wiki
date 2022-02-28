This document states guidelines and conventions in the project that are related to the development workflow.

# Branching Model
- `main` is the source of truth for releases (see [Releases](#releases))
- `develop` is the base branch for active development
- feature branches are forked off of and merged back into `develop`
  - naming: issue number followed by the lowercased title of the respective issue, words are separated by hyphens, e.g. `4-basic-repository-setup` for a ticket with number four and title "Basic Repository Setup"

# Git Usage
- when starting work on a new feature or bugfix, create a new branch via the GitLab UI from the issue view (thereby, the naming convention explained in [Branching Model](#branching-model) is satisfied) from `develop`
- if `develop` receives updates while working on this feature, the feature branch is rebased on the new tip of `develop` (as opposed to merging)
- when merging a branch, every commit message should be prefixed with the issue number, e.g. `4: Add Gitlab CI pipeline for server and client projects`
  - this is important such that there is no need to search the repository when obtaining provenance of a line of code and associating it with a ticket using `git blame`
  - hence, messages of commits to be merged should be phrased such that reading the message with no more context than current project, file name and content (e.g. when using `git blame` from an IDE) one gets a solid idea of what the inspected change accomplished (and why)

# Merge Requests
- "Draft Merge Requests" should only be employed in case someone wants to gather comments from another team member even before the work is done, i.e. when a substantial amount of work is already
  - => do not open Draft MRs as soon as work on the feature or bugfix starts
- Merge Requests are merged via GitLab for uniform modalities (no fast forward, merge commit message)
- the remote source branch is deleted upon merging (tick the checkbox)
  - it is also encouraged, but in no way required, to delete the local source branch
  - if the odd case arises that the local branch is needed after merging, one can always re-create it
- the changeset of a MR should be split into "related chunks", if possible
  - ideally, this happens after approval of the MR and in coordination of the feature/bugfix developer and reviewer
  - each commit should represent a "logical unit" that constitutes a "mental subtask" of the issue to be merged
    - if possible, each file touched during a MR is modified in only one commit (makes reading the diff history easier)
    - it is not always possible break everything down such that each file is touched only once without making the meaning of a commit message too broad, especially for small features - in such cases, developer and reviewer have to come to an agreement
    - the GIF below shows a way to condense a merge-ready branch of multiple commits into fewer, better structured commits using `git reset --mixed`

<details>
<summary><i>Click to expand/collapse GIF</i></summary>

![restructure-branch](https://user-images.githubusercontent.com/40166342/155992717-448476f8-0581-42e2-9867-489b84ec1476.gif)


</details>

- try to avoid rebasing or force-pushing (or any other activity that modifies the hashes of the commits) of commits to be reviewed _during_ the review phase because that hinders GitLab from tracking changes in between review cycles, making it more difficult for the reviewers
- reply to review suggestions that have already been suggested with respective commit hash
  - these commits have a message `<IssueNumber>: Review: <Description>` (e.g. `33: Review: Change label`)
  - `<Description>` should make it possible for the reviewer to associate the commit with their corresponding comment
  - one review commit per "suggestion chunk" (sometimes multiple review comments equate to one suggestion)
  - these "review commits" are **temporary**, i.e. they will be rebased into fitting commits before merging the feature branch
    - Exception: If the rebase process would be too cumbersome, then a **single** review commit is acceptable. However, we should strive for this situation to occur only rarely.

# Releases
- changes since last release are incorporated by merging `develop` into `main`
- the release itself is represented by tagging the new commit on the `main` branch
- we use git _annotated tags_ (as opposed to _lightweight tags_)
  - name: `vMajor.Minor.Hotfix`, e.g. `v3.1.2`
  - message: equal to tag name

# Deployment
- TBD
- probably warrants an own Wiki page
