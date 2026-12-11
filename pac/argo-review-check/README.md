# Argo CD review app check

Waits until Argo CD reports a PR's review app as synced and healthy at the PR head
commit. The report is the `argocd/review` commit status that Argo CD Notifications
posts for Applications annotated as review apps. The action only reads commit
statuses: it needs no Argo CD credentials.

PRs without the `review` label pass right away, so the job can be a required check.

```yaml
name: Review app
on:
  pull_request:
    types: [opened, synchronize, reopened, labeled, unlabeled]
permissions:
  statuses: read
concurrency:
  group: review-app-${{ github.event.pull_request.number }}
  cancel-in-progress: true
jobs:
  review-app:
    name: Review app synced
    runs-on: ubuntu-latest
    steps:
      - uses: powerhome/github-actions-workflows/pac/argo-review-check@main
```

Then make "Review app synced" a required status check in the branch protection rule.

| Input | Default | |
|---|---|---|
| `label` | `review` | PR label that creates a review app |
| `context` | `argocd/review` | Commit status to wait for |
| `timeout-minutes` | `30` | Fail if the review app is not up by then |
| `failure-grace-minutes` | `10` | Fail once the status has stayed `failure` this long |
