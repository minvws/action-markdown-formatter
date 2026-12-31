# Markdown Autoformatter GitHub Action

This GitHub Action automatically formats Markdown files in your repository using
Prettier. It ensures that your Markdown files adhere to a consistent style,
making them easier to read and maintain. Only the Markdown files changed in a
pull request are formatted, and the changes are committed back to the pull
request.

## Installation

### Requirements

- A workflow triggered by the `pull_request` event. For other events the action
  does nothing.
- A GitHub token passed as `github_token` (for example `secrets.GITHUB_TOKEN`),
  with the job permissions `contents: write` and `pull-requests: write`.
- No separate checkout step is needed: the action checks out the pull request
  branch, sets up the newest LTS version of Node.js, and installs the Prettier
  version in its own [`package.json`](./package.json), unless
  [the project's version](#using-the-projects-prettier) is used.

### Install

No installation is needed. Reference the action in a workflow step:

```yaml
uses: minvws/action-markdown-formatter@v1
```

## Configuration

The action has the following inputs:

| Name                   | Required | Default | Description                                                                                       |
| ---------------------- | -------- | ------- | ------------------------------------------------------------------------------------------------- |
| `github_token`         | yes      |         | GitHub token for pushing changes                                                                  |
| `use_project_prettier` | no       | `false` | Use the Prettier version in the project's `package-lock.json` instead of the one this action pins |

You can customize the default behavior of the action by providing a prettier
configuration file (e.g., `.prettierrc`, `.prettierrc.json`, etc.) in the root
of your repository. For more information on Prettier configuration options,
please refer to the
[Prettier documentation](https://prettier.io/docs/configuration).

### Using the project's Prettier

Different versions of Prettier can format the same file differently. When an
editor uses another version than this action, the two keep undoing each other's
changes. To prevent that, add `prettier` to the `devDependencies` of your
project, commit the `package-lock.json`, and let the action use that version:

```yaml
- uses: minvws/action-markdown-formatter@v1
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    use_project_prettier: true
```

The `package.json` and `package-lock.json` have to be in the root of the
repository. The action installs the dependencies with `npm ci --ignore-scripts`.

## Usage

To use the action, add it to a workflow in your repository, that triggers on
pull requests affecting Markdown files. Below is an example workflow
configuration:

```yaml
name: Format Markdown
on:
  pull_request:
    paths:
      - "**/*.md"

jobs:
  format-markdown:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: minvws/action-markdown-formatter@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
```

This workflow will run the action whenever a pull request is opened or updated
that includes changes to Markdown files. The action will format the files and
commit the changes back to the pull request. Note that it will commit each
individual file separately, which may result in multiple commits if multiple
files are changed. The commits are made through the GitHub REST API, so they are
signed automatically.

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/action-markdown-formatter).
For non-trivial changes, we recommend opening an issue first so we can discuss your planned changes.
This increases the chance that your pull request will be accepted.

Git commits must be signed. Please check the
[Signing commits documentation on GitHub](https://docs.github.com/en/github/authenticating-to-github/signing-commits).

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
