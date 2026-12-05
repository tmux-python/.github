# AGENTS.md

Rules for this repository: the community health files of the
[tmux-python](https://github.com/tmux-python) organization. GitHub applies a
file here to every repository in the organization that has none of its own, so
one change here changes all of those repositories.

Follow the conventions already in the tree, and keep a change scoped to what
was asked for.

## What is here

Organization defaults that GitHub reads, and the policies they link to:

| Path | What it is |
| --- | --- |
| [profile/README.md](profile/README.md) | The public profile rendered on [github.com/tmux-python](https://github.com/tmux-python) |
| [assets/](assets/) | Canonical `logo.svg` and `logo.png` used by `profile/README.md` |
| [CONTRIBUTING.md](CONTRIBUTING.md) | The contributor workflow and verification expectations of every repository without its own |
| [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md) | The pull request template of every repository without its own |
| [AI_POLICY.md](AI_POLICY.md) | How the libtmux and tmux-python projects treat AI tools, which the template links |
| [WRITING.md](WRITING.md) | Shared writing, CommonMark, README shape, comment, and commit conventions |
| [REVIEW.md](REVIEW.md) | Review rules for changes to this `.github` repository |
| [README.md](README.md) | What the repository is for |

## Which policy applies

- Code and design review for changes in this repository:
  [REVIEW.md](REVIEW.md)
- Contributor expectations across repositories without a local guide:
  [CONTRIBUTING.md](CONTRIBUTING.md)
- Documentation, user-facing text, comments, and commit messages:
  [WRITING.md](WRITING.md)
- Use of AI tools, issues, and pull requests from contributors:
  [AI_POLICY.md](AI_POLICY.md)

Each file is the single home for its subject.

## Change discipline

- Make the smallest coherent change that solves the verified problem.
- Check which repositories a change reaches before making it: a repository
  with its own copy of a file ignores the default here.
- Keep a rule that only one repository needs in that repository.
- Use absolute links in any file GitHub shows in another repository, such as a
  template. A relative link there resolves against that repository.
- Check that every link answers and every anchor exists before committing.
- Keep the files this repository shares with
  [libtmux/.github](https://github.com/libtmux/.github) identical, and change
  them in both repositories together.

## References

- [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [libtmux.org](https://libtmux.org/), the documentation of every port
- [libtmux](https://libtmux.git-pull.com/) and
  [tmuxp](https://tmuxp.git-pull.com/), the Python projects here
