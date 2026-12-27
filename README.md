# qa-cucumber-playwright-typescript-ci

BDD QA automation portfolio project using Cucumber, Playwright, TypeScript, GitHub Actions, and Jenkins.

The project covers login, products, cart and checkout on [SauceDemo](https://www.saucedemo.com/) with 69 scenarios (79 runs, counting the example tables). It demonstrates Gherkin scenarios, step definitions, Page Object Model, reports, and CI/CD examples.

## Technologies

- TypeScript
- Cucumber.js
- Gherkin
- Playwright
- Page Object Model
- GitHub Actions
- Jenkins Pipeline

## Folder Structure

```text
features/        Gherkin scenarios
src/pages/       Page Objects
src/steps/       step definitions
src/support/     world and hooks
scripts/         page coverage check
.github/         GitHub Actions workflow
Jenkinsfile      Jenkins pipeline example
```

## Test Scenarios

| Feature | Scenarios | What it covers |
| --- | --- | --- |
| Checkout | 19 | Required fields, totals and tax, cancelling, order confirmation |
| Inventory | 20 | Sorting, cart badge, product links and menu |
| Login | 16 | Valid, invalid and locked users, required fields, protected pages, SQL injection and XSS input |
| Cart | 8 | Cart items and state |
| Product detail | 5 | Adding, removing and returning to the products page |
| Special users | 1 | Error user cannot add every product |

## Installation

Install dependencies:

```bash
npm install
```

Install Playwright browsers:

```bash
npx playwright install
```

## Running Tests

Run the Cucumber tests:

```bash
npm test
```

Run the tests and generate the HTML report:

```bash
npm run test:report
```

## Reports

The HTML report is generated at:

```text
reports/cucumber-report.html
```

Open this file in a browser after running `npm run test:report`.

## CI/CD

### GitHub Actions

The workflow in `.github/workflows/tests.yml` runs on pushes and pull requests to `main`. It installs dependencies, installs Playwright browsers, runs the Cucumber tests, and uploads the `reports` folder as an artifact.

### Jenkins

The `Jenkinsfile` provides an example Jenkins pipeline. It checks out the repository, installs dependencies, installs Playwright browsers, runs the test suite, and archives the `reports` folder.
