# InboxTrue CLI

[![PyPI](https://img.shields.io/pypi/v/inboxtrue)](https://pypi.org/project/inboxtrue/)
[![Python versions](https://img.shields.io/pypi/pyversions/inboxtrue)](https://pypi.org/project/inboxtrue/)
[![License: MIT](https://img.shields.io/pypi/l/inboxtrue)](https://github.com/inboxtrue/inboxtrue/blob/master/LICENSE)

Validate email addresses from your terminal with the
[InboxTrue](https://inboxtrue.com) email validation API.

```sh
pipx install inboxtrue
inboxtrue login
inboxtrue validate alice@example.com
```

## Contents

- [Installation](#installation)
- [Authentication](#authentication)
- [Validating addresses](#validating-addresses)
- [Configuration](#configuration)
- [Development](#development)
- [License](#license)

## Installation

The CLI is published on [PyPI](https://pypi.org/project/inboxtrue/) and requires
Python 3.10 or newer. The recommended way to install it is with
[pipx](https://pipx.pypa.io/):

```sh
pipx install inboxtrue
```

Or install it into a virtual environment with pip:

```sh
python -m pip install inboxtrue
```

Both `inboxtrue` and `python -m inboxtrue` run the CLI. To upgrade later, run
`pipx upgrade inboxtrue` or `python -m pip install --upgrade inboxtrue`.

## Authentication

| Situation                          | Command                        |
| ---------------------------------- | ------------------------------ |
| Browser on the same machine        | `inboxtrue login`              |
| Print the login URL, don't open it | `inboxtrue login --no-browser` |
| Docker, SSH, or a headless host    | `inboxtrue login --code`       |
| Scripts and CI                     | set `INBOXTRUE_API_KEY`        |

With `--code`, approve the login in a browser on any device, then paste the
one-time code it displays back into the terminal.

`INBOXTRUE_API_KEY` takes precedence over the saved browser session.

`inboxtrue logout` forgets the local tokens. To revoke the session on the
server, use **Connected apps** on the dashboard's `/keys` page.

## Validating addresses

```sh
inboxtrue validate alice@example.com bob@example.com   # one or more addresses
inboxtrue validate --timeout 90 alice@example.com      # wait longer per address
inboxtrue validate - < emails.txt                      # read from a file
inboxtrue credits                                      # check your balance
```

Input files contain one address per line; blank lines and lines starting with
`#` are ignored. With no address arguments, `validate` reads standard input.

`--timeout` controls how long to wait for each mail server, from 1 to 90
seconds. The default is 60 seconds.

### Output formats

Output is a table in a terminal and newline-delimited JSON when piped. Pick one
explicitly with `--format`:

```sh
inboxtrue validate --format json alice@example.com
inboxtrue credits --format table
```

### Billing

- Each checked address costs **one paid credit**.
- Malformed addresses and checks that error out are **free**.
- Once paid credits run out, validations are free under a much lower rate limit.

## Configuration

```sh
inboxtrue config get api_url
inboxtrue config set api_url https://api.inboxtrue.com
inboxtrue --version
inboxtrue --help
```

The default API URL is `https://api.inboxtrue.com`. `config get` shows the
saved setting, which is empty until set.

### Environment variables

| Variable            | Purpose                                                    |
| ------------------- | ---------------------------------------------------------- |
| `INBOXTRUE_API_KEY` | API key to use instead of the saved browser session        |
| `INBOXTRUE_API_URL` | API URL to use instead of the saved `api_url` setting      |
| `XDG_CONFIG_HOME`   | Base directory for settings and credentials (see below)    |

### Where files are stored

Settings and credentials live in `$XDG_CONFIG_HOME/inboxtrue`, or
`~/.config/inboxtrue` when that variable is unset. Sessions are stored
separately for each API URL.

On POSIX, these files are readable only by the current user. On Windows,
credential privacy depends on the config directory's ACL.

## Development

```sh
python -m venv .venv
. .venv/bin/activate              # PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -e '.[dev]'
python -m pytest
```

To build and check the distribution:

```sh
python -m build
python -m twine check --strict dist/*
```

CI tests the installed package on Linux, macOS, and Windows, and checks the
wheel built from the source distribution. Publishing to PyPI is a separate
manual step.

## License

[MIT](https://github.com/inboxtrue/inboxtrue/blob/master/LICENSE)
