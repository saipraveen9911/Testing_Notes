
![notesimage](./Claude/playwright-concepts.png)

## 1. Introduction

Playwright + TypeScript mastery notes. Goal of this group: install Playwright, understand what it created, write and run your first tests, and use the recorder to explore.

### 1.1 Install and project structure

**Prerequisites:** a current LTS version of Node.js and VS Code (from Phase 1 of your roadmap).

**Create a project.** (Make an empty folder) open a terminal in VS code and run below command:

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
### 1.2. Configuration: `playwright.config.ts`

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

| Option           | What it does                                                                                  |
| ---------------- | --------------------------------------------------------------------------------------------- |
| `testDir`        | Folder where Playwright looks for test files                                                  |
| `fullyParallel`  | Runs tests inside one file in parallel too, not just different files                          |
| `forbidOnly`     | Fails the run if someone leaves `test.only` in the code, useful on CI                         |
| `retries`        | How many times to retry a failing test                                                        |
| `workers`        | Number of parallel worker processes. `undefined` lets Playwright choose                       |
| `reporter`       | Output format: `list`, `html`, `dot`, `junit` and more                                        |
| `use`            | Settings shared by all tests: `baseURL`, `trace`, `screenshot`, `video`, `headless`, viewport |
| `projects`       | Different setups to run the same tests against, such as each browser or a mobile device       |
| `timeout`        | Maximum time for one test. Default is 30 seconds                                              |
| `expect.timeout` | Maximum wait for one assertion. Default is 5 seconds                                          |
| `webServer`      | Starts your app automatically before the tests                                                |

**baseURL is worth using from day one.** With it set, you can write `page.goto('/')` or `page.goto('/docs/intro')` instead of full addresses, and switch environments by changing one line.

**Environment-based settings** use `process.env`. The pattern `process.env.CI ? 2 : 0` means: two retries on CI, none on your laptop.

**Practice:** change `reporter` to `'list'`, run the tests, then change it back to `'html'` and compare the output.

### 1.3. Test, describe and expect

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

| Matcher                      | Checks                                  |
| ---------------------------- | --------------------------------------- |
| `toHaveTitle(text or regex)` | The page title                          |
| `toHaveURL(text or regex)`   | The current address                     |
| `toBeVisible()`              | An element is shown                     |
| `toHaveText(text)`           | An element's text                       |
| `toHaveCount(n)`             | How many elements match                 |
| `not.toBeVisible()`          | The opposite of any matcher, add `.not` |
Assertions on locators and pages retry automatically until they pass or time out, so you rarely need manual waits. Group 4 covers this in depth.

>[!note] Rules to Good test
>1. Every test is independent and can run alone or in any order.
>2. One clear purpose per test, with a descriptive name.
>3. Test what a user sees, not internal implementation.
>4. Always `await` Playwright calls and assertions.

**Practice:** write three tests for https://playwright.dev in a `home.spec.ts` file: the title, the Get started link, and a visible search button.
### 1.4. Running tests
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

**Headless vs headed.** By default tests run **headless**, meaning no visible window, which is faster. Use `--headed` while you learn so you can see what happens.

**UI mode** (`--ui`) is the best learning tool. It shows a list of tests, a timeline, a snapshot of the page at every step, the locators used, and lets you re-run on file save with the watch button.

**Debug mode** (`--debug`) opens the Playwright Inspector with step-by-step execution. You can also add `await page.pause()` inside a test to stop at that line.

**Add npm scripts** so you do not retype commands. In package.json:

```
'scripts': { 'test': 'playwright test', 'test:ui': 'playwright test --ui', 'test:headed': 'playwright test --headed' }
```

(Use normal JSON double quotes in the real file.)

**Reading results.** A passing run prints the number of tests passed per project. A failure prints the assertion, the expected and received values, and the line of code. The HTML report adds screenshots and traces when configured.

**Practice:** run your tests in all three browsers, then only Firefox, then headed with one worker. Open the HTML report and click into a test.

### 1.5. Codegen recorder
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

>[!note] Common beginner mistakes
>1. Missing `await` before `page` actions or `expect`.
>2. Using fixed sleeps like `waitForTimeout` instead of relying on auto-waiting.
>3. Committing `node_modules`, `test-results` or `playwright-report`.
>4. Leaving `test.only` in the code.
>5. Putting full URLs everywhere instead of setting `baseURL`.
>6. Treating recorded code as finished.

>[!important] Self-check
>1. What does `npm init playwright@latest` create?
>2. What is a fixture, and why does `{ page }` appear in every test?
>3. What do `testDir`, `retries`, `use` and `projects` control?
>4. Why is `baseURL` helpful?
>5. How do you run one file, one test by name, and one browser?
>6. When would you use `--ui` compared with `--debug`?
>7. Why is recorded code not a finished test?

## 2. Locator
### 2.1. What a locator?
A **locator** is a description of how to find an element. It is not the element itself, and creating one does not touch the page.
```ts
const signIn = page.getByRole('button', { name: 'Sign in' });
await signIn.click();   // the lookup happens now, with auto-waiting
```
***Key ideas:***
- **Lazy.** The page is searched only when you act or assert, so the locator always finds the current element, even after the page re-renders.
- **Auto-waiting and retrying.** Playwright waits for the element to exist and be actionable before clicking, filling and so on.
- **Strict.** If a locator matches more than one element and you try to act on it, **Playwright throws an error instead of guessing**. Make the locator more specific.
- **Reusable.** Store locators in variables or class properties. In TypeScript their type is `Locator`.
```ts
import { type Locator } from '@playwright/test';
const searchBox: Locator = page.getByRole('searchbox');
```
### 2.2. Locator priority: pick the most user-facing option
Playwright recommends choosing locators in this order. Move down the list only when the one above is not possible.

| Priority | Locator                       | Best for                                                                       |
| -------- | ----------------------------- | ------------------------------------------------------------------------------ |
| 1        | `getByRole`                   | Buttons, links, headings, inputs, checkboxes, anything with an accessible role |
| 2        | `getByLabel`                  | Form fields that have a label                                                  |
| 3        | `getByPlaceholder`            | Inputs with no label but placeholder text                                      |
| 4        | `getByText`                   | Non-interactive text such as messages and paragraphs                           |
| 5        | `getByAltText`                | Images                                                                         |
| 6        | `getByTitle`                  | Elements with a title attribute                                                |
| 7        | `getByTestId`                 | Elements with no good user-facing handle                                       |
| 8        | `locator('css=...')` or XPath | least Priority                                                                 |
**Why this order:** users find things by role and visible text, so tests written this way break only when the real user experience changes. They also double as an accessibility check.
### 2.3. `getByRole`
The workhorse. It finds elements by **ARIA** role plus accessible name.
```ts
page.getByRole('button', { name: 'Submit' });
page.getByRole('link', { name: 'Get started' });
page.getByRole('heading', { name: 'Installation', level: 2 });
page.getByRole('textbox', { name: 'Email' });
page.getByRole('checkbox', { name: 'Remember me', checked: false });
page.getByRole('row', { name: /Order 1001/ });
```

**Accessible name** is what assistive tech announces. It comes from visible text, an associated label, `aria-label` and similar sources.

**Options** worth knowing: `name` (string or regex), `exact` (match the full string, case-sensitive), `level` (headings), `checked`, `pressed`, `expanded`, `selected`, `disabled`.

**Common roles.**

| Role | Typical element |
| --- | --- |
| `button` | button, input type button or submit |
| `link` | anchor with href |
| `textbox` | text input, textarea |
| `checkbox`, `radio` | the matching inputs |
| `combobox` | select and dropdown inputs |
| `heading` | h1 to h6 |
| `listitem`, `list` | li, ul, ol |
| `row`, `cell`, `table` | table parts |
| `dialog` | modal dialogs |
| `navigation` | nav |
| `img` | images |
By default, `name` matches **case-insensitively** and by substring. Add `exact: true` when two elements have similar names, such as Sign in and Sign in with Google.
### 2.4. Label, placeholder, text, alt text, title
```ts
page.getByLabel('Password');                        // form field by its label
page.getByPlaceholder('Search docs');               // input by placeholder
page.getByText('Welcome back');                     // by visible text
page.getByText('Welcome back', { exact: true });    // whole string only
page.getByText(/order #\d+ confirmed/i);            // regex
page.getByAltText('Company logo');                  // image alt text
page.getByTitle('Close');                           // title attribute
```

>[!notes] Tips
>1. Prefer `getByLabel` over `getByPlaceholder` when both exist, because placeholders disappear when the user types.
>2. `getByText` matches text in any element, so combine it with a container or role when the text appears more than once.

### 2.5. getByTestId
When no stable user-facing handle exists, ask developers to add a test attribute.
```html
<button data-testid='checkout-submit'>Pay now</button>
```

```ts
page.getByTestId('checkout-submit');
```

By default Playwright looks at `data-testid`. If your team uses another attribute, set it once in the config:
```ts
use: { testIdAttribute: 'data-qa' }
```

Use test ids for things like icon-only buttons, repeated widgets and canvas-like components. Do not use them for everything: they hide accessibility problems that role locators would reveal.
### 2.6. Chaining and filtering $\star$ $\star$ $\star$ ✨
Real pages repeat elements. Narrow the search by chaining from a parent.

 **1.6.1 Chaining.**
```ts
const dialog = page.getByRole('dialog');
await dialog.getByRole('button', { name: 'Confirm' }).click();
```
**1.6.2 Filtering** with `filter()`: 
```ts
// the row for a particular product, then its button
const row = page.getByRole('listitem').filter({ hasText: 'Wireless mouse' });
await row.getByRole('button', { name: 'Add to cart' }).click();

// by a child locator
page.getByRole('listitem').filter({ has: page.getByRole('img', { name: 'Sale' }) });

// exclusion
page.getByRole('listitem').filter({ hasNotText: 'Sold out' });
```
**1.6.3 Combining.**
```ts
page.getByRole('button').and(page.getByTitle('Subscribe'));   // both must match
page.getByRole('button', { name: 'New' }).or(page.getByRole('link', { name: 'New' }));
```
**1.6.4 Working with lists.**
```ts
const items = page.getByRole('listitem');
await expect(items).toHaveCount(5);
await items.first().click();
await items.last().click();
await items.nth(2).click();                 // zero-based
const texts = await items.allTextContents();
for (const item of await items.all()) { /* act on each */ }
```

Prefer `filter` with text over `nth(index)`. Positions change when the data changes, text usually does not.
### 2.7 CSS and XPath: the last resort
```ts
page.locator('css=button.primary');     // or simply page.locator('button.primary')
page.locator('#login-form input[name=email]');
page.locator('xpath=//table//tr[2]/td[1]');
```

>[!note] Tip
> Use them only when roles, labels and test ids are **not possible**, such as legacy markup. If you must:

>[!important] points to Remember
> 1. Keep selectors short and stable. Avoid long chains like `div > div > ul > li:nth-child(3) > a`.
> 2. Avoid generated class names and dynamic ids.
> 3. Scope them under a meaningful parent locator.
#### 1.7.1 CSS Chaining

#### 1.7.2 Xpath-Axes
### 2.8. Strictness, ambiguity and how to fix it★
Typical error: ***strict mode violation: locator resolved to 2 elements***. Fix it in this order:
1. Make the locator **more specific** with `name`, `exact: true` or another attribute.
2. Scope it inside a container: `page.getByRole('navigation').getByRole('link', { name: 'Docs' })`.
3. Use `filter({ hasText })` for repeated items.
4. Only then consider `first()` or `nth()`, and add a comment on why.

If an element is **not found**, check it is in an **iframe** (Group 7), that the accessible name is what you expect, and that the page has finished the navigation you are waiting for.
### 2.9. Finding good locators with tools ★

- **Codegen pick locator:** run `npx playwright codegen <url>`, click Pick locator and hover any element to see the suggested locator.
- **VS Code extension:** the Testing panel has a Pick locator button that copies the locator into your test.
- **UI mode and the Inspector:** highlight locators live and see which element they match.
- **Browser DevTools:** the Accessibility tab shows the role and accessible name of any element.

Always read what tools suggest and prefer the most readable, role-based version.
>[!notes] Tips for Good locator habits
>1. Write locators the way you would describe the element to a person.
>2. Do not depend on layout position, indexes, or styling classes.
>3. Keep locators in one place per page (this becomes the Page Object Model in Group 6).
>4. Name them clearly: `submitButton`, `emailInput`, `errorMessage`.
>5. Never copy a full DevTools selector.

>[!Important] Self-check
>5. What is a locator and why is it lazy?
>6. List the locator priority order and explain why role comes first.
>7. When do you use `exact: true`?
>8. How do you fix a strict mode violation?
>9. How do you find one row in a table or list by its text?
>10. When is `getByTestId` the right choice?
>11. Why are CSS and XPath a last resort?
## 3. Actions
### 3.1. How actions work: auto-waiting and actionability

Every action is a method on a locator, and every action returns a **Promise**, so always `await` it.

```ts
await page.getByRole('button', { name: 'Save' }).click();
```

Before performing an action, Playwright automatically waits until the element passes **actionability checks**. Which checks apply depends on the action:

| Check           | Meaning                    | Applies to                                 | Auto Wait support |
| --------------- | -------------------------- | ------------------------------------------ | ----------------- |
| Visible         | Has size and is not hidden | click, fill, check, hover and most actions |                   |
| Stable          | Not moving or animating    | click, hover, check                        |                   |
| Receives events | Nothing is covering it     | click, hover, check                        |                   |
| Enabled         | Not disabled               | click, fill, check, select                 |                   |
| Editable        | Not read-only              | fill, clear                                |                   |
* If the checks do not pass within the action timeout, the action fails with a clear message listing what it was waiting for. This is why you almost never need a manual sleep.

>[!Notes] Useful Options
>1. `timeout`: override the wait for this one action.
>2. `trial: true`: run the checks without performing the action.
>3. force: true`: skip the checks. Treat this as a last resort, because it can hide real problems, such as a button a user truly cannot click.
### 3.2. Navigation
```ts
await page.goto('https://playwright.dev');   // full URL
await page.goto('/docs/intro');              // relative to baseURL
await page.goBack();
await page.goForward();
await page.reload();
await page.waitForURL('**/docs/**');         // wait for a navigation you triggered
```

* `goto` waits for the page `load` event by **default**. After clicking a link that navigates, Playwright waits for the navigation to start and then continues, and assertions like `toHaveURL` **retry** until the new page appears.
### 3.3. Clicking

```ts
await locator.click();
await locator.dblclick();
await locator.click({ button: 'right' });          // context menu
await locator.click({ modifiers: ['Shift'] });     // shift-click
await locator.click({ position: { x: 10, y: 5 } });// specific point in the element
await locator.click({ clickCount: 3 });            // triple click, selects a paragraph
```

* Playwright scrolls the element into view ***automatically***. You rarely need `scrollIntoViewIfNeeded()`, but it exists for the rare case.
### 3.4. Typing and filling text

```ts
await page.getByLabel('Email').fill('asha@example.com');   // sets the whole value
await page.getByLabel('Email').clear();
await page.getByLabel('Search').pressSequentially('playwright', { delay: 100 });
await page.getByLabel('Search').press('Enter');
await page.getByLabel('Search').focus();
```


>[!Notes] When to Use
>1. **`fill`** is the default. It clears the field, sets the text and fires input events. Fast and reliable.
>2. **`pressSequentially`** types one key at a time with optional delay. Use it only when the page reacts to each keystroke, such as autocomplete or masked inputs. It replaces the older, deprecated `type`.
>3. **`press`** sends a single key or a combination: `'Enter'`, `'Tab'`, `'Escape'`, `'Control+A'`, `'Shift+ArrowDown'`.

* After `fill`, an assertion confirms the value: `await expect(input).toHaveValue('asha@example.com')`.

### 3.5. Checkboxes, radios and dropdowns

```ts
await page.getByLabel('Remember me').check();
await page.getByLabel('Remember me').uncheck();
await page.getByLabel('Subscribe').setChecked(true);      // set a state explicitly
await page.getByRole('radio', { name: 'Express' }).check();
```

**DropDown**
```ts
await page.getByLabel('Country').selectOption('IN');                 // by value
await page.getByLabel('Country').selectOption({ label: 'India' });   // by visible text
await page.getByLabel('Country').selectOption({ index: 2 });
await page.getByLabel('Tags').selectOption(['a', 'b']);              // multi-select
```

>[!Important]
> 1. `check()` is safer than `click()` for checkboxes because it verifies the final state and does nothing if it is already checked.
> 2. `selectOption` works on native `<select>` elements. For custom dropdowns built from divs, click the trigger, then click the option by role or text:

```ts
await page.getByRole('combobox', { name: 'Country' }).click();
await page.getByRole('option', { name: 'India' }).click();
```

### 3.6. Hover, drag and drop

```ts
await page.getByRole('menuitem', { name: 'Products' }).hover();
await page.getByRole('link', { name: 'Laptops' }).click();   // appears after hover

await page.locator('#source').dragTo(page.locator('#target'));
```

If `dragTo` does not work for a custom widget, build the drag with the mouse:

```ts
await source.hover();
await page.mouse.down();
await target.hover();
await page.mouse.up();
```
### 3.7. Keyboard and mouse
Locator methods cover most needs. For page-level input use `page.keyboard` and `page.mouse`.

```ts
await page.keyboard.press('Escape');
await page.keyboard.press('ControlOrMeta+K');   // Ctrl on Windows and Linux, Cmd on Mac
await page.keyboard.type('hello');
await page.keyboard.down('Shift');
await page.keyboard.up('Shift');

await page.mouse.move(200, 300);
await page.mouse.click(200, 300);
await page.mouse.wheel(0, 600);                 // scroll down
```

`ControlOrMeta` is handy when the same test must run on different operating systems.

### 3.8. File upload and download
**3.8.1** `Upload` to a standard file input:

```ts
await page.getByLabel('Upload file').setInputFiles('tests/data/resume.pdf');
await page.getByLabel('Upload files').setInputFiles(['a.png', 'b.png']);
await page.getByLabel('Upload file').setInputFiles([]);   // clear selection
```

When the page opens a file chooser from a button instead:

```ts
const chooserPromise = page.waitForEvent('filechooser');
await page.getByRole('button', { name: 'Choose file' }).click();
const chooser = await chooserPromise;
await chooser.setFiles('tests/data/resume.pdf');
```

**3.8.2**  `Download` Start waiting for the event before the click that triggers it.

```ts
const downloadPromise = page.waitForEvent('download');
await page.getByRole('link', { name: 'Download report' }).click();
const download = await downloadPromise;

expect(download.suggestedFilename()).toBe('report.pdf');
await download.saveAs('test-results/report.pdf');
```

The pattern is the same for uploads from a button, downloads, popups and dialogs: **create the promise first, trigger the action second, await the promise third.**
### 3.9. Reading values from the page

Prefer assertions over reading values and comparing yourself, because assertions retry.

```ts
// preferred
await expect(page.getByRole('status')).toHaveText('Saved');

// when you really need the value in code
const text = await page.getByRole('status').textContent();
const value = await page.getByLabel('Email').inputValue();
const href = await page.getByRole('link', { name: 'Docs' }).getAttribute('href');
const all = await page.getByRole('listitem').allTextContents();
```

Be careful with `isVisible()`, `isChecked()` and similar methods. They return the state right now and do **not** wait, so an assertion such as `await expect(locator).toBeVisible()` is almost always the better choice.
### 3.10. Putting it together

A realistic test using several actions:

```ts
import { test, expect } from '@playwright/test';

test('user can add and complete a todo', async ({ page }) => {
  await page.goto('https://demo.playwright.dev/todomvc');

  const input = page.getByPlaceholder('What needs to be done?');
  await input.fill('Buy milk');
  await input.press('Enter');

  const todo = page.getByRole('listitem').filter({ hasText: 'Buy milk' });
  await todo.getByRole('checkbox').check();

  await expect(todo).toHaveClass(/completed/);
  await page.getByRole('link', { name: 'Completed' }).click();
  await expect(page.getByRole('listitem')).toHaveCount(1);
});
```

>[!Important] Common mistakes
>1. Forgetting `await` on an action.
>2. Using `waitForTimeout` instead of letting auto-waiting and assertions do the job.
>3. Overusing `force: true` to silence an error you should understand.
>4. Using `click()` on checkboxes instead of `check()`.
>5. Using `pressSequentially` for ordinary inputs where `fill` is enough.
>6. Triggering a download or file chooser before registering the event promise.
>7.  Reading values with `isVisible()` and checking them manually instead of using `expect`.

### Group 3 practice

Use the public practice site https://the-internet.herokuapp.com and write one test for each page.

1. **Checkboxes:** check one, uncheck the other, assert both states.
2. **Dropdown:** select an option by value, then by label, and assert the selection.
3. **Hovers:** hover each image and assert the caption appears.
4. **Key presses:** press several keys and assert the text the page shows.
5. **File upload:** upload a small file and assert the confirmation text.
6. **File download:** download a file and assert its suggested filename.
7. **Drag and drop:** drag column A to column B and assert the header order changed. If `dragTo` fails, try the mouse approach.

### Group 3 project

Automate a complete shopping or form flow on a public demo site of your choice.

- Fill a multi-field form using `fill`, `selectOption`, `check` and `setChecked`.
- Include one hover step and one keyboard shortcut.
- Include either a file upload or a download.
- Use only role, label or text locators from Group 2.
- Finish with `expect` assertions, and use no `waitForTimeout`.

>[!important] Self-check
>1. What are actionability checks and why do they matter?
>2. What is the difference between `fill`, `pressSequentially` and `press`?
>3. Why use `check()` instead of `click()` for a checkbox?
>4. How do you select a dropdown option by label?
>5. Why must the download promise be created before the click?
>6. When is `force: true` acceptable?
>7. Why is `expect(locator).toBeVisible()` better than `locator.isVisible()`?

## 4.Assertion & Waiting
### 4.1. Two kinds of assertions

Every check in Playwright starts with **`expect`**, but there are two very different families.

⇒ **Web-first assertions** (also called auto-retrying) are asynchronous. They take a locator or a page, and keep re-checking until the condition is true or the timeout ends.
```ts
await expect(page.getByRole('status')).toHaveText('Saved');
await expect(page).toHaveURL(/dashboard/);
```

**Generic assertions** are *synchronous* and check a plain value once.(**No Retry**)

```ts
const prices = [10, 20, 30];
expect(prices).toHaveLength(3);
expect(prices[0]).toBeLessThan(15);
expect(user.name).toBe('Asha');
```

**The rule:** whenever the thing you check lives in the browser, use a web-first assertion on the locator. Do not pull the value out first.

```ts
// Bad: reads once, can fail if the page is still updating
expect(await page.getByRole('status').textContent()).toBe('Saved');
expect(await button.isVisible()).toBe(true);

// Good: waits and retries
await expect(page.getByRole('status')).toHaveText('Saved');
await expect(button).toBeVisible();
```

Web-first assertions need `await`. Generic ones do not.

### 4.2. The assertions you will use most

**On Locator**

| Matcher                                          | Checks                                         |
| ------------------------------------------------ | ---------------------------------------------- |
| `toBeVisible()`, `toBeHidden()`                  | Shown or not shown                             |
| `toBeAttached()`                                 | Exists in the DOM                              |
| `toBeEnabled()`, `toBeDisabled()`                | Interactive state                              |
| `toBeChecked()`                                  | Checkbox or radio is checked                   |
| `toBeEditable()`, `toBeEmpty()`, `toBeFocused()` | Input state                                    |
| `toHaveText(text or regex)`                      | The full text matches                          |
| `toContainText(text)`                            | The text contains the substring                |
| `toHaveValue(value)`                             | An input's current value                       |
| `toHaveAttribute(name, value)`                   | An attribute such as `href` or `aria-expanded` |
| `toHaveClass(regex)`                             | CSS class                                      |
| `toHaveCount(n)`                                 | How many elements match                        |
| `toBeInViewport()`                               | Element is on screen                           |

**On the page.** `toHaveTitle(...)` and `toHaveURL(...)`.

**On API responses.** `toBeOK()` for a status in the 200 range.

**On lists.** Pass an array to compare all items at once:

```ts
await expect(page.getByRole('listitem')).toHaveText(['Buy milk', 'Walk dog', 'Read']);
```

**Negation.** Add `.not` to flip any matcher: `await expect(dialog).not.toBeVisible()`. Prefer the direct opposite when it exists, such as `toBeHidden()`.

**Text matching options.**

```ts
await expect(heading).toHaveText('Welcome', { ignoreCase: true });
await expect(heading).toHaveText(/welcome, \w+/i);          // regex
await expect(heading).toContainText('Welcome');            // substring
```

Remember: `toHaveText` matches the whole text (after normalizing whitespace), `toContainText` matches part of it.
### 4.3. Custom messages and per-assertion timeouts

```ts
await expect(page.getByRole('button', { name: 'Pay' }), 'Pay button should appear after address step').toBeVisible();

await expect(page.getByText('Report ready')).toBeVisible({ timeout: 30_000 });   // slow report
```

A custom message makes the failure output much easier to read, especially on CI. Raise the timeout only for the specific step that is legitimately slow.
### 4.4. Soft assertions

By default a failed `expect` stops the test. A soft assertion records the failure and lets the test continue, so one run can report several problems.

```ts
await expect.soft(page.getByTestId('name')).toHaveText('Asha');
await expect.soft(page.getByTestId('role')).toHaveText('Admin');
await expect.soft(page.getByTestId('city')).toHaveText('Bengaluru');
// the test is marked failed at the end if any soft assertion failed
```

Good for checking many independent fields on one screen. Do not use them when the next step depends on the result, because the test would continue on a broken page.
### 4.5. Polling and retrying blocks

Sometimes the value is not a locator, for example an API result that changes after a background job.

**`expect.poll`** repeats a function until the value matches.

```ts
await expect.poll(async () => {
  const response = await page.request.get('/api/orders/1001');
  return (await response.json()).status;
}, { timeout: 20_000, intervals: [500, 1000, 2000] }).toBe('shipped');
```

**`expect(...).toPass()`** repeats a whole block of code until nothing throws.

```ts
await expect(async () => {
  await page.reload();
  await expect(page.getByText('Processed')).toBeVisible({ timeout: 1000 });
}).toPass({ timeout: 30_000 });
```

These are the correct replacements for hand-written loops with sleeps.

### 4.6. Auto-waiting: what Playwright already does for you

You learned in Group 3 that actions wait for actionability. Combine that with retrying assertions and most pages need no extra waiting at all.

```ts
await page.getByRole('button', { name: 'Load report' }).click();   // waits until clickable
await expect(page.getByRole('table')).toBeVisible();               // waits until the table appears
await expect(page.getByRole('row')).toHaveCount(10);               // waits until all rows load
```

Think in outcomes: after each action, assert the result you expect to see. That assertion is also your wait.
### 4.7. Explicit waits for special cases

Use these only when no visible outcome can be asserted.

```ts
await page.waitForURL('**/checkout');                        // navigation you triggered
await page.getByRole('progressbar').waitFor({ state: 'hidden' });   // spinner disappears

const responsePromise = page.waitForResponse(r => r.url().includes('/api/search') && r.ok());
await page.getByRole('button', { name: 'Search' }).click();
const response = await responsePromise;                    // promise first, action second
```

`locator.waitFor({ state })` accepts `attached`, `detached`, `visible` and `hidden`.

**Avoid these.**

- `page.waitForTimeout(3000)`: a fixed sleep. It is slow when the page is fast and flaky when the page is slow. Use it only for temporary debugging.
- `page.waitForLoadState('networkidle')`: discouraged because modern pages keep making background requests. Assert on a real element instead.
- `page.waitForSelector(...)`: the older style. Use a locator with `waitFor` or an assertion.
### 4.8. Timeouts

Playwright has several separate timeouts, which is why error messages say exactly what timed out.

| Timeout | Default | Set with |
| --- | --- | --- |
| Test timeout | 30 seconds | `timeout` in config, or `test.setTimeout(ms)` |
| Assertion timeout | 5 seconds | `expect: { timeout }` in config, or per assertion |
| Action timeout | no limit (bounded by test timeout) | `use: { actionTimeout }` |
| Navigation timeout | no limit (bounded by test timeout) | `use: { navigationTimeout }` |
| Whole run | no limit | `globalTimeout` in config |

```ts
export default defineConfig({
  timeout: 45_000,
  expect: { timeout: 8_000 },
  use: { actionTimeout: 15_000, navigationTimeout: 30_000 },
});
```

In a single test:

```ts
test('long export', async ({ page }) => {
  test.setTimeout(120_000);   // this test only
  // or: test.slow();         // triples the timeout for this test
});
```

**Guideline:** keep global timeouts modest. If tests need very long timeouts everywhere, the app or the environment has a problem that waiting will not fix.
### 4.9. Reading failure messages

A failed web-first assertion prints:

- the matcher and locator,
- **Expected** and **Received** values,
- a **Call log** showing each retry and what the element looked like,
- the file and line of the assertion.

Read the call log first. It tells you whether the locator found nothing, found several elements, or found the element in the wrong state.
### 4.10. Which tool for which situation

| Situation | Use |
| --- | --- |
| Check something visible on the page | Web-first assertion on a locator |
| Check a plain value in your code | Generic `expect(value)` |
| Check many fields without stopping | `expect.soft` |
| Wait for data from an API or job | `expect.poll` |
| Retry a whole block of steps | `toPass` |
| Wait for a spinner to vanish | `locator.waitFor({ state: 'hidden' })` or `toBeHidden()` |
| Wait for a specific network call | `waitForResponse`, with the promise created first |
| Test is legitimately slow | `test.slow()` or a targeted timeout |

>[!important] Common mistakes
>1. Extracting a value, then asserting with a generic matcher.
>2. Forgetting `await` before a web-first assertion. The test may pass without checking anything.
>3. Using `waitForTimeout` to hide a timing issue.
>4. Increasing every timeout instead of finding the root cause.
>5. Writing soft assertions where later steps depend on the result.
>6. Asserting too early in a way that passes by accident, such as checking an element is visible when it was visible before the action too. Assert the **new** state.

### Group 4 practice

Use https://the-internet.herokuapp.com.

1. **Dynamic loading** (`/dynamic_loading/1` and `/2`): click Start and assert the finished text appears, with no sleeps.
2. **Dynamic controls** (`/dynamic_controls`): remove the checkbox, assert it is gone, enable the input, assert it is editable.
3. **Add and remove elements:** add five buttons, assert the count with `toHaveCount`, remove two, assert again.
4. Use `toHaveText` with an array to check a whole list in one assertion.
5. Add a custom message to one assertion and force it to fail to see the output.
6. Break a test on purpose by lowering the assertion timeout, then read the call log.

### Group 4 project

Harden your Group 3 project.

- Remove every `waitForTimeout` and replace it with an assertion on the expected outcome.
- Add soft assertions for a block of independent fields.
- Use `expect.poll` or `toPass` for one asynchronous result.
- Set sensible timeouts in the config and one `test.slow()` where needed.
- Run it ten times with `--repeat-each=10` to check it is stable.

>[!Important] Self-check
>1. What makes an assertion web-first, and why is it better?
>2. Why is `expect(await locator.isVisible()).toBe(true)` a bad pattern?
>3. What is the difference between `toHaveText` and `toContainText`?
>4. When do you use `expect.soft`, and when not?
>5. How do `expect.poll` and `toPass` differ?
>6. Why avoid `waitForTimeout` and `networkidle`?
>7. What are the default test and assertion timeouts, and how do you change them?


## 5. Test Structure
### 5.1. How a test file is organized

A spec file is a list of tests, optionally grouped with `test.describe`, with hooks for shared setup.

```ts
import { test, expect } from '@playwright/test';

test.describe('Todo list', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('https://demo.playwright.dev/todomvc');
  });

  test('adds a todo', async ({ page }) => { /* ... */ });
  test('completes a todo', async ({ page }) => { /* ... */ });
});
```

**Folder layout that scales.** Group by feature, not by type of test.

```
tests/
  auth/
    login.spec.ts
    logout.spec.ts
  cart/
    add-to-cart.spec.ts
    checkout.spec.ts
  data/            # JSON test data
```

**Naming.** File names end in `.spec.ts`. Test names are full sentences about behavior, such as `shows an error for a wrong password`, not `test1`. Names must be unique within a file.

### 5.2. Hooks
Hooks run setup and cleanup code around your tests.

| Hook | Runs | Typical use |
| --- | --- | --- |
| `test.beforeEach` | Before every test in scope | Navigate to the start page, log in |
| `test.afterEach` | After every test in scope | Clean up data, capture extra info on failure |
| `test.beforeAll` | Once per worker before the first test in scope | Expensive one-time setup |
| `test.afterAll` | Once per worker after the last test in scope | One-time cleanup |

```ts
test.beforeEach(async ({ page }) => {
  await page.goto('/cart');
});

test.afterEach(async ({ page }, testInfo) => {
  if (testInfo.status !== testInfo.expectedStatus) {
    console.log(`${testInfo.title} failed at ${page.url()}`);
  }
});
```

**Important points:**
- Hooks apply to the file, or only to the `describe` block they sit in.
- `beforeEach` and `afterEach` receive the same fixtures as tests, including `page`.
- `beforeAll` and `afterAll` run once **per worker process**, so with parallel execution they may run more than once. They cannot receive `page`, because there is no single test page. Use `browser` if you need one.
- Prefer `beforeEach`. Shared state set in `beforeAll` is the main cause of tests that depend on each other.
- Keep hooks short. If a hook grows large, move the logic into a fixture or helper (Group 6).

### 5.3. test.step: readable reports

Steps group actions under a name. They appear in the HTML report, the trace and error output.

```ts
test('user completes checkout', async ({ page }) => {
  await test.step('Add product to cart', async () => {
    await page.goto('/products');
    await page.getByRole('button', { name: 'Add to cart' }).first().click();
  });

  await test.step('Enter shipping details', async () => {
    await page.getByLabel('Address').fill('12 MG Road');
    await page.getByRole('button', { name: 'Continue' }).click();
  });

  await test.step('Confirm order', async () => {
    await page.getByRole('button', { name: 'Place order' }).click();
    await expect(page.getByRole('heading', { name: 'Thank you' })).toBeVisible();
  });
});
```

When a test fails, the report shows exactly which step failed. Steps can also return values. Use them for long, multi-stage flows, not for every single line.
### 5.4. Annotations: skip, fixme, fail, slow, only

```ts
test.skip('feature not released yet', async ({ page }) => { /* not run */ });
test.fixme('broken after redesign', async ({ page }) => { /* not run, to be fixed */ });

test('conditional skip', async ({ page, browserName }) => {
  test.skip(browserName === 'webkit', 'Known issue with date picker in WebKit');
  // ...
});

test('expected to fail for now', async ({ page }) => {
  test.fail();            // the run passes only if this test fails
});

test('large export', async ({ page }) => {
  test.slow();            // triples the test timeout
});
```

| Annotation | Meaning |
| --- | --- |
| `test.skip` | Do not run, optionally with a condition and reason |
| `test.fixme` | Do not run because it is known broken and needs fixing |
| `test.fail` | Run, and expect it to fail. Alerts you when it starts passing |
| `test.slow` | Triple the timeout |
| `test.only` | Run only this test. **Never commit it** |

Always give a reason for a skip. Set `forbidOnly: !!process.env.CI` in your config so a stray `test.only` fails the CI run.

**Custom annotations** add metadata to the report, such as a ticket link:

```ts
test('refund works', {
  annotation: { type: 'issue', description: 'https://example.com/browse/SHOP-142' },
}, async ({ page }) => { /* ... */ });
```

### 5.5. Tags

Tags let you run slices of the suite, such as a quick smoke set before every merge.

```ts
test('user can log in', { tag: '@smoke' }, async ({ page }) => { /* ... */ });
test('admin can export users', { tag: ['@regression', '@admin'] }, async ({ page }) => { /* ... */ });

test.describe('Checkout', { tag: '@checkout' }, () => {
  test('pays by card', async ({ page }) => { /* ... */ });
});
```

Run them with `--grep` and `--grep-invert`:

```bash
npx playwright test --grep @smoke
npx playwright test --grep '@smoke|@checkout'
npx playwright test --grep-invert @slow
```

Keep a small, stable tag vocabulary: `@smoke`, `@regression`, `@slow`, plus feature tags. Document it in your README.

### 5.6. Parameterized (data-driven) tests

Generate several tests from data. Each test needs a unique title.

```ts
const users = [
  { role: 'admin', email: 'admin@example.com', landing: /admin/ },
  { role: 'customer', email: 'cust@example.com', landing: /account/ },
];

for (const user of users) {
  test(`login lands on the right page for ${user.role}`, async ({ page }) => {
    await page.goto('/login');
    await page.getByLabel('Email').fill(user.email);
    await page.getByLabel('Password').fill(process.env.TEST_PASSWORD!);
    await page.getByRole('button', { name: 'Sign in' }).click();
    await expect(page).toHaveURL(user.landing);
  });
}
```

**Data from a JSON file.** Keep `"resolveJsonModule": true` in tsconfig, then:

```ts
import users from './data/users.json';
```

TypeScript helps here: give the data an interface (Phase 1) so a missing field is caught before the run.

Never store real passwords in test data files. Read secrets from environment variables.

### 5.7. Built-in fixtures

A **fixture** is something Playwright prepares for a test and passes in through the argument. Only fixtures you list are created.

| Fixture | What it is |
| --- | --- |
| `page` | A fresh browser page, isolated for this test |
| `context` | The browser context holding the page, with its own cookies and storage |
| `browser` | The shared browser instance, for advanced cases such as opening a second context |
| `browserName` | `'chromium'`, `'firefox'` or `'webkit'` |
| `request` | An API client for HTTP calls, used in Group 7 |

**Test isolation.** Each test gets a brand new context, so cookies, local storage and sessions never leak between tests. This is why tests can run in parallel and in any order.

**Extra information about the running test** comes from `testInfo`, available as a second argument in tests and hooks: its title, status, project name, output path and retry count.

```ts
test('attach a note', async ({ page }, testInfo) => {
  await testInfo.attach('note', { body: 'checked on staging', contentType: 'text/plain' });
});
```

**Per-file or per-block options** with `test.use`:

```ts
test.use({ viewport: { width: 390, height: 844 }, locale: 'en-IN' });
```

**A preview of custom fixtures.** In Group 6 you will create your own with `test.extend`, for example a `loginPage` object or a pre-logged-in page, and use them exactly like `page`.

### 5.8. Controlling execution mode

By default, tests in different files run in parallel, and tests inside one file run one after another in a single worker. With `fullyParallel: true` in the config, tests in a file run in parallel too.

```ts
test.describe.configure({ mode: 'parallel' });                // this block runs in parallel
test.describe.configure({ mode: 'serial' });                  // run in order, stop after a failure
test.describe.configure({ retries: 2, timeout: 60_000 });
```

Use `serial` rarely, because it couples tests together. Prefer independent tests where each one sets up what it needs.

### 5.9. Principles for good structure

- **Independent:** any test can run alone, in any order.
- **Focused:** one behavior per test, with a clear name.
- **Arrange, act, assert:** keep these three parts visible.
- **DRY where it helps:** use hooks, helpers and fixtures for repeated setup, but do not hide the important actions of the test.
- **Setup through the fastest path:** log in or create data through an API or saved session, not by clicking through the UI in every test (Groups 6 and 7).

>[!Important] Common mistakes
>1. Committing `test.only` or leaving skipped tests with no reason.
>2. Tests that depend on the order or on data created by an earlier test.
>3. Using `beforeAll` to hold a shared `page`.
>4. Giving two tests the same title.
>5. One giant test that checks ten behaviors, so a failure is hard to understand.
>6. Tags with random names that nobody remembers.

### Group 5 practice

Use https://demo.playwright.dev/todomvc.

1. Create `tests/todo/todo.spec.ts` with a `describe` block and a `beforeEach` that opens the app.
2. Write four tests: add, complete, delete, and filter by Active.
3. Wrap the longest test in two or three `test.step` calls and view them in the HTML report.
4. Tag one test `@smoke` and run only it with `--grep @smoke`.
5. Write a data-driven group that adds each todo from an array and asserts it appears.
6. Add a conditional `test.skip` for one browser with a clear reason, then run all three browsers.

### Group 5 project

Restructure your earlier projects into a clean suite.

- Folder per feature, one spec file per behavior area.
- A `beforeEach` for navigation, and no test depending on another.
- Steps in every flow longer than five actions.
- Tags: `@smoke` on 3 to 5 key tests, and `@regression` on the rest.
- At least one data-driven test.
- `forbidOnly` enabled in the config.
- Add npm scripts: `test:smoke` and `test:regression`.

>[!important] Self-check
>1. What is the difference between `beforeEach` and `beforeAll`, and which should you prefer?
>2. Why can `beforeAll` not receive `page`?
>3. What does each annotation do: skip, fixme, fail, slow, only?
>4. How do you run only tests with a given tag?
>5. How do you create data-driven tests, and why must titles be unique?
>6. What is a fixture, and what guarantees test isolation?
>7. When is `serial` mode appropriate?


## 6. Architecture

### 6.1. The problem architecture solves

Without structure, the same locators and steps get copied into every test. When one button changes, you edit thirty files. The fix is layers:

- **Tests** describe behavior in plain, readable steps.
- **Page objects and components** know how to find and use elements.
- **Fixtures** create and hand those objects to tests, and handle setup and cleanup.
- **Utilities and data** supply configuration, test data and helpers.

TypeScript carries this design: classes (Phase 1), interfaces and generics all appear in this group.

### 6.2. Page Object Model (POM)

A **page object** is a class that represents one page (or one major area) of the application. It holds that page's locators and exposes methods for what a user can do there.

```ts
// pages/login.page.ts
import { type Locator, type Page } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly signInButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.signInButton = page.getByRole('button', { name: 'Sign in' });
    this.errorMessage = page.getByRole('alert');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.signInButton.click();
  }
}
```

Used in a test:

```ts
test('shows an error for a wrong password', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('asha@example.com', 'wrong');
  await expect(loginPage.errorMessage).toHaveText('Invalid credentials');
});
```

**Design rules for page objects.**

- One class per page or major screen, named after it: `LoginPage`, `CartPage`.
- Locators are `readonly` properties, defined once, with clear names.
- Methods describe **user intent** (`login`, `addToCart`), not low-level clicks.
- Keep assertions mostly in the test, where the expected behavior is visible. Small convenience checks such as `expectLoaded()` are fine.
- No sleeps, no test data, no test framework logic inside page objects.
- Methods that move to another page can return the next page object.

```ts
async login(email: string, password: string): Promise<DashboardPage> {
  // ...fill and click...
  return new DashboardPage(this.page);
}
```

- Avoid deep inheritance. A tiny `BasePage` for shared helpers is acceptable, but prefer composition.

### 6.3. Component objects

Repeated pieces of UI, such as a header, a modal or a data table, get their own class, built from a **root locator**.

```ts
// components/header.component.ts
import { type Locator, type Page } from '@playwright/test';

export class Header {
  private readonly root: Locator;
  constructor(page: Page) {
    this.root = page.getByRole('banner');
  }
  async search(term: string) {
    await this.root.getByRole('searchbox').fill(term);
    await this.root.getByRole('searchbox').press('Enter');
  }
  async openCart() {
    await this.root.getByRole('link', { name: 'Cart' }).click();
  }
}
```

A page object can then own components: `this.header = new Header(page)`. Scoping locators under a root also avoids matching the wrong element on a busy page.

### 6.4. Custom fixtures with test.extend

Creating page objects by hand in every test is repetitive. A **custom fixture** builds them for you, just like the built-in `page`.

```ts
// fixtures/index.ts
import { test as base, expect } from '@playwright/test';
import { LoginPage } from '../pages/login.page';
import { CartPage } from '../pages/cart.page';

type Pages = {
  loginPage: LoginPage;
  cartPage: CartPage;
};

export const test = base.extend<Pages>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  cartPage: async ({ page }, use) => {
    await use(new CartPage(page));
  },
});

export { expect };
```

In tests, import from your fixtures file instead of `@playwright/test`:

```ts
import { test, expect } from '../fixtures';

test('login error', async ({ loginPage }) => {
  await loginPage.goto();
  await loginPage.login('asha@example.com', 'wrong');
  await expect(loginPage.errorMessage).toBeVisible();
});
```

**How fixtures work.** Code before `await use(...)` is **setup**. The value passed to `use` goes to the test. Code after `use` is **teardown**, which runs even if the test fails.

```ts
export const test = base.extend<{ product: Product }>({
  product: async ({ request }, use) => {
    const created = await createProductViaApi(request);   // setup
    await use(created);                                    // test runs here
    await deleteProductViaApi(request, created.id);        // teardown
  },
});
```

This is the clean way to create and clean up test data, replacing messy `beforeEach` and `afterEach` pairs.

**Useful fixture features.**

| Feature | Syntax | Use |
| --- | --- | --- |
| Automatic fixture | `[async ({ page }, use) => {...}, { auto: true }]` | Runs for every test even if not requested |
| Option fixture | `[defaultValue, { option: true }]` | Configurable per project or file with `test.use` |
| Worker scope | `{ scope: 'worker' }` | Create once per worker, for expensive resources |
| Combine fixture sets | `mergeTests(a, b)` | Compose fixtures from several files |

Fixtures are created only when a test asks for them, and they can depend on each other, so a `cartPage` fixture can use a `loggedInPage` fixture.

### 6.5. Test data

Good test data is **unique, explicit and typed**.

```ts
// utils/data-factory.ts
import { randomUUID } from 'crypto';

export interface NewUser {
  name: string;
  email: string;
  password: string;
}

export function buildUser(overrides: Partial<NewUser> = {}): NewUser {
  const id = randomUUID().slice(0, 8);
  return {
    name: `Test User ${id}`,
    email: `user.${id}@example.com`,
    password: process.env.TEST_PASSWORD ?? 'ChangeMe123!',
    ...overrides,
  };
}
```

- **Factories** create valid defaults, and tests override only what matters: `buildUser({ name: '' })` for a validation test.
- `Partial<T>` (a utility type from Phase 1) makes overrides easy and type safe.
- Use unique values (ids, timestamps) so parallel tests and reruns do not collide.
- For realistic fake data, the `@faker-js/faker` package is a popular option.
- Static data such as a fixed list of products can live in typed JSON files.
- Prefer creating data through an API in a fixture, not through the UI.

### 6.6. Environment configuration

The same tests should run against dev, staging and other environments without code changes.

**Step 1.** Install dotenv: `npm install -D dotenv`.

**Step 2.** Create one file per environment, for example `.env.dev` and `.env.staging`:

```
BASE_URL=https://staging.example.com
TEST_USER_EMAIL=qa.user@example.com
TEST_PASSWORD=...
```

**Step 3.** Load the right one in `playwright.config.ts`:

```ts
import { defineConfig } from '@playwright/test';
import dotenv from 'dotenv';
import path from 'path';

dotenv.config({ path: path.resolve(__dirname, `.env.${process.env.TEST_ENV ?? 'dev'}`) });

export default defineConfig({
  use: { baseURL: process.env.BASE_URL },
});
```

**Step 4.** Choose the environment when running:

```bash
TEST_ENV=staging npx playwright test
```

On Windows PowerShell set the variable first: `$env:TEST_ENV='staging'; npx playwright test`.

**A typed helper** fails early with a clear message instead of passing `undefined` into a test:

```ts
// utils/env.ts
export function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing environment variable: ${name}`);
  return value;
}
```

**Secrets.** Never commit `.env` files with real credentials. Add them to `.gitignore`, commit an `.env.example` with placeholder values, and use your CI system's secret store in pipelines.

### 6.7. Reusing login with storageState

Logging in through the UI before every test is slow. Log in once, save the session, and reuse it. The saved file holds cookies and local storage.

**Setup file** (runs once before the real tests):

```ts
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';

const authFile = 'playwright/.auth/user.json';

setup('authenticate', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!);
  await page.getByLabel('Password').fill(process.env.TEST_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
  await page.context().storageState({ path: authFile });
});
```

**Config** makes the setup a project that other projects depend on:

```ts
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/user.json' },
    dependencies: ['setup'],
  },
],
```

Now every test in `chromium` starts already logged in. Add `playwright/.auth/` to `.gitignore`, because the file contains session secrets.

**Tests that need a logged-out state** (such as the login page itself) opt out:

```ts
test.use({ storageState: { cookies: [], origins: [] } });
```

**Several roles.** Create one setup per role (`admin.json`, `customer.json`) and choose per file or project with `test.use({ storageState: ... })`.

**Faster still.** If the app has a login API, call it with the `request` fixture in the setup file and save the state, skipping the UI entirely (Group 7).

### 6.8. Constants, helpers and typed utilities

```ts
// utils/routes.ts
export const ROUTES = {
  login: '/login',
  cart: '/cart',
  checkout: '/checkout',
} as const;
```

- `as const` keeps exact literal types, so typos are caught by the compiler.
- Put pure helpers (date formatting, price parsing) in `utils/` and unit test them if they have logic.
- Keep helpers free of Playwright waits and assertions unless they are clearly named for that.

### 6.9. Recommended folder structure

```
project/
  playwright.config.ts
  .env.example
  .gitignore
  pages/
    login.page.ts
    cart.page.ts
  components/
    header.component.ts
  fixtures/
    index.ts
  utils/
    env.ts
    data-factory.ts
    routes.ts
  tests/
    auth.setup.ts
    auth/
      login.spec.ts
    cart/
      cart.spec.ts
  playwright/.auth/        # generated, not committed
```

>[!important] Anti-patterns to avoid
>1. A giant page object that models the whole site. Split by page and component.
>2. Page objects that contain test assertions for everything, hiding what the test verifies.
>3. Wrapping every Playwright call in a custom method with no added meaning.
>4. Locators repeated in tests instead of the page object.
>5. Shared mutable data between tests.
>6. Hard-coded URLs, credentials and environment names in test files.
>7. Over-engineering early. Start simple and introduce a layer when duplication appears.

### Group 6 practice

Use the public demo shop https://www.saucedemo.com. It publishes its own demo username and password on the login page, and in a real project you would still read credentials from environment variables.

1. Create `LoginPage` and `InventoryPage` classes with locators and methods.
2. Write a login test using them.
3. Build a `fixtures/index.ts` file that provides both page objects.
4. Add `.env.dev` with `BASE_URL` and credentials, load it in the config, and add `.env.example`.
5. Create an `auth.setup.ts` that logs in once and saves `storageState`.
6. Write two tests that start already logged in, then one that opts out to test the login form.
7. Add a `buildUser` style factory for any data your tests create.

### Group 6 project

Refactor your Group 5 suite into a layered framework.
- At least three page objects and one component object.
- A fixtures file that provides every page object.
- One data-creating fixture with teardown after `use`.
- Environment files for two environments, selected with `TEST_ENV`.
- Login reuse with `storageState`, with the auth file ignored by git.
- A README section that explains the folder structure and how to run each environment.
- No locator appears twice anywhere in the project.

>[!Note] Self-check
>1. What problem does the Page Object Model solve, and what should a page object not contain?
>2. How is a component object different from a page object?
>3. What do setup and teardown mean inside a custom fixture?
>4. Why is creating test data in a fixture better than in `beforeEach`?
>5. How do you run the same tests against two environments?
>6. How does `storageState` speed up tests, and what must you keep out of git?
>7. Name three anti-patterns in framework design.

When these feel easy, move on to Group 7: Beyond the UI.

## 7. Beyond UI

### 7.1. API testing with the request fixture

Playwright can send HTTP requests directly, with no browser page involved. The built-in `request` fixture gives you an API client.

```ts
import { test, expect } from '@playwright/test';

test('create a post', async ({ request }) => {
  const response = await request.post('https://jsonplaceholder.typicode.com/posts', {
    data: { title: 'hello', body: 'world', userId: 1 },
  });

  expect(response.status()).toBe(201);
  const body = await response.json();
  expect(body).toMatchObject({ title: 'hello', userId: 1 });
});
```

**Methods:** `get`, `post`, `put`, `patch`, `delete`, `head`, `fetch`.

**Common options.**

| Option | Purpose |
| --- | --- |
| `data` | JSON body (objects are serialized for you) |
| `form` | URL-encoded form body |
| `multipart` | File uploads and mixed form data |
| `params` | Query string values |
| `headers` | Extra headers such as `Authorization` |
| `failOnStatusCode` | Throw automatically on 4xx and 5xx |

**Reading responses.**

```ts
response.ok();            // true for 200 to 299
response.status();        // number
await response.json();    // parsed body
await response.text();    // raw body
response.headers();       // header object
await expect(response).toBeOK();   // retrying assertion for a 2xx status
```

**Typed responses.** Use an interface from Phase 1 so mistakes show up in the editor.

```ts
interface Post { id: number; title: string; body: string; userId: number }
const post = (await response.json()) as Post;
expect(post.id).toBeGreaterThan(0);
```

**Base URL and headers for all calls** go in the config. They apply to the `request` fixture too.

```ts
use: {
  baseURL: 'https://api.example.com',
  extraHTTPHeaders: { Authorization: `Bearer ${process.env.API_TOKEN}` },
},
```

Then calls become short: `await request.get('/orders/1001')`.

**Typical API checks.** Status code, response body fields, response headers, schema or required fields, error responses for bad input (400, 401, 404), and response time at a coarse level.

**Hybrid tests** mix API and UI. Create data by API (fast), verify it in the UI, and clean it up by API.

```ts
test('new order appears in the list', async ({ page, request }) => {
  const res = await request.post('/api/orders', { data: { item: 'Mouse', qty: 1 } });
  const order = await res.json();

  await page.goto('/orders');
  await expect(page.getByRole('row', { name: new RegExp(order.id) })).toBeVisible();

  await request.delete(`/api/orders/${order.id}`);
});
```

`page.request` shares cookies with the browser context, so an API login can authenticate the page too. Move steps like this into fixtures with teardown (Group 6).

### 7.2. Network interception and mocking

With `page.route` you decide what happens to matching requests. Register the route **before** the action that triggers the request.

**Mock a response** to test how the UI handles any data, without touching the backend:

```ts
test('shows an empty state when there are no products', async ({ page }) => {
  await page.route('**/api/products', route =>
    route.fulfill({ status: 200, json: [] })
  );
  await page.goto('/products');
  await expect(page.getByText('No products found')).toBeVisible();
});

test('shows an error banner when the server fails', async ({ page }) => {
  await page.route('**/api/products', route =>
    route.fulfill({ status: 500, json: { message: 'Server error' } })
  );
  await page.goto('/products');
  await expect(page.getByRole('alert')).toContainText('try again');
});
```

**Modify a real response.** Fetch the real one, change it, then send it on:

```ts
await page.route('**/api/products', async route => {
  const response = await route.fetch();
  const products = await response.json();
  products.push({ id: 999, name: 'Test product', price: 1 });
  await route.fulfill({ response, json: products });
});
```

**Other route actions.**

| Call | Effect |
| --- | --- |
| `route.fulfill({...})` | Respond with your own data |
| `route.continue({ headers })` | Let it through, optionally modifying it |
| `route.abort()` | Fail the request, for example to simulate being offline |
| `route.fetch()` | Make the real request so you can inspect or modify it |

**URL patterns.** Globs (`**/api/*`), regular expressions, or a predicate function. Use `context.route` to cover every page in a context, and `page.unroute` to remove a rule.

**Watching traffic without changing it.**

```ts
const requestPromise = page.waitForRequest('**/api/checkout');
await page.getByRole('button', { name: 'Pay' }).click();
const request = await requestPromise;
expect(request.postDataJSON()).toMatchObject({ method: 'card' });
```

Playwright can also replay recorded traffic from a HAR file with `page.routeFromHAR`, which is useful for stable demos of complex backends.

**When to mock.** Error states and rare edge cases, slow or unreliable third parties, and data you cannot create easily. Keep some end-to-end tests against the real backend too, because mocks can drift from reality.

### 7.3. iFrames

Elements inside an iframe are not reachable from the main page locator. Use `frameLocator`.

```ts
const frame = page.frameLocator('iframe[title="Payment"]');
await frame.getByLabel('Card number').fill('4242 4242 4242 4242');
await frame.getByRole('button', { name: 'Pay' }).click();
```

- A frame locator behaves like a normal locator root, so `getByRole`, `getByLabel`, filtering and assertions all work inside it.
- Frames can be nested: `page.frameLocator('#outer').frameLocator('#inner')`.
- If an element is clearly visible but "not found", suspect an iframe first.

### 7.4. Shadow DOM

Web components hide their internals in shadow DOM. Playwright's locators, including CSS and the `getBy` family, **pierce open shadow roots automatically**, so usually nothing special is needed.

```ts
await page.getByRole('button', { name: 'Add' }).click();   // works inside open shadow DOM
```

Limits: XPath does not pierce shadow roots, and closed shadow roots cannot be reached by test code.

### 7.5. Tabs, popups and multiple users

**A link or button that opens a new tab or window:** start waiting for the popup first, then click.

```ts
const popupPromise = page.waitForEvent('popup');
await page.getByRole('link', { name: 'Terms and conditions' }).click();
const popup = await popupPromise;
await popup.waitForLoadState();
await expect(popup).toHaveTitle(/Terms/);
```

The `popup` is a normal `Page`, so every locator and assertion works on it. Use `context.waitForEvent('page')` when a page opens in any way, and `context.pages()` to list all open pages.

**Two users at once** (for example a chat between a customer and an agent) need separate browser contexts, because each context has its own session.

```ts
test('agent replies to a customer', async ({ browser }) => {
  const customerContext = await browser.newContext();
  const agentContext = await browser.newContext();
  const customer = await customerContext.newPage();
  const agent = await agentContext.newPage();

  await customer.goto('/chat');
  await agent.goto('/agent/inbox');
  // act as each user...

  await customerContext.close();
  await agentContext.close();
});
```

### 7.6. Dialogs: alert, confirm, prompt

Browser dialogs are handled with an event listener that must be registered **before** the action that opens them. Without a listener Playwright dismisses dialogs automatically.

```ts
page.once('dialog', async dialog => {
  expect(dialog.type()).toBe('confirm');
  expect(dialog.message()).toBe('Delete this item?');
  await dialog.accept();            // or dialog.dismiss(), or dialog.accept('text') for prompts
});
await page.getByRole('button', { name: 'Delete' }).click();
await expect(page.getByText('Item deleted')).toBeVisible();
```

Use `page.once` for a single dialog and `page.on` to handle every dialog. Custom in-page modals are normal elements, not dialogs. Find them with `getByRole('dialog')`.

### 7.7. Visual snapshots

Visual testing compares a screenshot to an approved baseline image.

```ts
await expect(page).toHaveScreenshot('home.png');
await expect(page.getByRole('main')).toHaveScreenshot('main-area.png');
```

**How it works.**

1. The first run has no baseline, so it fails and writes the image to a `*-snapshots` folder next to the spec file.
2. Review the image. If it is correct, commit it.
3. Later runs compare against it and fail with a visual diff if the page changed.
4. After an intended design change, update baselines: `npx playwright test --update-snapshots`.

**Options that reduce noise.**

```ts
await expect(page).toHaveScreenshot('dashboard.png', {
  fullPage: true,
  mask: [page.getByTestId('current-time'), page.locator('.ad-banner')],
  maxDiffPixelRatio: 0.01,
});
```

- `mask` blanks out dynamic regions such as dates and ads.
- `maxDiffPixels` and `maxDiffPixelRatio` allow tiny differences.
- Animations are disabled during screenshots by default.

**Important caveat.** Rendering differs by operating system, browser and fonts, so baselines are stored per project and platform. Generate and run them in the same environment, usually a Docker image or your CI machine, or you will get false failures.

Snapshots are best for stable, high-value pages and components, not for every screen. Recent Playwright versions also offer `toMatchAriaSnapshot` for comparing the accessibility tree structure as text.

### 7.8. Accessibility checks

The `@axe-core/playwright` package runs the axe engine on a page and reports violations such as missing labels or low contrast.

```bash
npm install -D @axe-core/playwright
```

```ts
import AxeBuilder from '@axe-core/playwright';

test('home page has no detectable accessibility violations', async ({ page }) => {
  await page.goto('/');
  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa'])
    .analyze();
  expect(results.violations).toEqual([]);
});
```

Builder options: `.include('#main')`, `.exclude('.third-party-widget')` and `.disableRules([...])` for known issues you track elsewhere.

Automated tools catch only part of the accessibility problems, so keep manual testing with a keyboard and screen reader in your process. The good news is that role-based locators from Group 2 already push you toward accessible markup.

### 7.9. Choosing the right tool

| Need | Use |
| --- | --- |
| Check a backend endpoint | `request` fixture |
| Fast data setup and cleanup | API calls inside fixtures |
| Test an error or empty state | `page.route` with `fulfill` |
| Simulate offline or failure | `route.abort()` |
| Content inside an iframe | `frameLocator` |
| New tab or window | `waitForEvent('popup')` |
| Two users at the same time | Two browser contexts |
| Confirm or alert box | `page.once('dialog', ...)` |
| Catch unintended visual changes | `toHaveScreenshot` |
| Catch common accessibility defects | axe-core |

>[!Important] Common mistakes
>1. Registering `page.route` or a dialog listener after the action that needs it.
>2. Mocking so much that no test exercises the real system.
>3. Skipping the `await` on `response.json()`.
>4. Sharing one context for two users and mixing their sessions.
>5. Committing visual baselines made on a different machine than CI.
>6. Screenshotting pages with dates, ads or animations without masking them.
>7. Treating a clean axe report as proof the site is accessible.

### Group 7 practice

1. **API:** against https://jsonplaceholder.typicode.com write tests for `GET /posts/1`, `GET /posts` (check the list length), and `POST /posts` (expect status 201 and the echoed title). Add a typed interface for the response.
2. **Mocking:** open https://demo.playwright.dev/api-mocking, mock the fruits API to return one custom fruit, and assert it is the only item displayed. Then mock a 500 response.
3. **iFrame:** on https://the-internet.herokuapp.com/iframe type into the editor inside the frame and assert the text.
4. **Popup:** on the same site open `/windows`, click the link, and assert the new page's heading.
5. **Dialogs:** on `/javascript_alerts` handle an alert, a confirm (accept and dismiss), and a prompt with text.
6. **Shadow DOM:** on `/shadowdom` assert text inside the shadow content using normal locators.
7. **Visual:** take a masked `toHaveScreenshot` of a stable page, change something, and read the diff.
8. **Accessibility:** run axe on a page and read the violations it lists.

### Group 7 project

Extend your Group 6 framework with a hybrid and resilient layer.

- An `api` helper or fixture that creates and deletes test data through the API.
- One hybrid test: API setup, UI verification, API cleanup.
- Two mocked-network tests: an empty state and a server error.
- One test that handles a popup or dialog.
- One visual snapshot test with a mask for dynamic content.
- One axe test in your smoke suite, tagged `@a11y`.

>[!Notes] Self-check
>1. How do you send a POST request with JSON and assert the status and body?
>2. Why must `page.route` be registered before the action?
>3. What is the difference between `route.fulfill`, `route.continue` and `route.abort`?
>4. How do you reach elements inside an iframe?
>5. How do you capture a popup opened by a click?
>6. When do you need a second browser context?
>7. Why do visual baselines differ across machines, and how do you avoid false failures?
>8. What can automated accessibility tools not tell you?

When these feel easy, move on to Group 8: Debug, scale and CI.

## 8. Debug, Scale & CI
### 8.1. Trace Viewer: your main debugging tool

A **trace** is a recording of a test run. It contains every action, a DOM snapshot before and after each step, network requests, console messages, the source line and the error. You can scrub through it like a video, but you can also inspect the real page at each moment.

**Turn tracing on in the config:**

```ts
use: {
  trace: 'on-first-retry',
},
```

| Value | Behavior |
| --- | --- |
| `'off'` | Never record |
| `'on'` | Record every test (heavy) |
| `'on-first-retry'` | Record only when a failed test is retried. A good default |
| `'retain-on-failure'` | Record every test, keep the trace only for failures |
| `'on-all-retries'` | Record on every retry |

For a one-off run: `npx playwright test --trace on`.

**Open a trace** from the HTML report (click the test, then the trace), or from the command line:

```bash
npx playwright show-trace test-results/some-test/trace.zip
```

**What to look at, in order.**

1. The error message and the failing action in the left timeline.
2. The **Before** and **After** snapshots: was the element there, covered or in a different state?
3. The **Locator** or **Source** tab to see exactly what the code asked for.
4. The **Network** tab for failed or slow requests, and the **Console** tab for page errors.

A trace file is self-contained, so you can attach it to a bug report or share it with a teammate.

**Screenshots and video** help on CI too:

```ts
use: {
  screenshot: 'only-on-failure',
  video: 'retain-on-failure',
}
```

### 8.2. UI mode, Inspector and other live debugging

| Tool | Start it with | Best for |
| --- | --- | --- |
| UI mode | `npx playwright test --ui` | Exploring and re-running tests with a time-travel view and watch mode |
| Inspector | `npx playwright test --debug` | Stepping through one test line by line, with a locator picker |
| `page.pause()` | Add it to the test | Stopping at an exact point to explore the page |
| VS Code | Testing panel, run with debug | Breakpoints, a live browser and a live trace |
| Headed run | `--headed` | Watching what happens |
| Slow motion | `use: { launchOptions: { slowMo: 500 } }` | Following fast interactions by eye |

To debug one test, narrow the run: `npx playwright test tests/cart.spec.ts:24 --project=chromium --debug` runs the test at line 24 in one browser.

**Capturing page problems in the log:**

```ts
page.on('console', msg => console.log(`[browser ${msg.type()}] ${msg.text()}`));
page.on('pageerror', error => console.log(`[page error] ${error.message}`));
```

**A method for any failing test.** Read the message. Open the trace. Reproduce the failure alone and headed. Form a theory. Change one thing. Run it many times.

### 8.3. Retries and flaky tests

A **flaky** test sometimes passes and sometimes fails with no code change.

```ts
retries: process.env.CI ? 2 : 0,
```

Playwright reports four outcomes: passed, failed, skipped and **flaky** (failed first, then passed on retry). Retries keep a pipeline from turning red over a random hiccup, but they also hide a problem if you ignore them. Treat every flaky result as a bug to understand.

**Common causes and cures.**

| Cause | Cure |
| --- | --- |
| Missing `await` | Add it, and turn on the `no-floating-promises` lint rule |
| Fixed sleeps | Assert the expected outcome instead (Group 4) |
| Locators that match changing elements | Use role and label locators, and scope them (Group 2) |
| Tests sharing data or order | Make each test create its own unique data (Group 6) |
| Acting before the app is ready | Wait on a visible state or a specific network response |
| Animations and transitions | Assert the final state, or disable animations in the test environment |
| Slow or overloaded environments | Fix the environment, then set realistic timeouts |
| Time and date dependence | Use fixed or relative test data, or mock the clock |

**Hunting a flaky test.**

```bash
npx playwright test tests/cart.spec.ts --repeat-each=30 --workers=4
```

Run it many times, find a failure, open its trace, and fix the cause. Then repeat the run to confirm.

**Quarantine policy.** If a fix will take time, mark the test with `test.fixme` or a tag such as `@quarantine`, link a ticket, and exclude it from the blocking run with `--grep-invert @quarantine`. Review the list weekly so it does not become a graveyard.

### 8.4. Parallelism and workers

Playwright runs tests in several **worker** processes at once. Each worker launches its own browser, and each test gets a fresh context.

```ts
fullyParallel: true,                       // tests in the same file also run in parallel
workers: process.env.CI ? 2 : undefined,   // undefined means about half your CPU cores
```

Other ways to set it: `--workers=4`, or a percentage such as `workers: '50%'`.

**Rules for safe parallel tests.**

- Every test is independent (Group 5).
- Data is unique per test, so two workers do not edit the same record. Use random ids, or `testInfo.parallelIndex` to give each worker its own account.
- Use `serial` mode only when you truly must.
- More workers is not always faster. Too many on a small CI machine causes timeouts and flakiness.

### 8.5. Sharding across machines

When one machine is still too slow, split the suite into shards and run them on several machines at once.

```bash
npx playwright test --shard=1/4
npx playwright test --shard=2/4
# ...and so on up to 4/4
```

Each machine produces a **blob report**. A final step merges them into one HTML report:

```bash
npx playwright merge-reports --reporter html ./all-blob-reports
```

In the config, use the blob reporter on CI:

```ts
reporter: process.env.CI ? 'blob' : 'html',
```

### 8.6. Projects: browsers, devices and setups

A **project** is one configuration that the same tests run against.

```ts
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  { name: 'chromium', use: { ...devices['Desktop Chrome'] }, dependencies: ['setup'] },
  { name: 'firefox',  use: { ...devices['Desktop Firefox'] }, dependencies: ['setup'] },
  { name: 'webkit',   use: { ...devices['Desktop Safari'] }, dependencies: ['setup'] },
  { name: 'mobile-chrome', use: { ...devices['Pixel 7'] }, dependencies: ['setup'] },
  { name: 'mobile-safari', use: { ...devices['iPhone 13'] }, dependencies: ['setup'] },
],
```

- **Device descriptors** set viewport, user agent, touch support and the mobile flag.
- Other emulation settings: `locale`, `timezoneId`, `geolocation`, `permissions`, `colorScheme`, `offline`.
- Run one project with `--project=chromium`, or several by repeating the flag.
- Use `channel: 'chrome'` or `'msedge'` to test real branded browsers when you have them installed.
- Run the whole suite on all projects only where it adds value. A common split is smoke tests on every browser and the full suite on Chromium.

Projects can also hold different test folders, environments or authentication states, such as separate `admin` and `customer` projects.

### 8.7. Reporters

The reporter decides what you see and what CI collects.

| Reporter | Output |
| --- | --- |
| `list` | One line per test, good for local runs |
| `line`, `dot` | Compact output for big suites |
| `html` | An interactive report with traces, screenshots and steps |
| `junit` | XML that CI tools and dashboards understand |
| `json` | Machine-readable results |
| `github` | Inline annotations on GitHub pull requests |
| `blob` | Raw results to merge after sharding |

Use several at once:

```ts
reporter: [
  ['list'],
  ['html', { open: 'never' }],
  ['junit', { outputFile: 'results/junit.xml' }],
],
```

**Allure** is a popular third-party reporter with rich history and categories. Install `allure-playwright`, add it to the `reporter` list, and generate the report with the Allure command-line tool.

Open the latest HTML report with `npx playwright show-report`. On CI, upload the report folder as an artifact so anyone can download it.

### 8.8. GitHub Actions pipeline

Create `.github/workflows/playwright.yml`:

```yaml
name: Playwright tests
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    timeout-minutes: 30
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
          TEST_PASSWORD: ${{ secrets.TEST_PASSWORD }}
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

The action versions shown (`@v4`) were current when these notes were written. Check each action's page for the latest major version.

**What each part does.**

- `on`: run on pushes and pull requests to `main`. Add a `schedule` with a cron expression for nightly runs.
- `npm ci`: a clean, exact install from the lock file.
- `playwright install --with-deps`: browsers plus the system libraries they need.
- `env` with `secrets`: pass credentials from GitHub Secrets. Never write them in the file.
- `upload-artifact` with `!cancelled()`: the report is uploaded even when tests fail, which is exactly when you need it.

**Sharded pipeline** using a matrix and a merge job:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shardIndex: [1, 2, 3, 4]
        shardTotal: [4]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: blob-report-${{ matrix.shardIndex }}
          path: blob-report
          retention-days: 1

  merge-reports:
    if: ${{ !cancelled() }}
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
      - run: npm ci
      - uses: actions/download-artifact@v4
        with:
          path: all-blob-reports
          pattern: blob-report-*
          merge-multiple: true
      - run: npx playwright merge-reports --reporter html ./all-blob-reports
      - uses: actions/upload-artifact@v4
        with:
          name: html-report
          path: playwright-report
          retention-days: 14
```

**Testing a locally started app.** Use `webServer` in the config so CI starts your app before the tests:

```ts
webServer: {
  command: 'npm run start',
  url: 'http://localhost:3000',
  reuseExistingServer: !process.env.CI,
},
```

### 8.9. Docker

A container gives every run the same operating system, browsers and fonts. This removes works-on-my-machine problems and is the right place to generate visual snapshot baselines.

Microsoft publishes official images with the browsers preinstalled. **The image version must match the version of `@playwright/test` in your project.**

```dockerfile
FROM mcr.microsoft.com/playwright:v1.XX.X-noble
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["npx", "playwright", "test"]
```

Replace `1.XX.X` with your installed version, and check the Playwright documentation for the current image tag naming. Then:

```bash
docker build -t my-e2e .
docker run --rm --init --ipc=host -v "$(pwd)/playwright-report:/app/playwright-report" my-e2e
```

- `--ipc=host` avoids Chromium running out of shared memory.
- The volume mount copies the report back to your machine.
- Pass secrets with `-e NAME=value` or an env file, never by baking them into the image.
- CI systems can also run a whole job inside this image with a `container:` setting.

### 10. CI best practices

- Run a fast **smoke** set on every pull request and the **full regression** nightly or before release.
- Keep `forbidOnly` on, retries at one or two, and traces on first retry.
- Always publish the HTML report and traces as artifacts.
- Cache dependencies, but install browsers each time or use the Docker image.
- Store credentials in the CI secret store, and use dedicated test accounts.
- Run against a stable, isolated test environment, not production data that others change.
- Fail the pipeline on test failure, and make the failure visible with a notification.
- Keep the suite fast. Slow suites get skipped, then ignored.
- Track flaky tests and fix them on a schedule.

>[!Important] Common mistakes
>1. Raising retries and timeouts instead of fixing a flaky test.
>2. Not uploading the report when tests fail.
>3. Mismatched Playwright and Docker image versions.
>4. Running too many workers on a small machine.
>5. Committing secrets or auth state files.
>6. Generating visual baselines on a laptop and running them on Linux CI.
>7. Running every test on every browser on every commit with no plan.

### Group 8 practice

1. Break a test on purpose, run with `--trace on`, and investigate it only through the trace viewer.
2. Open UI mode and use time travel on a passing test.
3. Use `--debug` and the locator picker to improve one locator.
4. Run one spec with `--repeat-each=20` and note any failures.
5. Run `--shard=1/2` and `--shard=2/2` locally and combine the blob reports.
6. Add a mobile project and run one test on it.
7. Configure the `list`, `html` and `junit` reporters together.
8. Push your repo to GitHub and make the basic workflow pass.
9. Build and run the Docker image locally.

### Group 8 project

Turn your framework into a pipeline.

- A GitHub Actions workflow that installs, runs the suite and uploads the HTML report even on failure.
- Credentials and base URL from GitHub Secrets.
- Smoke tests on pull requests, and a nightly scheduled full run.
- A sharded run with merged reports.
- A Dockerfile that runs the suite.
- A `@quarantine` tag and a README section describing your flaky-test policy.
- A status badge in the README.

>[!Notes] Self-check
>1.  What does a trace contain, and when should it be recorded?
>2. How do you reproduce and investigate a flaky test?
>3. What is the difference between workers and shards?
>4. What is a project, and how do you add a mobile device?
>5. Which reporters would you use locally and in CI?
>6. Why upload the report with `!cancelled()`
>7. Why must the Docker image version match Playwright's version?
>8. Name five CI best practices.

## You finished the eight groups

You have now covered the whole Playwright concepts list: setup, locators, actions, assertions, structure, architecture, beyond the UI, and debugging with CI. The next step is to apply it:

1. Build one complete framework from scratch using all eight groups.
2. Publish it on GitHub with a README, a green pipeline and a test report.
3. Then explore the advanced topics: global setup and teardown, custom reporters, component testing, and AI-assisted testing.
