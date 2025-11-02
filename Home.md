Welcome to the Playwright Automation Practice Wiki

This wiki serves as the central documentation hub for the automation projects within this repository. Its purpose is to provide detailed explanations for the concepts, strategies, and code demonstrated in the test suites.

Quick Navigation

**[Repository README.md](https://github.com/gsudarshan1990/)
** - For project setup and high-level overview.

Project: PlaywrightBasicsTypeScript

This project contains over 20 individual test files, each designed to demonstrate a specific feature or concept in Playwright. This section organizes those examples by topic.

(Please create a new page for each topic to document the corresponding test files.)

Core Concepts

[Test Structure & First Test](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Test-Structure-and-First-Test)

Covers: The basic test block, async/await, and the expect assertion.

See: example.spec.ts

[Locators & Selectors](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Locators-and-Selectors)

Covers: How to find elements using different strategies.

Topics: page.getByRole(), page.getByText(), page.getByLabel(), CSS (page.locator()), and XPath.

See: example2.spec.ts, example3.spec.ts, etc.

[Assertions](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Assertions)

Covers: Validating the state of the application.

Topics: toBeVisible(), toContainText(), toHaveText(), toHaveAttribute(), toHaveCount(), and negative assertions (.not).

See: example4.spec.ts, etc.

[Interactions (Inputs, Clicks, and Controls)](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Interactions-and-Controls)

Covers: How to interact with various web elements.

Topics: .click(), .fill(), .pressSequentially(), .check(), .uncheck(), .selectOption().

See: example5.spec.ts, example6.spec.ts, etc.

[Handling Elements & Lists](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Handling-Elements-and-Lists)

Covers: Working with locators that return multiple elements.

Topics: .all(), .first(), .last(), .nth(), and iterating over lists.

See: example7.spec.ts, etc.

[Waits & Timeouts](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Waits-and-Timeouts)

Covers: Understanding Playwright's auto-waiting and using explicit waits.

Topics: page.waitForURL(), page.waitForSelector(), page.waitForResponse().

See: example8.spec.ts, etc.

[Page, Contexts, and Navigation](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Page-Contexts-and-Navigation)

Covers: Managing multiple pages, tabs, or browser windows.

Topics: browser.newContext(), context.newPage(), handling popups.

See: example9.spec.ts, etc.

[Frames (iFrames)](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Handling-Frames)

Covers: How to interact with elements inside <iframe> elements.

Topics: page.frame() and page.frameLocator().

See: example10.spec.ts, etc.

[Alerts & Dialogs](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Alerts-and-Dialogs)

Covers: Handling browser-native dialogs.

Topics: Accepting, dismissing, and reading text from alert, confirm, and prompt dialogs.

See: example11.spec.ts, etc.

[File Uploads & Downloads](https://github.com/gsudarshan1990/Playwright/wiki/_edit/File-Uploads-and-Downloads)

Covers: How to test file interactions.

Topics: locator.setInputFiles(), waiting for and saving downloaded files.

See: example12.spec.ts, etc.

[API Testing (request)](https://github.com/gsudarshan1990/Playwright/wiki/_edit/API-Request-Testing)

Covers: Using Playwright's built-in request object for API testing.

Topics: request.get(), request.post(), validating JSON responses, checking status codes.

See: example13.spec.ts, etc.

[Network Interception](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Network-Interception)

Covers: How to mock or modify network requests.

Topics: page.route(), route.fulfill(), route.abort().

See: example14.spec.ts, etc.

[Fixtures](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Fixtures)

Covers: Using fixtures to set up and tear down test state (e.g., logging in).

Topics: Creating custom fixtures, test hooks (beforeEach, afterEach).

See: example15.spec.ts, etc.

(Feel free to add more topics for examples 16-21 as needed)

Project: playwrightdemo

This project is a smaller, self-contained demonstration of a Playwright test suite.

[Test 1: ...](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Demo-Test-1)

See: tests/test-1.spec.ts

[Test 2: ...](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Demo-Test-2)

See: tests/test-2.spec.ts

[Example Test: ...](https://github.com/gsudarshan1990/Playwright/wiki/_edit/Demo-Example-Test)

See: tests/example.spec.ts