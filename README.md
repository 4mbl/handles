# [handles](https://4mbl.link/gh/handles)

> Command-line tool to check the availability of a username on various platforms.

## Table of Contents

* [Table of Contents](#table-of-contents)
  * [Installation](#installation)
* [Development](#development)
* [Usage](#usage)
* [License](#license)

### Installation

Use pip to install `handles`.

```bash
python3 -m pip install --upgrade handles
```

## Development

```bash
uv sync --locked
uv run --locked pytest tests
uv run --locked ruff format --check .
uv run --locked ruff check . --extend-exclude=tests
uv run --locked mypy src/
uv build
```

## Usage

```python
# check if a username is available on any of the supported platforms
handles --platforms '*' myusername

# check if a username is available on multiple platforms
handles --platforms github,npm myusername

# check if usernames on a file are available on github
handles --platforms github --file usernames.txt
```

## License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for more information.
