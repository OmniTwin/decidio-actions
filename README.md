# Decidio deploy approvals

A deploy waits until a teammate approves it in Slack, Microsoft Teams, the [Decidio](https://decidioai.com) phone app or on the
web. Then Decidio starts the deploy, and the deploy proves the approval (once, for this commit and environment) before anything
runs. A High-risk deploy is approved in Decidio only, never with a button in Slack or Teams.

No secret is stored in your repository: the action uses the job's own GitHub OIDC token (`permissions: id-token: write`).

## Before you start

You need a Decidio account, from https://decidioai.com. Also listed as DecidioAI in the App Store and Google Play. Decidio isn't
available in the EU, the UK or mainland China.

In Decidio, open **Connect → GitHub approvals** (https://app.decidioai.com/connect/github) and follow the four steps: install the
Decidio GitHub App, link your GitHub account, choose the repository, and add the two workflow files below. The page fills them
in for you.

## The two workflows

`.github/workflows/decidio-request.yml` asks for approval on each push. It can only ask. Adding the two workflow files never creates a
deploy request: Decidio answers that push Connected. A push that changes only this file asks for nothing. After your first deploy, a
change to the deploy workflow asks for its own approval, as High - so the ask file ignores only itself.

```yaml
name: Ask Decidio to deploy
on:
  push:
    branches: [main]
    paths-ignore:
      - .github/workflows/decidio-request.yml
  workflow_dispatch:
permissions:
  id-token: write
  contents: read
jobs:
  ask:
    runs-on: ubuntu-latest
    steps:
      - uses: OmniTwin/decidio-actions@<full commit sha> # v1.4.1
        with:
          step: request
          environment: production
```

`.github/workflows/deploy.yml` runs only when Decidio starts it, after the approval. Its first step proves the approval.

```yaml
name: Deploy
run-name: ${{ inputs.title || format('Decidio {0}', inputs.decidio) }}
on:
  workflow_dispatch:
    inputs:
      decidio:
        description: Set by Decidio
        required: true
      title:
        description: Set by Decidio (the run's name - its record, environment and commit)
        required: false
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - id: decidio
        uses: OmniTwin/decidio-actions@<full commit sha> # v1.4.1
        with:
          step: verify
          decision: ${{ inputs.decidio }}
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
        with:
          ref: ${{ steps.decidio.outputs.sha }}
      - name: Deploy
        run: ./deploy.sh   # your deploy command
```

Then, in the repository's **Settings → Actions**, allow only the Decidio app to run the deploy workflow, so nobody can start a
deploy by hand.

## Check the connection

Once both files are in, click **Check the connection** on Decidio's setup page, or run *Ask Decidio to deploy* from the
repository's **Actions** tab. A run started that way (`workflow_dispatch`) is a connection check: Decidio confirms the
repository, the job's identity and the environment, and the job says **Connected**. It asks for nothing and creates no deploy record.
Your next push asks a teammate to approve its deploy.

## What the request sends

The request sends the environment, and for a push, the files it changed: each file's name and its added and removed line
counts, never the code. GitHub only shows a push's files to apps that can read code, and the Decidio app can't, so the request
step reads them with this job's own token (the `contents: read` above). That token is used only to call GitHub and is never sent
to Decidio. Approvers see the list labelled as your workflow's report. It can raise the risk level (a migration it lists makes
the deploy High) but never lower it. If the token can't read the push, the request goes ahead without the list.

Each request and verify also says which version of this action sent it, so Decidio's setup page can tell you when a newer one is
available and which file to update.

## What it writes on GitHub

The ask run's summary says where the approval is waiting, with a link to the record in Decidio. The deploy run's summary says who
approved it, when, and the commit, environment and risk. Both end with a line naming Decidio.

## Pin it to a commit

The verify step guards your production deploy, so pin it to a full commit, never a tag. Replace `<full commit sha>` above
with the release's commit from this repository's Releases page; Decidio's setup page and `npx @decidio/sdk github init` write
the current one for you. There is no `v1` tag to follow on purpose. Let Dependabot propose the bumps.

## Inputs

| Input | Step | Meaning |
|---|---|---|
| `step` | both | `request` (ask for approval) or `verify` (prove it, first step of the deploy job) |
| `environment` | request | The environment to ask for, one the repository was set up with in Decidio |
| `justification` | request | One line on what changed: needed to ask again after a teammate refused this commit |
| `decision` | verify | The workflow's `decidio` input, set by Decidio when it starts the run |
| `api-url` | both | Decidio's API address (default `https://mcp.decidioai.com`) |

## Outputs

| Output | Step | Meaning |
|---|---|---|
| `decision` | request | `route` (a teammate approves next), `proceed` (no approval needed; Decidio starts the deploy), or `connected` (a connection check: nothing was asked) |
| `decision-id`, `url` | request | The request in Decidio |
| `sha` | verify | The approved commit: check out and deploy exactly this |

## When it fails

- **request** fails when the workspace's policy blocks the deploy, or when a teammate already refused this commit. To ask again,
  add a `justification` saying what changed, or push a new commit.
- **verify** fails, and writes no `sha`, whenever the approval cannot be proved: not approved, already used, another commit or
  environment. The job stops there, so nothing deploys. Do not add `continue-on-error` to it.

## When Decidio can't be reached

A repository admin can still deploy, in GitHub, with nothing to change or undo (v1.4.0 or later in the deploy workflow):

1. In GitHub: **Actions → Deploy → Run workflow**. Pick the branch and, in **decidio**, type `emergency:` and why. Or from a
   terminal: `gh workflow run deploy.yml --ref main -f decidio="emergency: checkout is down, hotfix 4f2c1e"`
2. The verify step tries Decidio, at `https://mcp.decidioai.com` only, three times over a few minutes. If Decidio answers at all,
   the emergency route stays closed: ask for the deploy in Decidio as usual. If it can't be reached, and you started the run and
   are an admin of the repository (the step asks GitHub), the deploy goes ahead. The run is marked "Emergency deploy, not approved
   in Decidio", with your GitHub name.
3. When Decidio is back, it finds the run, emails your workspace owner and asks your executive approver to review it. The evidence
   export lists it as an emergency change, with that review's outcome.

Only a repository admin can use it. A run started by a workflow's own token, another event, a re-run by someone else or a deploy
job with no `environment:` is refused, and so is any `api-url` but Decidio's own. To roll back during an outage, run the deploy the
same way on a branch at the older commit, but only if that commit's deploy workflow already uses v1.4.0 or later; otherwise revert on
`main` and deploy that. On a public repository, the reason you type is visible to anyone, like the run itself.

## License

MIT
