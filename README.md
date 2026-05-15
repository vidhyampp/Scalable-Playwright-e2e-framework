# Pytest Python Playwright Framework

This repository contains a Playwright + pytest automation framework built around the Rahul Shetty Academy demo application. It includes UI flows, API-backed test setup, page objects, BDD coverage, and a smaller pytest practice area.

## Repository Layout

- `playwright/` - Main automation suite with Playwright tests, page objects, API helpers, BDD feature files, test data, and generated reports.
- `pytestDir/` - Simple pytest examples and fixtu practice tests.

Inside `playwright/` you will find:

- `conftest.py` - Shared pytest options and browser fixture.
- `test_framework_web_api.py` - Main end-to-end flow that creates an order through the API, logs in through the UI, and verifies the order in history.
- `pageObjects/` - Page object models for login, dashboard, order history, and order details.
- `utils/` - API helper utilities.
- `features/` - BDD feature files.
- `data/` - Test data and credentials.
- `assets/` - Static assets such as CSS for reports or demos.

## Prerequisites

- Python 3.10 or newer
- `pip`
- Playwright browsers installed locally

Recommended packages:

```bash
pip install pytest playwright pytest-bdd pytest-xdist pytest-html
python -m playwright install
```

## Setup

From the repository root, install dependencies in your active virtual environment and make sure VS Code is using that same interpreter.

The Playwright suite expects imports like `pageObjects` and `utils` to resolve from inside the `playwright/` folder, so run the tests from that directory unless you adjust `PYTHONPATH`.

## Running Tests

Run the main end-to-end framework test:

```bash
cd playwright
pytest test_framework_web_api.py --browser_name chrome -m smoke -n 3 --tracing on --html=report.html
```

Run the other Playwright tests individually as needed:

```bash
cd playwright
pytest test_playwrightBasics.py
pytest test_UIValidations_1.py
pytest test_Network1.py
pytest test_Network2.py
pytest test_MoreValidations.py
pytest test_web_api.py
pytest test_pytest-bddTest.py
```

Run the basic pytest examples:

```bash
cd pytestDir
pytest
```

## Custom Options

The main suite defines these custom CLI options in `playwright/conftest.py`:

- `--browser_name` - Browser to launch. Supported values in the fixture are `chrome` and `firefox`.
- `--url_name` - Base application URL.

Example:

```bash
cd playwright
pytest test_framework_web_api.py --browser_name firefox --url_name https://rahulshettyacademy.com/client
```

## Notes

- Tests use live demo application endpoints and are network dependent.
- Credentials are stored in `playwright/data/credentials.json` for test execution.
- The generated HTML report is written to `playwright/report.html` when the reporting flag is used.