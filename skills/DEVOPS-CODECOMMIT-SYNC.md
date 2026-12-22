# CodeCommit Source Sync — Configuration & Runbook

> How to clone / update the `trueapp-*` source repositories from AWS CodeCommit
> into `trueapp-developments/`. The pull scripts read their settings from the
> **Configuration** block in this file.

## Folder layout

```
.  (trueapp-developments/)
├── codecommit-pull.sh     # macOS / Linux pull script
├── codecommit-pull.cmd    # Windows pull script
├── .gitignore             # ignores the cloned trueapp-* repos
└── skills/
    └── DEVOPS-CODECOMMIT-SYNC.md      # this file — configuration + docs
```

## Configuration

The scripts parse THIS file and read:

- the line beginning with `CODECOMMIT_ENDPOINT=` — the base remote URL,
- the line beginning with `CODECOMMIT_BRANCES=` — a space/comma-separated,
  priority-ordered list of branches to check out, and
- every line that is a bare repository name beginning with `trueapp-`.

Edit the values inside the block below. Keep one repository name per line.
Any environment variable of the same name overrides the file value.

```ini
CODECOMMIT_ENDPOINT=ssh://git-codecommit.ap-southeast-1.amazonaws.com/v1/repos/
CODECOMMIT_BRANCES=main,master,develop,developer
REPOSITORY=
trueapp-k8s-manifests
trueapp-cms-api
trueapp-cms-backend
trueapp-cms-payment
trueapp-cms-carwash
trueapp-commonbe-authen
trueapp-commonbe-authproxy
trueapp-commonbe-campaign
trueapp-commonbe-category
trueapp-commonbe-cmpstatistics
trueapp-commonbe-config
trueapp-commonbe-core
trueapp-commonbe-core-scheduler
trueapp-commonbe-cust-segment
trueapp-commonbe-feedback
trueapp-commonbe-fluentd
trueapp-commonbe-framework-core
trueapp-commonbe-gift
trueapp-commonbe-lineoa
trueapp-commonbe-mockup
trueapp-commonbe-nginx
trueapp-commonbe-nontel
trueapp-commonbe-nontelco
trueapp-commonbe-package
trueapp-commonbe-payment
trueapp-commonbe-profile
trueapp-commonbe-profile-management
trueapp-commonbe-promise2pay
trueapp-commonbe-proxy
trueapp-commonbe-querypackage
trueapp-commonbe-report
trueapp-commonbe-reward
trueapp-privilege-scheduler
trueapp-commonbe-shopping
trueapp-commonbe-statistics
trueapp-commonbe-subscriptionpackage
trueapp-commonbe-utility
trueapp-commonbe-waitingroom
trueapp-common-web
trueapp-config
trueapp-webauth
trueapp-web-insufficient
trueapp-web-package
trueapp-web-payment
trueapp-web-privilege
trueapp-lite-web
trueapp-commonbe-lineoa
trueapp-line-redirect-service
trueapp-line-web
trueapp-line-api
trueapp-line-worker
trueapp-line-cms-web
trueapp-line-cms-api
trueapp-line-cms-worker
trueapp-line-biz-open-api
trueapp-line-biz-open-worker
```

## How the endpoint maps to a clone URL

Each repository's remote URL is built as:

```
<CODECOMMIT_ENDPOINT>/<REPOSITORY>
```

A trailing slash on the endpoint is trimmed automatically. With the value
above, `trueapp-commonbe-reward` resolves to:

```
ssh://git-codecommit.ap-southeast-1.amazonaws.com/v1/repos/trueapp-commonbe-reward
```

## What the scripts do

For every repository in the list, the script:

1. **Clones** it (`git clone <endpoint>/<repo> <repo>`) if the local folder
   does not yet contain a `.git` directory, or **fetches** it
   (`git fetch --all --prune`) if it is already a git working copy.
2. **Checks out** the first branch from `CODECOMMIT_BRANCES` that exists in the
   repository — right after the clone, or after the fetch and before the pull.
3. **Fast-forwards** the checked-out branch (`git pull --ff-only`) for existing
   working copies.

`--ff-only` keeps updates safe: if a repo has diverged or has local commits,
the pull is refused rather than creating a merge. Each failure is reported and
the script continues with the remaining repositories, exiting non-zero if any
failed.

### Branch selection (`CODECOMMIT_BRANCES`)

`CODECOMMIT_BRANCES` is a priority-ordered list; the scripts try each branch in
order and check out the **first one that exists** (looking at both local
branches and `origin/*`). With the sample value `develop,developer,main,master`
a repo is put on `develop` when present, else `developer`, else `main`, else
`master`.

- If none of the listed branches exist, the repository stays on whatever branch
  the clone/fetch left (its remote default), and a note is printed.
- Leave the value empty to skip branch switching entirely.
- Separate names with spaces or commas.

## Prerequisites

- **git** on `PATH`.
- Access to AWS CodeCommit in region `ap-southeast-1` for the configured repos.
- Authentication configured for the endpoint scheme you use (see below).

### Authentication

**SSH (matches the default endpoint above)**
- Generate an SSH key and upload the public key to your IAM user; note the
  **SSH key ID** CodeCommit gives you.
- Map the CodeCommit host to that key id in `~/.ssh/config`:

```
Host git-codecommit.*.amazonaws.com
    User APKAEXAMPLESSHKEYID
    IdentityFile ~/.ssh/codecommit_rsa
```

**HTTPS (alternative)**
- Switch the endpoint to
  `https://git-codecommit.ap-southeast-1.amazonaws.com/v1/repos`, then either:
  - use the AWS CLI credential helper —
    `git config --global credential.helper '!aws codecommit credential-helper $@'`
    and `git config --global credential.UseHttpPath true`, or
  - use HTTPS Git credentials generated for your IAM user.

## Usage

Run from inside `trueapp-developments/` (the scripts also `cd` to their own
folder, so they work from anywhere):

**macOS / Linux**
```bash
chmod +x codecommit-pull.sh      # first time only
./codecommit-pull.sh
```

**Windows**
```bat
codecommit-pull.cmd
```

### Environment overrides

Both scripts honour these variables (handy for CI or ad-hoc runs):

| Variable | Purpose | Default |
|----------|---------|---------|
| `CODECOMMIT_ENDPOINT` | Base remote URL; repo name is appended | value in this file |
| `CODECOMMIT_BRANCES` | Priority-ordered branches to check out (space/comma) | value in this file |
| `CODECOMMIT_MD` | Path to this config file | `skills/DEVOPS-CODECOMMIT-SYNC.md` next to the script |

Examples:

```bash
# Pull everything using an HTTPS endpoint for this run only
env CODECOMMIT_ENDPOINT=https://git-codecommit.ap-southeast-1.amazonaws.com/v1/repos ./codecommit-pull.sh
```

```bat
set "CODECOMMIT_ENDPOINT=https://git-codecommit.ap-southeast-1.amazonaws.com/v1/repos"
codecommit-pull.cmd
```

## Notes

- The cloned repositories are ignored by `../.gitignore` (pattern
  `trueapp-*/`), so this parent repository never tracks their contents.
- If any repo was committed here previously, stop tracking it once with:
  `git rm -r --cached trueapp-developments/trueapp-*` then commit.
- To add or remove a repository from the sync, edit the list in the
  **Configuration** block above — no script changes needed.
