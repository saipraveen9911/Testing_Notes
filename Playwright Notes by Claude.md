
![notesimage](./Claude/playwright-concepts.png)

## Group -1 Introduction

# Playwright Notes: Group 1, Getting started

Playwright + TypeScript mastery notes. Goal of this group: install Playwright, understand what it created, write and run your first tests, and use the recorder to explore.

## 1. Install and project structure

**Prerequisites:** a current LTS version of Node.js and VS Code (from Phase 1 of your roadmap).

**Create a project.** Make an empty folder, open a terminal in it and run:

```bash
npm init playwright@latest
```

The installer asks a few questions. A good set of answers for learning:

| Question                      | Suggested answer                         |
| ----------------------------- | ---------------------------------------- |
| TypeScript or JavaScript      | TypeScript                               |
| Where to put tests            | tests                                    |
| Add a GitHub Actions workflow | No for now (you will do this in Group 8) |
| Install Playwright browsers   | Yes                                      |

**What gets created.**

```
my-project/
  tests/
    example.spec.ts        # a sample test
  tests-examples/
    demo-todo-app.spec.ts  # a larger sample, safe to read then delete
  playwright.config.ts     # the central configuration
  package.json
  package-lock.json
```

After test runs you will also see `test-results/` and `playwright-report/`. These are generated output, so add them to `.gitignore` together with `node_modules/`.

**Browsers.** Playwright downloads its own builds of Chromium, Firefox and WebKit. If you skipped the download, or a teammate clones your repo, run:

```bash
npx playwright install
npx playwright install --with-deps   # also installs OS libraries, handy on CI and Linux
```

**Add the VS Code extension** named Playwright Test for VS Code. It adds a Testing panel where you can run or debug a single test, see results beside the code, and pick locators from the browser.

**Keep your test files named** `something.spec.ts`. Playwright finds tests by that pattern inside the test folder.

**Practice:** create the project, open `tests/example.spec.ts`, and read it line by line before running anything.

## 2. Configuration: playwright.config.ts

One file controls how every test runs. A typical generated file looks like this (trimmed):

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'https://playwright.dev',
    trace: 'on-first-retry',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox',  use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit',   use: { ...devices['Desktop Safari'] } },
  ],
});
```

The options you should know first:

| Option | What it does |
| --- | --- |
| `testDir` | Folder where Playwright looks for test files |
| `fullyParallel` | Runs tests inside one file in parallel too, not just different files |
| `forbidOnly` | Fails the run if someone leaves `test.only` in the code, useful on CI |
| `retries` | How many times to retry a failing test |
| `workers` | Number of parallel worker processes. `undefined` lets Playwright choose |
| `reporter` | Output format: `list`, `html`, `dot`, `junit` and more |
| `use` | Settings shared by all tests: `baseURL`, `trace`, `screenshot`, `video`, `headless`, viewport |
| `projects` | Different setups to run the same tests against, such as each browser or a mobile device |
| `timeout` | Maximum time for one test. Default is 30 seconds |
| `expect.timeout` | Maximum wait for one assertion. Default is 5 seconds |
| `webServer` | Starts your app automatically before the tests |

**baseURL is worth using from day one.** With it set, you can write `page.goto('/')` or `page.goto('/docs/intro')` instead of full addresses, and switch environments by changing one line.

**Environment-based settings** use `process.env`. The pattern `process.env.CI ? 2 : 0` means: two retries on CI, none on your laptop.

**Practice:** change `reporter` to `'list'`, run the tests, then change it back to `'html'` and compare the output.

## 3. Test, describe and expect

This is the core of every Playwright test file.

```ts
import { test, expect } from '@playwright/test';

test('home page has the right title', async ({ page }) => {
  await page.goto('https://playwright.dev');
  await expect(page).toHaveTitle(/Playwright/);
});
```

Breaking it down:

- `test(name, callback)` defines one test. Use a clear sentence as the name.
- `{ page }` is a **fixture**. Playwright creates a fresh, isolated browser page for each test and passes it in. You never launch or close browsers yourself.
- The callback is `async` and every Playwright call is awaited. Forgetting `await` is the most common beginner bug.
- `expect(...)` with a matcher is an **assertion**. If it fails, the test fails.

**Grouping with describe.**

```ts
test.describe('Playwright website', () => {
  test('has a title', async ({ page }) => {
    await page.goto('/');
    await expect(page).toHaveTitle(/Playwright/);
  });

  test('get started link opens the docs', async ({ page }) => {
    await page.goto('/');
    await page.getByRole('link', { name: 'Get started' }).click();
    await expect(page).toHaveURL(/.*intro/);
  });
});
```

**Assertions you will use on day one.**

| Matcher | Checks |
| --- | --- |
| `toHaveTitle(text or regex)` | The page title |
| `toHaveURL(text or regex)` | The current address |
| `toBeVisible()` | An element is shown |
| `toHaveText(text)` | An element's text |
| `toHaveCount(n)` | How many elements match |
| `not.toBeVisible()` | The opposite of any matcher, add `.not` |

Assertions on locators and pages retry automatically until they pass or time out, so you rarely need manual waits. Group 4 covers this in depth.

**Rules of good tests from the start.**

1. Every test is independent and can run alone or in any order.
2. One clear purpose per test, with a descriptive name.
3. Test what a user sees, not internal implementation.
4. Always `await` Playwright calls and assertions.

**Practice:** write three tests for https://playwright.dev in a `home.spec.ts` file: the title, the Get started link, and a visible search button.

## 4. Running tests

All commands run from the project folder.

```bash
npx playwright test                          # everything, headless, all projects
npx playwright test tests/home.spec.ts       # one file
npx playwright test -g 'has a title'         # tests whose name matches
npx playwright test --project=chromium       # one browser only
npx playwright test --headed                 # watch the browser window
npx playwright test --ui                     # interactive UI mode
npx playwright test --debug                  # step through with the Inspector
npx playwright test --workers=1              # no parallelism
npx playwright test --reporter=list          # simple console output
npx playwright test --last-failed            # rerun only failures
npx playwright show-report                   # open the HTML report
```

**Headless vs headed.** By default tests run headless, meaning no visible window, which is faster. Use `--headed` while you learn so you can see what happens.

**UI mode** (`--ui`) is the best learning tool. It shows a list of tests, a timeline, a snapshot of the page at every step, the locators used, and lets you re-run on file save with the watch button.

**Debug mode** (`--debug`) opens the Playwright Inspector with step-by-step execution. You can also add `await page.pause()` inside a test to stop at that line.

**Add npm scripts** so you do not retype commands. In package.json:

```
'scripts': { 'test': 'playwright test', 'test:ui': 'playwright test --ui', 'test:headed': 'playwright test --headed' }
```

(Use normal JSON double quotes in the real file.)

**Reading results.** A passing run prints the number of tests passed per project. A failure prints the assertion, the expected and received values, and the line of code. The HTML report adds screenshots and traces when configured.

**Practice:** run your tests in all three browsers, then only Firefox, then headed with one worker. Open the HTML report and click into a test.

## 5. Codegen recorder

Codegen opens a browser and writes test code while you click around.

```bash
npx playwright codegen https://playwright.dev
```

Two windows open: the browser, and the Playwright Inspector showing generated code. Useful options:

```bash
npx playwright codegen --browser=firefox https://example.com
npx playwright codegen --device='iPhone 13' https://example.com
npx playwright codegen --save-storage=auth.json https://example.com/login
```

**Features inside the recorder.**

- **Record** toggles recording on and off.
- **Pick locator** lets you hover any element and see the best locator Playwright suggests.
- **Assert visibility, text or value** buttons add assertions while you record.
- **Copy** and a language selector let you output TypeScript, JavaScript, Python and more.

In VS Code, the extension also offers Record new and Pick locator from the Testing panel.

**How to use codegen well.**

- Treat it as a **learning and exploration tool**, not a finished test writer. It records actions but your intent and assertions need a human.
- Rename the test, add meaningful assertions, remove redundant steps and replace brittle locators with role-based ones.
- Use pick-locator to discover good locators for Group 2.

**Practice:** record a search on playwright.dev, paste the output into a new spec file, then clean it up: add a title, add one assertion, delete unneeded clicks, and make it pass in all three browsers.

## Common beginner mistakes

- Missing `await` before `page` actions or `expect`.
- Using fixed sleeps like `waitForTimeout` instead of relying on auto-waiting.
- Committing `node_modules`, `test-results` or `playwright-report`.
- Leaving `test.only` in the code.
- Putting full URLs everywhere instead of setting `baseURL`.
- Treating recorded code as finished.

## Group 1 project

Test a public site end to end at a beginner level.

1. Create a fresh Playwright project with TypeScript.
2. Set `baseURL` in the config and use relative paths.
3. Write a `describe` block with at least five tests for https://playwright.dev: title, navigation link, a heading, a visible search control, and a URL check after a click.
4. Add `test`, `test:ui` and `test:headed` scripts.
5. Run in all three browsers and review the HTML report.
6. Use codegen to record one more flow, then clean it into a proper test.
7. Push the project to GitHub with a proper `.gitignore`.

## Self-check

- What does `npm init playwright@latest` create?
- What is a fixture, and why does `{ page }` appear in every test?
- What do `testDir`, `retries`, `use` and `projects` control?
- Why is `baseURL` helpful?
- How do you run one file, one test by name, and one browser?
- When would you use `--ui` compared with `--debug`?
- Why is recorded code not a finished test?

When these feel easy, move on to Group 2: Locators.
