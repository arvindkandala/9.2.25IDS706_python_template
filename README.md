# Python CI Project Template

## Summary
Created a reusable Python project template demonstrating automated testing, linting, formatting, dependency management, and continuous integration with GitHub Actions.

## Implementation
Two sample functions illustrate the development workflow. Pytest checks expected behavior, pytest-cov measures coverage, Black formats code, and Flake8 checks style. The GitHub Actions workflow runs on pushes and pull requests using Python 3.11.

## Repository structure
- `hello.py`: example functions
- `test_hello.py`: unit tests
- `Makefile`: install, test, lint, format, and clean commands
- `requirements.txt`: development dependencies
- `.github/workflows/python.yml`: CI workflow

## Getting started
```bash
python3 -m venv .venv
source .venv/bin/activate
make install
make test
make lint
make format
```

## Technologies
Python, pytest, pytest-cov, Black, Flake8, Make, GitHub Actions.

This is an introductory development template rather than an end-user application.
