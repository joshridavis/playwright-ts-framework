# Playwright TypeScript Automation Framework

An automated testing framework built with **Playwright** and **TypeScript**, covering both End-to-End UI tests (SauceDemo) and API integration tests (BookStore API).

---

## 🚀 Features
- **UI Testing**: Comprehensive smoke and sanity tests for shopping cart and inventory modules using Page Object Model (POM).
- **API Testing**: Automated validation of the BookStore API endpoints and error payloads.
- **Global Authentication Setup**: Automated login flow that saves storage state to avoid redundant logins.
- **Custom Utilities**: Reusable helper functions for API requests and assertions (`utils/`).
- **Robust Reporting**: HTML report generation and trace capturing on the first retry of a failing test (`trace: 'on-first-retry'`).
- **CI/CD Integration**: Fully automated pipeline configured via GitHub Actions.

---

## 📁 Project Structure

```text
playwright-ts-framework/
├── .github/workflows/        # GitHub Actions CI pipeline configuration
├── fixtures/                 # Custom Playwright test fixtures
├── pages/                    # Page Object Model (POM) classes
├── tests/                    
│   ├── api/                  # API test specs (e.g., books.spec.ts)
│   └── ui/                   # UI test specs (cart & inventory smoke/sanity)
├── utils/                    # Reusable helper functions and custom assertions
├── playwright.config.ts      # Playwright test runner configuration
└── .env.example              # Template for environment variables
```

---

## 🛠️ Prerequisites & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/joshridavis/playwright-ts-framework.git
   cd playwright-ts-framework
   ```

2. **Install dependencies:**
   ```bash
   npm ci
   ```

3. **Install Playwright browsers:**
   ```bash
   npx playwright install --with-deps
   ```

---

## ⚙️ Environment Configuration

Create a `.env` file in the root directory (matching `.env.example`) and configure your environment variables:

```env
BASE_URL=https://www.saucedemo.com
API_BASE_URL=https://demoqa.com
SAUCE_USERNAME=standard_user
SAUCE_PASSWORD={copy-paste the password from https://www.saucedemo.com/}
```

*(Note: When running tests via GitHub Actions, add these exact keys as **Repository Secrets** in your GitHub repository settings under Settings > Secrets and variables > Actions).*

---

## 🏃‍♂️ How to Use This Repo (Running Tests)

* **Run all tests (UI & API):**
  ```bash
  npx playwright test
  ```

* **Run UI tests only:**
  ```bash
  npx playwright test tests/ui
  ```

* **Run API tests only:**
  ```bash
  npx playwright test tests/api
  ```

* **Run tests with UI Mode (Interactive):**
  ```bash
  npx playwright test --ui
  ```

---

## 📊 Viewing Reports & Traces

After test execution, an HTML report is automatically generated. To view the report and inspect failure traces:

```bash
npx playwright show-report
```

---

## 🧭 Design decisions

1. **Locators: test IDs first, role and label second, CSS never.** SauceDemo ships `data-test` attributes, so one config line (`testIdAttribute: 'data-test'`) lets every page object use `getByTestId`. Test IDs are owned by the app for testing, so they don't break when styling or layout changes.

2. **Zero fixed waits.** There is no `waitForTimeout` anywhere. Web-first assertions such as `expect(locator).toBeVisible()` retry until the condition holds or the timeout runs out, so tests wait exactly as long as the app needs.

3. **Retries are a signal, not a fix.** 2 retries in CI, 0 locally (`retries: process.env.CI ? 2 : 0`). A test that passes on retry is reported as flaky in the HTML report, and it gets looked at instead of ignored.

4. **Trace on first retry.** `trace: 'on-first-retry'` records a full trace (DOM snapshots, network, console) when a test fails and is retried in CI, without paying for traces on every green run.

5. **Log in once.** A `setup` project (`tests/auth.setup.ts`) logs in through the UI once and saves the storage state. The `ui` project depends on it and starts every test already logged in, so tests don't repeat a login flow they aren't testing.

6. **API and UI tests in one suite and one report.** `ui` and `api` are separate Playwright projects in the same config, each with its own `baseURL`, and one `npx playwright test` run produces a single HTML report for both.

7. **CI on every push.** GitHub Actions runs the full suite on every push and pull request to `main` and uploads the HTML report and traces as an artifact. A suite that only runs on one machine doesn't count.
