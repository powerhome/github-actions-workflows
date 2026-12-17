# github-actions-workflows

## Workflows 📦

[ruby-gem](ruby-gem.md) 💎

Builds using multiple ruby versions, bundler versions, and Gemfile's

[yarn-package](yarn-package.md) ☕️

Builds using multiple node versions.

[test-plans](test-plans.md) ✅

Generates profile-driven manual QA plans for pull requests.

[project-status](project-status.md) 🗂️

Adds issues and pull requests to an organization project and sets their Status.

[project-iteration-rollover](project-iteration-rollover.md) 🔁

Carries unfinished project items over to the current iteration when an iteration ends.

## Pinning 📌

Call these workflows and actions at a full commit SHA, not at `@main`:

```yml
uses: powerhome/github-actions-workflows/.github/workflows/ruby-gem.yml@<pinned-commit-sha>
```

A SHA cannot move, so your jobs, and the secrets they hold, only run code you have reviewed. Renovate opens a pull request in your repository when there is a newer commit to pin.

## Maintenance 🚧

These packages are maintained by [Power's](https://github.com/powerhome) Heroes for Hire team.

## Contributing 💙

Contributions are welcome! Feel free to [open a ticket](https://github.com/powerhome/github-actions-workflows/issues/new) or a [PR](https://github.com/powerhome/github-actions-workflows/pulls).
