# Skills — Source sync

> **Purpose:** Clone or refresh the source repositories a task names. This workflow repository does not vendor application source, and it does not keep a list of remotes.
>
> **Companions:** `BACKEND-DEVELOPMENT.md` (build in the checkout), `DEVOPS-DEPLOYMENT.md` (ship from it).

## When to Use

- The task needs a repository that is not in the workspace.
- A local checkout exists and the task says to refresh it.

## Contract

1. Use only a remote the user, the task, or the target repository's own docs name. If the remote is unknown, stop and report that. Do not invent a host, an organization, or a repository name.
2. Clone outside this workflow repository unless the user gives a path inside it.
3. Check out the branch the task names. If no branch is named, stop and ask. Do not guess between trunk branches.
4. Record the path, remote, branch, and commit you checked out.
5. Do not commit those checkouts into this workflow repository.
6. Do not write credentials, tokens, or SSH keys into this file, a script in this repo, or a log.

## Definition of Done

- [ ] Each required repository is present at a recorded path and commit, or listed as a blocker.
- [ ] No remote was invented.
- [ ] No credential was written into the workflow repo.
