# Contributing

Contributions are welcome, and they are greatly appreciated!
Every little bit helps, and credit will always be given.

You can contribute in many ways:

## Types of Contributions

### Report Bugs

Report bugs at <https://github.com/guillp/binapy/issues>.

If you are reporting a bug, please include:

- Your operating system name and version.
- Any details about your local setup that might be helpful in troubleshooting.
- Detailed steps to reproduce the bug.

### Fix Bugs

Look through the GitHub issues for bugs.
Anything tagged with "bug" and "help wanted" is open to whoever wants to implement it.

### Implement Features

Look through the GitHub issues for features.
Anything tagged with "enhancement" and "help wanted" is open to whoever wants to implement it.

### Write Documentation

BinaPy could always use more documentation, whether as part of the official BinaPy docs, in docstrings,
or even on the web in blog posts, articles, and such.

### Submit Feedback

The best way to send feedback is to file an issue at <https://github.com/guillp/binapy/issues>.

If you are proposing a feature:

- Explain in detail how it would work.
- Keep the scope as narrow as possible, to make it easier to implement.
- Remember that this is a volunteer-driven project, and that contributions are welcome :)

## Get Started

Ready to contribute?
Here's how to set up `binapy` for local development.

1. Fork the `binapy` repo on GitHub.
2. Clone your fork locally

```text
    $ git clone git@github.com:your_name_here/binapy.git
```

3. Ensure [uv](https://docs.astral.sh/uv/) is installed.
4. Install dependencies and start your virtualenv:

```text
    $ uv sync
```

5. Create a branch for local development:

```text
    $ git checkout -b name-of-your-bugfix-or-feature
```

Now you can make your changes locally.

6. When you're done making changes, check that your changes pass the tests:

```text
    $ uv run pytest tests/
```

To test against a specific Python version:

```text
    $ uv run --python 3.12 pytest tests/
```

7. Commit your changes and push your branch to GitHub:

```text
    $ git add .
    $ git commit -m "Your detailed description of your changes."
    $ git push origin name-of-your-bugfix-or-feature
```

8. Submit a pull request through the GitHub website.

## Pull Request Guidelines

Before you submit a pull request, check that it meets these guidelines:

1. The pull request should include tests.
2. If the pull request adds functionality, the docs should be updated.
    Put your new functionality into a function with a docstring, and add the feature to the list in README.md.
3. The pull request should work for Python 3.10+.
    Check <https://github.com/guillp/binapy/actions> and make sure that the tests pass
    for all supported Python versions.

## Tips

To run a subset of tests, here only those from `test_binapy`:

```text
    $ uv run pytest tests/test_binapy.py
```

To run linters and formatters:

```text
    $ uv run ruff check binapy tests
    $ uv run ruff format binapy tests
```

## Deploying

Releases are automated with
[python-semantic-release](https://github.com/python-semantic-release/python-semantic-release).
Merge changes into `main` using [Conventional Commits](https://www.conventionalcommits.org/);
the semantic-release workflow runs on every push to `main` and refreshes `AUTHORS.md` from git contributors.

When the commits since the last tag include releasable changes, the workflow also:

1. Bumps `project.version` in `pyproject.toml` and prepends a categorized entry to `HISTORY.md`.
2. Commits the release and pushes a `vX.Y.Z` tag.
3. Triggers the [release workflow](https://github.com/guillp/binapy/actions/workflows/release.yml), which runs CI,
    builds and deploys documentation, creates the GitHub release, and publishes to PyPI.

Use `feat:` for a minor release, `fix:` for a patch release, and a breaking-change marker for a major release.
The workflow can also be started manually from the Actions tab.
