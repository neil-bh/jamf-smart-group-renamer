# Contributing

Thank you for helping. This is a small project, and small, well-tested changes are welcome most. You do not need to ask
before fixing a bug or improving the docs; for something larger, open an idea issue or a thread in
[Discussions](https://github.com/neil-bh/jamf-smart-group-renamer/discussions) first, so nobody builds something that cannot be merged. Please read the
[Code of Conduct](CODE_OF_CONDUCT.md). Questions go to [SUPPORT.md](SUPPORT.md).

## Where help is wanted

The open [issues](https://github.com/neil-bh/jamf-smart-group-renamer/issues) track the backlog. The known limits in the README (duplicate names, Blueprints, mobile
device groups, other scopable objects) are the natural next steps.

## Before a pull request

```bash
python3 tests/test_offline.py
```

It needs Python 3.8 or later, no Jamf Pro instance and no credentials, and runs in a second or two.

## Pull requests

- One logical change per pull request, with a test for a change in behaviour. The pull request template has the checklist.
- Add a line under the unreleased heading in `CHANGELOG.md` when behaviour changes.
- Keep it standard library only: no third-party dependencies.
- Commit messages say what and why, in the present tense. LF line endings (`.editorconfig` sets these).

## Licence of contributions

By contributing you agree that your contribution is licensed under the [MIT licence](LICENSE) of this repository. You keep
your copyright.

## Guidelines

- Never commit keys, tokens, a backup file or error log, or a real server name, group name or ID, in code, tests or
  screenshots. Test data is invented.
