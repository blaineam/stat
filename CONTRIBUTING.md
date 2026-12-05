# Contributing to stat

Thanks for being here. stat is the uptime monitor and public status page for my sites, run by Upptime and GitHub Actions. It is mostly configuration and generated data.

Small fixes, bug reports, and good questions are all welcome. You do not need to
ask permission to fix a typo or a clear bug.

## Before you start

- For anything bigger than a small fix (a new feature, a behavior change, a big
  refactor), please **open an issue first** so we can agree on the shape before
  you spend your time.
- Look through existing issues and pull requests in case someone is already on it.
- Be kind. This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- Found a security problem? Please do not open a public issue. Follow
  [SECURITY.md](SECURITY.md) instead.

## Building and testing

There is nothing to compile. The monitor is configured in `.upptimerc.yml`, and the workflows in `.github/workflows` run the checks, build the graphs and publish the status site on a schedule.

Please do not edit the generated files by hand: `README.md` status table, `history/`, `api/`, `graphs/` and the site output are rewritten by the workflows and your changes would be overwritten. Changes to `.upptimerc.yml` or the workflow files are the interesting ones; describe in the pull request how you expect them to behave, since they only really run on GitHub.

## Code style

Keep YAML tidy and consistently indented, and keep comments short. If a change is really about Upptime itself rather than this setup, it probably belongs in the Upptime project.

## Sending a pull request

1. Fork the repository and make a branch from `main`.
2. Keep the change focused. One idea per pull request is much easier to review.
3. Run the checks above and say in the description what you ran.
4. Describe what changed and why, and link the issue if there is one.

I read every pull request. I may ask for changes, and I may sometimes say no to
something that is good but does not fit; I will always tell you why.

## License of your contributions

stat is released under the MIT License in [LICENSE](LICENSE) (the generated data in `history/` is under the Open Database License, as the README says). By opening a pull request you
agree that your contribution is licensed under those same terms. There is no CLA
and no sign-off requirement.

## Reporting bugs

Open an issue and include:

- which page or check is affected
- what you expected, and what you saw instead
- a link to the relevant workflow run, if there is one

The data in `history/` is under a different licence (Open Database License), as noted in the README.

Thank you for helping make stat better.
