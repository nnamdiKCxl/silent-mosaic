# silent-mosaic

![CI](https://img.shields.io/github/actions/workflow/status/nnamdiKCxl/silent-mosaic/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/nnamdiKCxl/silent-mosaic?color=blue) ![Version](https://img.shields.io/badge/version-2.9.0-green)

A fast, type-annotated CLI utility built with Click and Rich. silent-mosaic automates repetitive text-processing workflows -- read a file, apply transformations (trim, uppercase, enumerate lines), and write results. Configurable via YAML config files with a plugin-ready architecture.

## Features

- Cross-platform: tested on Linux, macOS, and Windows
- Stdin support for piping: `cat data.txt | silent-mosaic --output -`
- Rich terminal output with colored, structured formatting and progress indicators
- Line-by-line text processing with configurable trim, uppercase, and line numbering
- Pytest test suite with coverage for core processing logic
- YAML configuration file support for reusable processing pipelines
- Full type annotations with mypy/pyright compatibility

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install silent-mosaic
# or
pipx install silent-mosaic
# or from source
git clone https://github.com/nnamdiKCxl/silent-mosaic.git
cd silent-mosaic && pip install -e .
```

## Usage

```bash
# Process a file with default settings
silent-mosaic --input data.txt --output result.txt

# Use a YAML config file and verbose logging
silent-mosaic --config config.yaml --verbose

# Pipe from stdin
cat data.txt | silent-mosaic --output -

# Show help and version
silent-mosaic --help
silent-mosaic --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
silent-mosaic/
├── src/silent_mosaic/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 omar li.
