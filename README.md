# playwright-syllabus

# 🎭 Playwright Automation Framework — Complete Syllabus (Basic to Advanced)

A comprehensive, end-to-end reference and learning repository covering **Playwright** with TypeScript/JavaScript, structured from foundational setup to enterprise-level CI/CD, API chaining, and database validation.

---

## 📋 Table of Contents
1. [Module 1: Introduction & Environment Setup](#module-1-introduction--environment-setup)
2. [Module 2: Core Locators & Element Interactions](#module-2-core-locators--element-interactions)
3. [Module 3: Waits, Synchronization & Assertions](#module-3-waits-synchronization--assertions)
4. [Module 4: Handling Complex Web Elements](#module-4-handling-complex-web-elements)
5. [Module 5: Test Runner Architecture & Configuration](#module-5-test-runner-architecture--configuration)
6. [Module 6: Page Object Model (POM) & Design Patterns](#module-6-page-object-model-pom--design-patterns)
7. [Module 7: Data-Driven Testing (DDT)](#module-7-data-driven-testing-ddt)
8. [Module 8: API Testing & Request Chaining](#module-8-api-testing--request-chaining)
9. [Module 9: Network Interception & Mocking](#module-9-network-interception--mocking)
10. [Module 10: Authentication & Session Management](#module-10-authentication--session-management)
11. [Module 11: Visual, Accessibility & Performance Testing](#module-11-visual-accessibility--performance-testing)
12. [Module 12: Database Testing Integration](#module-12-database-testing-integration)
13. [Module 13: Debugging, Reporting & Trace Viewer](#module-13-debugging-reporting--trace-viewer)
14. [Module 14: CI/CD & Containerization](#module-14-cicd--containerization)

---

## Module 1: Introduction & Environment Setup
- **Architecture Overview:** How Playwright communicates directly via WebSocket/CDP (Chrome DevTools Protocol) without a middleman driver.
- **Playwright vs. Selenium vs. Cypress:** Execution speed, auto-waiting, multi-browser/multi-tab support, and language bindings.
- **Installation & Initialization:**
  - Setting up Node.js, npm, and TypeScript (`tsconfig.json`).
  - Initializing a project (`npm init playwright@latest`).
  - Installing browser binaries (`npx playwright install`).
- **Project Folder Structure:** Understanding `tests/`, `tests-examples/`, `playwright.config.ts`, and `package.json`.
- **CLI Commands:**
  - Running all tests: `npx playwright test`
  - Running in headed mode: `npx playwright test --headed`
  - Running a specific file/line: `npx playwright test login.spec.ts:15`
  - Targeting specific browsers: `--project=chromium`, `--project=firefox`, `--project=webkit`

---

## Module 2: Core Locators & Element Interactions
- **Built-in User-Facing Locators (Recommended):**
  - `page.getByRole()` (ARIA roles, accessible names)
  - `page.getByText()` (exact and substring matching)
  - `page.getByLabel()` (form inputs)
  - `page.getByPlaceholder()`
  - `page.getByAltText()` (images)
  - `page.getByTitle()`
  - `page.getByTestId()` (`data-testid` attributes)
- **CSS & XPath Selectors:**
  - Chaining and filtering locators (`locator.filter()`, `hasText`, `has`).
  -Nth-element selection (`.first()`, `.last()`, `.nth(index)`).
- **Basic User Actions:**
  - Text input: `fill()`, `pressSequentially()`, `clear()`.
  - Clicking: `click()`, `dblclick()`, right-click (`button: 'right'`), force click (`force: true`).
  - Keyboard actions: `keyboard.press()`, `keyboard.type()`, modifier keys (`Shift`, `Control`).
  - Mouse actions: `hover()`, `mouse.move()`, `mouse.wheel()`.

---

## Module 3: Waits, Synchronization & Assertions
- **Auto-Waiting Mechanism:** Actionability checks (visible, stable, receives events, enabled, editable).
- **Explicit Waits:**
  - `locator.waitFor({ state: 'visible' | 'hidden' | 'attached' | 'detached' })`
  - `page.waitForURL()`, `page.waitForLoadState('networkidle' | 'domcontentloaded')`
  - `page.waitForSelector()` and `page.waitForTimeout()` (anti-pattern awareness).
- **Web-First Auto-Retrying Assertions (`expect`):**
  - Element state: `toBeVisible()`, `toBeHidden()`, `toBeEnabled()`, `toBeDisabled()`, `toBeChecked()`.
  - Text & Attributes: `toHaveText()`, `toContainText()`, `toHaveValue()`, `toHaveAttribute()`, `toHaveClass()`, `toHaveCSS()`.
  - Count & Page: `toHaveCount()`, `toHaveURL()`, `toHaveTitle()`.
- **Soft Assertions & Custom Polling:**
  - `expect.soft()` (continue test execution after failure).
  - `expect.poll()` and `expect().toPass()` for custom retry loops.
  - Configuring global `expect` timeout vs. action timeout.

---

## Module 4: Handling Complex Web Elements
- **Dropdowns & Auto-Suggest:**
  - Static `<select>` tags (`selectOption()` by value, label, or index).
  - Custom/Bootstrap/React dropdowns and dynamic search auto-suggestions.
- **Checkboxes & Radio Buttons:** `check()`, `uncheck()`, `setChecked()`.
- **Alerts, Dialogs & Popups:**
  - Listening to `page.on('dialog')` for `alert`, `confirm`, `prompt`, and `beforeunload`.
- **Frames & iFrames:**
  - `page.frameLocator()` and nested iFrames.
- **Multiple Tabs & Browser Windows:**
  - Handling `context.waitForEvent('page')` and switching between `BrowserContext` pages.
- **Web Tables & Pagination:**
  - Iterating through dynamic rows (`<tr>`) and columns (`<td>`), extracting cell data, and handling paginated grids.
- **File Uploads & Downloads:**
  - Single/multiple file upload via `setInputFiles()` and `filechooser` event.
  - Capturing downloads via `page.waitForEvent('download')` and `download.saveAs()`.
- **Drag & Drop and Sliders:** `dragTo()` and bounding-box mouse coordinates.
- **Shadow DOM:** Automatic piercing of open Shadow DOM elements.

---

## Module 5: Test Runner Architecture & Configuration
- **`playwright.config.ts` Deep Dive:**
  - `testDir`, `testMatch`, `testIgnore`, `fullyParallel`, `workers`, `retries`, `timeout`.
  - Configuring `use` block: `baseURL`, `viewport`, `headless`, `screenshot`, `video`, `trace`, `locale`, `timezone`, `geolocation`.
  - Multi-project configuration (Desktop browsers, Mobile emulation viewports).
- **Hooks & Lifecycle:**
  - `test.beforeAll`, `test.beforeEach`, `test.afterEach`, `test.afterAll`.
- **Test Annotations & Grouping:**
  - `test.describe()`, `test.skip()`, `test.only()`, `test.fixme()`, `test.fail()`, `test.slow()`.
  - Tagging tests (`@smoke`, `@regression`) and filtering with `--grep` / `--grep-invert`.
- **Custom Fixtures:**
  - Extending `base.extend()` to inject reusable page objects, test data, or authenticated contexts.

---

## Module 6: Page Object Model (POM) & Design Patterns
- **POM Architecture:** Separating locators and page actions from test assertions.
- **BasePage Implementation:** Reusable wrapper methods for navigation, waits, and common UI components (headers, modals, sidebars).
- **Component Object Model:** Modularizing reusable UI widgets (e.g., DatePickers, Navigation Bars).
- **Fixture-Injected POM:** Eliminating repetitive `new LoginPage(page)` instantiations inside tests.

---

## Module 7: Data-Driven Testing (DDT)
- **JSON & TypeScript Data Files:** Parameterizing tests using `for...of` loops over static datasets.
- **CSV & Excel Integration:** Reading external `.csv` (`csv-parse`) and `.xlsx` (`xlsx` / `exceljs`) spreadsheets dynamically.
- **Environment Management:** Managing `.env` files across `dev`, `qa`, and `prod` environments using `dotenv`.
- **Dynamic Data Generation:** Generating realistic fake data using `@faker-js/faker`.

---

## Module 8: API Testing & Request Chaining
- **`APIRequestContext` (`request` fixture):**
  - Executing `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` requests without launching a browser.
- **Response Validation:**
  - Asserting HTTP status codes, headers, JSON body schema, and response times.
- **End-to-End API Chaining:**
  - Passing tokens/IDs from `POST /login` -> `POST /orders` -> `GET /orders/{id}` -> `DELETE /orders/{id}`.
- **Hybrid UI + API Workflows:**
  - Seeding test data via API before verifying it in the UI, or cleaning up UI-created records via API teardown.

---

## Module 9: Network Interception & Mocking
- **Monitoring Traffic:** Listening to `page.on('request')` and `page.on('response')`.
- **Mocking & Stubbing (`page.route()`):**
  - Returning custom mock JSON responses (`route.fulfill()`).
  - Modifying outgoing request headers or payloads (`route.continue()`).
  - Simulating network failures (`route.abort()`) to test UI error boundaries.
- **HAR Recording & Replay:** Recording network traffic to `.har` files and replaying offline (`page.routeFromHAR()`).

---

## Module 10: Authentication & Session Management
- **Reusing Authenticated State:**
  - Saving cookies and `localStorage` via `context.storageState({ path: 'auth.json' })`.
  - Injecting `storageState` in `playwright.config.ts` to skip repetitive UI logins.
- **Multi-Role Testing:** Managing separate `storageState` files for Admin, Manager, and Standard User roles within the same test suite.
- **API-Based Login:** Authenticating via HTTP request and injecting session tokens directly into browser storage.

---

## Module 11: Visual, Accessibility & Performance Testing
- **Visual Regression Testing:**
  - Pixel-by-pixel screenshot comparison using `await expect(page).toHaveScreenshot()`.
  - Masking dynamic elements (`mask: [locator]`), setting `maxDiffPixels`, and updating baselines (`--update-snapshots`).
- **Accessibility (a11y) Testing:**
  - Automated WCAG compliance scanning using `@axe-core/playwright`.
- **Performance & Lighthouse Metrics:**
  - Measuring Web Vitals, load times, and CDP performance metrics.

---

## Module 12: Database Testing Integration
- **Direct Database Connectivity:**
  - Connecting Node.js/TypeScript tests to relational databases (**MySQL** via `mysql2`, **PostgreSQL** via `pg`, **Oracle** via `oracledb`).
- **End-to-End Data Integrity Validation:**
  - Executing parameterized `SELECT`, `UPDATE`, and `INNER JOIN` queries in test hooks/steps to verify that UI/API transactions persist accurately in the database.

---

## Module 13: Debugging, Reporting & Trace Viewer
- **Debugging Tools:**
  - Playwright Inspector (`PWDEBUG=1` or `--debug` flag) and `await page.pause()`.
  - UI Mode (`npx playwright test --ui`) for time-travel debugging and watch mode.
  - Codegen (`npx playwright codegen <url>`) for recording locators and scripts.
  - VS Code Playwright Extension breakpoints and live locator highlighting.
- **Trace Viewer:**
  - Capturing DOM snapshots, console logs, network waterfall, and action timelines (`trace: 'on-first-retry'`).
  - Viewing traces via `npx playwright show-trace trace.zip`.
- **Reporting:**
  - Built-in reporters: `html`, `list`, `dot`, `json`, `junit`.
  - Third-party integrations: **Allure Report** (`allure-playwright`) with screenshots, video attachments, and step annotations.

---

## Module 14: CI/CD & Containerization
- **Sharding & Parallel Execution:**
  - Splitting test suites across multiple CI machines (`--shard=1/4`, `--shard=2/4`) and merging blob reports (`npx playwright merge-reports`).
- **GitHub Actions Integration:**
  - Configuring `.github/workflows/playwright.yml` to run tests on push/PR and upload HTML/Trace artifacts.
- **Jenkins & GitLab CI Pipelines:**
  - Running headless browser suites in Linux build agents.
- **Docker Execution:**
  - Using official Microsoft Playwright Docker images (`mcr.microsoft.com/playwright`) for consistent cross-environment execution.

---

## 🚀 Quick Start

```bash
# 1. Clone the repository
git clone [https://github.com/your-username/playwright-automation-syllabus.git](https://github.com/your-username/playwright-automation-syllabus.git)

# 2. Install dependencies
npm install

# 3. Install Playwright browsers
npx playwright install

# 4. Run all tests
npx playwright test

# 5. Open HTML test report
npx playwright show-report



```markdown
# 🎭 Playwright Automation Framework — Complete Syllabus (Basic to Advanced)

A comprehensive, end-to-end reference and learning repository covering **Playwright** with TypeScript/JavaScript, structured from foundational setup to enterprise-level CI/CD, API chaining, and database validation.

---

## 📋 Table of Contents
1. [Module 1: Introduction & Environment Setup](#module-1-introduction--environment-setup)
2. [Module 2: Core Locators & Element Interactions](#module-2-core-locators--element-interactions)
3. [Module 3: Waits, Synchronization & Assertions](#module-3-waits-synchronization--assertions)
4. [Module 4: Handling Complex Web Elements](#module-4-handling-complex-web-elements)
5. [Module 5: Test Runner Architecture & Configuration](#module-5-test-runner-architecture--configuration)
6. [Module 6: Page Object Model (POM) & Design Patterns](#module-6-page-object-model-pom--design-patterns)
7. [Module 7: Data-Driven Testing (DDT)](#module-7-data-driven-testing-ddt)
8. [Module 8: API Testing & Request Chaining](#module-8-api-testing--request-chaining)
9. [Module 9: Network Interception & Mocking](#module-9-network-interception--mocking)
10. [Module 10: Authentication & Session Management](#module-10-authentication--session-management)
11. [Module 11: Visual, Accessibility & Performance Testing](#module-11-visual-accessibility--performance-testing)
12. [Module 12: Database Testing Integration](#module-12-database-testing-integration)
13. [Module 13: Debugging, Reporting & Trace Viewer](#module-13-debugging-reporting--trace-viewer)
14. [Module 14: CI/CD & Containerization](#module-14-cicd--containerization)

---

## Module 1: Introduction & Environment Setup
- **Architecture Overview:** How Playwright communicates directly via WebSocket/CDP (Chrome DevTools Protocol) without a middleman driver.
- **Playwright vs. Selenium vs. Cypress:** Execution speed, auto-waiting, multi-browser/multi-tab support, and language bindings.
- **Installation & Initialization:**
  - Setting up Node.js, npm, and TypeScript (`tsconfig.json`).
  - Initializing a project (`npm init playwright@latest`).
  - Installing browser binaries (`npx playwright install`).
- **Project Folder Structure:** Understanding `tests/`, `tests-examples/`, `playwright.config.ts`, and `package.json`.
- **CLI Commands:**
  - Running all tests: `npx playwright test`
  - Running in headed mode: `npx playwright test --headed`
  - Running a specific file/line: `npx playwright test login.spec.ts:15`
  - Targeting specific browsers: `--project=chromium`, `--project=firefox`, `--project=webkit`

---

## Module 2: Core Locators & Element Interactions
- **Built-in User-Facing Locators (Recommended):**
  - `page.getByRole()` (ARIA roles, accessible names)
  - `page.getByText()` (exact and substring matching)
  - `page.getByLabel()` (form inputs)
  - `page.getByPlaceholder()`
  - `page.getByAltText()` (images)
  - `page.getByTitle()`
  - `page.getByTestId()` (`data-testid` attributes)
- **CSS & XPath Selectors:**
  - Chaining and filtering locators (`locator.filter()`, `hasText`, `has`).
  -Nth-element selection (`.first()`, `.last()`, `.nth(index)`).
- **Basic User Actions:**
  - Text input: `fill()`, `pressSequentially()`, `clear()`.
  - Clicking: `click()`, `dblclick()`, right-click (`button: 'right'`), force click (`force: true`).
  - Keyboard actions: `keyboard.press()`, `keyboard.type()`, modifier keys (`Shift`, `Control`).
  - Mouse actions: `hover()`, `mouse.move()`, `mouse.wheel()`.

---

## Module 3: Waits, Synchronization & Assertions
- **Auto-Waiting Mechanism:** Actionability checks (visible, stable, receives events, enabled, editable).
- **Explicit Waits:**
  - `locator.waitFor({ state: 'visible' | 'hidden' | 'attached' | 'detached' })`
  - `page.waitForURL()`, `page.waitForLoadState('networkidle' | 'domcontentloaded')`
  - `page.waitForSelector()` and `page.waitForTimeout()` (anti-pattern awareness).
- **Web-First Auto-Retrying Assertions (`expect`):**
  - Element state: `toBeVisible()`, `toBeHidden()`, `toBeEnabled()`, `toBeDisabled()`, `toBeChecked()`.
  - Text & Attributes: `toHaveText()`, `toContainText()`, `toHaveValue()`, `toHaveAttribute()`, `toHaveClass()`, `toHaveCSS()`.
  - Count & Page: `toHaveCount()`, `toHaveURL()`, `toHaveTitle()`.
- **Soft Assertions & Custom Polling:**
  - `expect.soft()` (continue test execution after failure).
  - `expect.poll()` and `expect().toPass()` for custom retry loops.
  - Configuring global `expect` timeout vs. action timeout.

---

## Module 4: Handling Complex Web Elements
- **Dropdowns & Auto-Suggest:**
  - Static `<select>` tags (`selectOption()` by value, label, or index).
  - Custom/Bootstrap/React dropdowns and dynamic search auto-suggestions.
- **Checkboxes & Radio Buttons:** `check()`, `uncheck()`, `setChecked()`.
- **Alerts, Dialogs & Popups:**
  - Listening to `page.on('dialog')` for `alert`, `confirm`, `prompt`, and `beforeunload`.
- **Frames & iFrames:**
  - `page.frameLocator()` and nested iFrames.
- **Multiple Tabs & Browser Windows:**
  - Handling `context.waitForEvent('page')` and switching between `BrowserContext` pages.
- **Web Tables & Pagination:**
  - Iterating through dynamic rows (`<tr>`) and columns (`<td>`), extracting cell data, and handling paginated grids.
- **File Uploads & Downloads:**
  - Single/multiple file upload via `setInputFiles()` and `filechooser` event.
  - Capturing downloads via `page.waitForEvent('download')` and `download.saveAs()`.
- **Drag & Drop and Sliders:** `dragTo()` and bounding-box mouse coordinates.
- **Shadow DOM:** Automatic piercing of open Shadow DOM elements.

---

## Module 5: Test Runner Architecture & Configuration
- **`playwright.config.ts` Deep Dive:**
  - `testDir`, `testMatch`, `testIgnore`, `fullyParallel`, `workers`, `retries`, `timeout`.
  - Configuring `use` block: `baseURL`, `viewport`, `headless`, `screenshot`, `video`, `trace`, `locale`, `timezone`, `geolocation`.
  - Multi-project configuration (Desktop browsers, Mobile emulation viewports).
- **Hooks & Lifecycle:**
  - `test.beforeAll`, `test.beforeEach`, `test.afterEach`, `test.afterAll`.
- **Test Annotations & Grouping:**
  - `test.describe()`, `test.skip()`, `test.only()`, `test.fixme()`, `test.fail()`, `test.slow()`.
  - Tagging tests (`@smoke`, `@regression`) and filtering with `--grep` / `--grep-invert`.
- **Custom Fixtures:**
  - Extending `base.extend()` to inject reusable page objects, test data, or authenticated contexts.

---

## Module 6: Page Object Model (POM) & Design Patterns
- **POM Architecture:** Separating locators and page actions from test assertions.
- **BasePage Implementation:** Reusable wrapper methods for navigation, waits, and common UI components (headers, modals, sidebars).
- **Component Object Model:** Modularizing reusable UI widgets (e.g., DatePickers, Navigation Bars).
- **Fixture-Injected POM:** Eliminating repetitive `new LoginPage(page)` instantiations inside tests.

---

## Module 7: Data-Driven Testing (DDT)
- **JSON & TypeScript Data Files:** Parameterizing tests using `for...of` loops over static datasets.
- **CSV & Excel Integration:** Reading external `.csv` (`csv-parse`) and `.xlsx` (`xlsx` / `exceljs`) spreadsheets dynamically.
- **Environment Management:** Managing `.env` files across `dev`, `qa`, and `prod` environments using `dotenv`.
- **Dynamic Data Generation:** Generating realistic fake data using `@faker-js/faker`.

---

## Module 8: API Testing & Request Chaining
- **`APIRequestContext` (`request` fixture):**
  - Executing `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` requests without launching a browser.
- **Response Validation:**
  - Asserting HTTP status codes, headers, JSON body schema, and response times.
- **End-to-End API Chaining:**
  - Passing tokens/IDs from `POST /login` -> `POST /orders` -> `GET /orders/{id}` -> `DELETE /orders/{id}`.
- **Hybrid UI + API Workflows:**
  - Seeding test data via API before verifying it in the UI, or cleaning up UI-created records via API teardown.

---

## Module 9: Network Interception & Mocking
- **Monitoring Traffic:** Listening to `page.on('request')` and `page.on('response')`.
- **Mocking & Stubbing (`page.route()`):**
  - Returning custom mock JSON responses (`route.fulfill()`).
  - Modifying outgoing request headers or payloads (`route.continue()`).
  - Simulating network failures (`route.abort()`) to test UI error boundaries.
- **HAR Recording & Replay:** Recording network traffic to `.har` files and replaying offline (`page.routeFromHAR()`).

---

## Module 10: Authentication & Session Management
- **Reusing Authenticated State:**
  - Saving cookies and `localStorage` via `context.storageState({ path: 'auth.json' })`.
  - Injecting `storageState` in `playwright.config.ts` to skip repetitive UI logins.
- **Multi-Role Testing:** Managing separate `storageState` files for Admin, Manager, and Standard User roles within the same test suite.
- **API-Based Login:** Authenticating via HTTP request and injecting session tokens directly into browser storage.

---

## Module 11: Visual, Accessibility & Performance Testing
- **Visual Regression Testing:**
  - Pixel-by-pixel screenshot comparison using `await expect(page).toHaveScreenshot()`.
  - Masking dynamic elements (`mask: [locator]`), setting `maxDiffPixels`, and updating baselines (`--update-snapshots`).
- **Accessibility (a11y) Testing:**
  - Automated WCAG compliance scanning using `@axe-core/playwright`.
- **Performance & Lighthouse Metrics:**
  - Measuring Web Vitals, load times, and CDP performance metrics.

---

## Module 12: Database Testing Integration
- **Direct Database Connectivity:**
  - Connecting Node.js/TypeScript tests to relational databases (**MySQL** via `mysql2`, **PostgreSQL** via `pg`, **Oracle** via `oracledb`).
- **End-to-End Data Integrity Validation:**
  - Executing parameterized `SELECT`, `UPDATE`, and `INNER JOIN` queries in test hooks/steps to verify that UI/API transactions persist accurately in the database.

---

## Module 13: Debugging, Reporting & Trace Viewer
- **Debugging Tools:**
  - Playwright Inspector (`PWDEBUG=1` or `--debug` flag) and `await page.pause()`.
  - UI Mode (`npx playwright test --ui`) for time-travel debugging and watch mode.
  - Codegen (`npx playwright codegen <url>`) for recording locators and scripts.
  - VS Code Playwright Extension breakpoints and live locator highlighting.
- **Trace Viewer:**
  - Capturing DOM snapshots, console logs, network waterfall, and action timelines (`trace: 'on-first-retry'`).
  - Viewing traces via `npx playwright show-trace trace.zip`.
- **Reporting:**
  - Built-in reporters: `html`, `list`, `dot`, `json`, `junit`.
  - Third-party integrations: **Allure Report** (`allure-playwright`) with screenshots, video attachments, and step annotations.

---

## Module 14: CI/CD & Containerization
- **Sharding & Parallel Execution:**
  - Splitting test suites across multiple CI machines (`--shard=1/4`, `--shard=2/4`) and merging blob reports (`npx playwright merge-reports`).
- **GitHub Actions Integration:**
  - Configuring `.github/workflows/playwright.yml` to run tests on push/PR and upload HTML/Trace artifacts.
- **Jenkins & GitLab CI Pipelines:**
  - Running headless browser suites in Linux build agents.
- **Docker Execution:**
  - Using official Microsoft Playwright Docker images (`mcr.microsoft.com/playwright`) for consistent cross-environment execution.

---

## 🚀 Quick Start

```bash
# 1. Clone the repository
git clone [https://github.com/your-username/playwright-automation-syllabus.git](https://github.com/your-username/playwright-automation-syllabus.git)

# 2. Install dependencies
npm install

# 3. Install Playwright browsers
npx playwright install

# 4. Run all tests
npx playwright test

# 5. Open HTML test report
npx playwright show-report

```

```

<ElicitationsGroup message="Would you like to build out any part of this repository next?">
  <Elicitation label="Generate the matching folder structure and sample files" query="Generate a complete folder structure and boilerplate code files (playwright.config.ts, BasePage.ts, custom fixture, and sample UI + API test) matching this Playwright README syllabus."/>
  <Elicitation label="Download this README as a ready-to-use README.md file" query="Create and provide a downloadable README.md file containing this exact Playwright syllabus."/>
  <Elicitation label="Add a Java Playwright syllabus section to this README" query="Update this GitHub README syllabus to include Java-specific Playwright setup, Maven dependencies, JUnit/TestNG integration, and JDBC database testing details."/>
</ElicitationsGroup>

```
