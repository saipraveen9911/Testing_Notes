<h1 style="color: #087F73; font-size: 26px; margin-bottom: 12px; text-align: center;">Playwright Notes </h1>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">Index </h2>

<ul>
  <li><a href="#playwright-terminal-commands">Playwright Terminal Commands</a></li>
  <li><a href="#1-locators">1. Locators</a></li>
  <li><a href="#2-radio-buttons-handling">2. Radio buttons handling</a></li>
  <li><a href="#3-checkbox-handling">3. CheckBox Handling</a></li>
  <li><a href="#4-dropdown-handling">4. DropDown Handling</a></li>
  <li><a href="#5-alert-handling-or-dialog-handling">5. Alert Handling or dialog Handling</a></li>
  <li><a href="#6-frame-handling">6. Frame Handling</a></li>
  <li><a href="#7-pages-handling">7. Pages Handling</a></li>
  <li><a href="#8file-upload">8. File upload</a></li>
  <li><a href="#9file-download">9. File download</a></li>
  <li><a href="#10-mouse-actions">10. Mouse actions</a></li>
  <li><a href="#11-keyboard-action">11. Keyboard action</a></li>
  <li><a href="#12-scrolling">12. Scrolling</a></li>
  <li><a href="#13authentication-popup">13. Authentication Popup</a></li>
  <li><a href="#14-datepicker">14. Datepicker</a></li>
  <li><a href="#draft">draft</a></li>
  <li><a href="#assertions">Assertions</a></li>
  <li><a href="#event-handlers">Event Handlers</a></li>
  <li><a href="#screenshot">Screenshot</a></li>
  <li><a href="#video-recording">Video Recording</a></li>
  <li><a href="#grouping">Grouping</a></li>
  <li><a href="#annotations">Annotations</a></li>
  <li><a href="#hooks">Hooks</a></li>
  <li><a href="#tracing">Tracing</a></li>
  <li><a href="#page-object-model">Page Object Model</a></li>
  <li><a href="#data-driven-testing">Data Driven Testing</a></li>
</ul>

<h2 id="playwright-terminal-commands" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">Playwright Terminal Commands </h2>

<h3 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 20px;">1. Installation</h3>
<ol style="padding-left: 40px;">
<strong>⇒ Node JS Installation(v24)</strong>

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.8/install.sh | bash

nvm install 24
```

<strong>⇒ Install and create Playwright project</strong>

```bash
npm init playwright@latest
```

<strong>⇒ Download supported browsers(webkit,chromium,firefox)</strong>

```bash
npx playwright install

npx playwright install --with-deps
```

</ol>

<h3 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 20px;">2. Execution commands</h3>
<ol style="padding-left: 40px;">
<strong>⇒ Test Case Execution hidden mode</strong>

```bash
npx playwright test <filename>
```

<strong>⇒ Test Case Execution Headed mode</strong>

```bash
npx playwright test <filename> --headed
```

<strong>⇒ Test Case Execution UI mode</strong>

```bash
npx playwright test <filename> --ui
```

<strong>⇒ Read Report</strong>

```bash
npx playwright show-report
```

</ol>

<h2 id="1-locators" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">1. Locators </h2>

<h3 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 20px;">1.1 In-Built Locators</h3>

<ol style="padding-left: 40px;">

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> a. getByRole(Role,{name: 'accessibile text'}) - Syntax
</h4>

```typescript
// For Buttons
page.getByRole("button", { name: "Submit" });
```

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> Explanation:</h4>

- `getByRole()` — Locates an element by its ARIA role.
- `Role` — The role of the element in string format (e.g., `"button"`, `"checkbox"`, `"heading"`).
- `name` — Parameter to match the accessible name (Key-value pair).
- `Submit` — The accessible name to match in string format.

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> b. getByPlaceholder("value of the PlaceHolder attribute") - Syntax
</h4>

```typescript
// <input type="text" id="name" name="name" data-testid="input-name"
// placeholder="Enter your name" autocomplete="name" maxlength="50" aria-describedby="name-error">
page.getByPlaceholder("Enter your name");
```

<h5 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> Explanation:

</h5>

- `getByPlaceholder()` — Locates an element using its placeholder attribute.
- `"Enter your name"` — The placeholder text defined in the HTML element.
- `.fill()` — Enters the specified text into the input field.

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> c. getByLabel("Label visible text") - Syntax </h4>

```typescript
/*<label class="inline-flex items-center gap-2 text-sm text-slate-600">
    <input type="radio" id="gender-male" name="gender" value="male" 
    data-testid="radio-male" class="h-4 w-4 border-slate-300 
    text-pw-green accent-pw-green focus:ring-pw-green">
    Male
    </label>
*/
page.getByLabel("Male");
```

<h5 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> Explanation: </h5>

- `getByLabel()` - Locates the element using the label (visible text of `<label>` tag).
- Applicable for Checkboxes, radio buttons, text inputs, and select elements.

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> d. getByAltText("alt-text attribute value") - Syntax
</h4>

```typescript
page.getByAltText("image-brazil");
```

- `getByAltText()` takes the `alt` attribute as input and identifies the element in the webpage.
- Generally it is used for the `<img>` tag or elements using the `alt` attribute.

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> e. getByText("Visible text") - Syntax </h4>

```typescript
page.getByText("welcome user");
```

- It takes the input as visible text and is generally used for asserting visibility of text in page or not.

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> f. getByTestId("data-testid attribute") - Syntax
</h4>

```typescript
page.getByTestId("input-name");
```

- It takes the `data-testid` attribute value as input.

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> g. getByTitle("title attribute") - Syntax
</h4>

```typescript
page.getByTitle("submit-button");
```

- It takes the `title` attribute value as input and finds the element.

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> 1.2 Generic Locator</h4>

```typescript
page.locator("css/xpath");
```

</ol>

<h2 id="2-radio-buttons-handling" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">2. Radio buttons handling</h2>

<ol style="padding-left: 20px;">

```typescript
await RB_element.check();
await expect(RB_element).toBeChecked();
await expect(RB_element).not.toBeChecked();
```

- `.check()` is used to select the radio button.

<strong style="color: #007bff;">Assertion</strong> on the radio button:

- We can select only **one** Radio button option in that group.
- `.toBeChecked()` ⇒ It returns `true` if the radio button is selected or else fails.
- `.not.toBeChecked()` ⇒ It returns `false` if the radio button is selected or else passes.

</ol>

<h2 id="3-checkbox-handling" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">3. CheckBox Handling</h2>

<ol style="padding-left: 20px;">

```typescript
await CB_element.check();
await expect(CB_element).toBeChecked();
await CB_element.uncheck();
await expect(CB_element).not.toBeChecked();
```

- We can select **one** or more Checkbox options in that group.
- `.check()` is used to select and `.uncheck()` is used to unselect the checkbox.
- `.toBeChecked()` ⇒ Passes if the checkbox is checked.
- `.not.toBeChecked()` ⇒ Passes if the checkbox is unchecked.

</ol>

<h2 id="4-dropdown-handling" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">4. DropDown Handling</h2>

<ol style="padding-left: 20px;">

```typescript
await DD_element.selectOption("India"); // By visible Text
await DD_element.selectOption({ value: "Germany" }); // By using Value attribute
await DD_element.selectOption({ index: 5 }); // By using index
await DD_element.selectOption({ label: "brazil" }); // By using label
await DD_element.selectOption([{ value: "brazil" }, { value: "india" }]); // multi select Dropdown
await expect(DD_element).toHaveValue("Germany");
```

- `.selectOption("India")` is used for selecting the dropdown value.
- We can select the dropdown value with `index`, `label`, and `value` attributes.
- We can select multiple dropdown values if applicable by passing the input as an array.

</ol>

<h2 id="5-alert-handling-or-dialog-handling" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">
  5. Alert Handling or dialog Handling</h2>

1. Simple alerts
2. Confirmation alerts
3. Prompt alerts

- Listener should be created before clicking the alert trigger button.

<ol style="padding-left: 20px;">

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> listener Syntax
</h4>

```typescript
page.on("dialog", async (dialog) => {
  // code
});
```

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> Simple Alert
</h4>

![Simple Alert](./Notes_Images/Simple_Alert.png)

```typescript
// create the listener before clicking the button related to Alerts
page.on("dialog", async (dialog) => {
  // Reading the Dialog type and storing
  const alertType = dialog.type();

  // reading the Dialog Message and store in the Variable
  const alertMessage = dialog.message();

  // clicking the Ok button on Dialog box
  await dialog.accept();
});
// clicking the button to launch the dialog
await simplealertBtn.click();
```

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> Confirmation popup
</h4>

![Confirmation Alert](./Notes_Images/Confirmation_Alert.png)

```typescript
// create the listener before clicking the button related to Alerts
page.on("dialog", async (dialog) => {
  // Reading the Dialog type and storing
  const alertType = dialog.type();

  // reading the Dialog Message and store in the Variable
  const alertMessage = dialog.message();

  // clicking the Ok button on Dialog box
  await dialog.accept();

  // or dismiss the dialog (Cancel)
  // await dialog.dismiss();
});
// clicking the button to launch the dialog
await Confirmation_alertBtn.click();
```

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> Prompt popup
</h4>

![Prompt Alert](./Notes_Images/Prompt_Alert.png)

```typescript
// create the listener before clicking the button related to Alerts
page.on("dialog", async (dialog) => {
  // Reading the Dialog type and storing
  const alertType = dialog.type();

  // reading the Dialog Message and store in the Variable
  const alertMessage = dialog.message();

  // clicking the Ok button on Dialog box with text input
  await dialog.accept("hello"); // value is passed to prompt TextBox

  // or dismiss the prompt
  // await dialog.dismiss();
});
// clicking the button to launch the dialog
await Prompt_AlertBtn.click();
```

| Method | Simple Alert | Confirmation Alert | Prompt alert |
| --- | --- | --- | --- |
| Listener `page.on("dialog", async (dialog) => {})` | ✅ | ✅ | ✅ |
| `dialog.accept()` | ✅ | ✅ | ✅ |
| `dialog.accept("i am QA Tester")` | ❌ | ❌ | ✅ |
| `dialog.dismiss()` | ❌ | ✅ | ✅ |
| `dialog.type()` | ✅ | ✅ | ✅ |
| `dialog.message()` | ✅ | ✅ | ✅ |

</ol>

<h2 id="6-frame-handling" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">
6. Frame Handling
</h2>

```typescript
// Frame locator syntax using CSS or XPath
const frame1 = page.frameLocator("iframe#frame-id");

// Interacting with element inside iframe
await frame1.locator("#username").fill("praveen");

// Nested iframe handling
const childFrame = frame1.frameLocator("#child-frame");
await childFrame.locator("button").click();
```

<h2 id="7-pages-handling" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">
7. Pages Handling
</h2>

<ol style="padding-left: 20px;">

1. Multiple Page/Tab Handling
2. Popup window Handling

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;">Steps need to follow</h4>

- Create the Browser instance (based on the Requirement)
- Create the Browser Context (mandatory)
- Create the new Page (mandatory)
- Create a `Promise.all()` to get the page instance when we click the New page related link/button

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> 1. Multiple Page/Tab Handling</h4>

```typescript
test("multiple tab handling", async () => {
  const browser = await chromium.launch();
  const contextA = await browser.newContext();
  const masterPage = await contextA.newPage();

  const [childPage] = await Promise.all([
    contextA.waitForEvent("page"),
    masterPage.getByRole("button", { name: "New Tab" }).click(),
  ]);

  await childPage.waitForLoadState();
  console.log(await childPage.title());
});
```

- Pages are context level so wait for event is triggered in context level: `contextA.waitForEvent("page")`

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> 2. Popup window Handling </h4>

```typescript
test("popup window handling", async () => {
  const browser = await chromium.launch();
  const contextA = await browser.newContext();
  const masterPage = await contextA.newPage();
  await masterPage.goto("https://testautomationpractice.blogspot.com/");

  const [popuppage] = await Promise.all([
    masterPage.waitForEvent("popup"),
    masterPage.getByText("Popup Windows").click(),
  ]);

  await popuppage.waitForLoadState();
  console.log(await popuppage.title());
});
```

- Popup Pages triggered by page actions can be waited on directly from Page level: `masterPage.waitForEvent("popup")`
</ol>

<h2 id="8file-upload" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">8. File upload </h2>

- `singlefile.setInputFiles()` is applicable to elements having attribute `type="file"`, i.e., `<input type="file">`.

<ol style="padding-left: 20px;">

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;">Single File upload type</h4>
  
```typescript 
/*
<input type="file" id="upload-single" name="upload-single" data-testid="upload-single" accept=".txt,.pdf,.png,.jpg,.csv,.xlsx" >
*/
const singlefile = page.locator("#upload-single");
await singlefile.setInputFiles("/Users/praveen/Desktop/upload_draft.txt");

// To clear selected files:
await singlefile.setInputFiles([]);
```

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;">Multi File upload type</h4>

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Set multiple files
</h5>

```typescript
/*
<input type="file" id="upload-multiple" name="upload-multiple" data-testid="upload-multiple" multiple="" accept=".txt,.pdf,.png,.jpg,.csv,.xlsx" >
*/
const multifile = page.locator("#upload-multiple");
await multifile.setInputFiles(["upload_draft_1.txt", "upload_draft_2.txt"]);
```

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;">File upload using filechooser event</h4>

```typescript
const [fileChooser] = await Promise.all([
  page.waitForEvent("filechooser"),
  page.locator("#custom-upload-btn").click()
]);
await fileChooser.setFiles("/Users/praveen/Desktop/upload_draft.txt");
```

</ol>

<h2 id="9file-download" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">9. File download </h2>

<ol style="padding-left: 20px;">

```typescript
const [download] = await Promise.all([
  page.waitForEvent("download"),
  page.getByRole("link", { name: "Download Text File" }).click(),
]);
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Read the default File name which is downloaded
</h5>

```typescript
console.log(download.suggestedFilename());
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ To save the file with desired name and path
</h5>

```typescript
const path1 = "test_downloadfile/newdownload_1.txt";
await download.saveAs(path1);

// To get temporary path of download
const tempPath = await download.path();
```
</ol>

<h2 id="10-mouse-actions" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">10. Mouse actions </h2>
<ol style="padding-left: 20px;">
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Mouse Hover operation
</h5>

```typescript
await Locator.hover();
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Mouse Right Click operation
</h5>

```typescript
await ButtonLocator.click({ button: "right" });
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Mouse Double Click operation
</h5>

```typescript
await buttonLocator.dblclick();
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Mouse Drag and Drop
</h5>

```typescript
await page.locator("#source").dragTo(page.locator("#target"));
```

</ol>

<h2 id="11-keyboard-action" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">11. Keyboard action</h2>
<ol style="padding-left: 20px;">
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Focussing the element
</h5>

```typescript
await textboxLocator.focus();
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ KeyBoard Operation
</h5>

```typescript
// entering the data in the locator area
await page.keyboard.insertText("praveen");
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ KeyBoard hold operations
</h5>

```typescript
await page.keyboard.down("Meta"); // in MACOS
await page.keyboard.down("Control"); // in Windows/Linux
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ KeyBoard Single Click operations
</h5>

```typescript
await page.keyboard.press("Control+A"); // Select all
await page.keyboard.press("Control+C"); // Copy
await page.keyboard.press("Control+V"); // Paste
await page.keyboard.press("Enter");
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ KeyBoard Release operations
</h5>

```typescript
await page.keyboard.up("Meta"); // in MACOS
await page.keyboard.up("Control"); // in Windows/Linux
```

</ol>

<h2 id="12-scrolling" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">12. Scrolling</h2>
<ol style="padding-left: 20px;">
<h3 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 0px;">Scroll using pixels</h3>

- `scrollBy` method starts from the Current position

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll By Y-axis
</h5>

```typescript
await page.evaluate(() => {
   window.scrollBy(0, 3000);
});
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll By X-axis
</h5>

```typescript
await page.evaluate(() => {
   window.scrollBy(200, 0);
});
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll By X,Y-axis
</h5>

```typescript
await page.evaluate(() => {
   window.scrollBy(200, 3000);
});
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll To method
</h5>

- `scrollTo` method starts from the starting position `(0, 0)`

```typescript
await page.evaluate(() => {
   window.scrollTo(0, 3000);
});
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ To read the current Y Position
</h5>

```typescript
const position = await page.evaluate(() => window.scrollY); // to know the current position
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll to particular element
</h5>

```typescript
await brazilLocator.scrollIntoViewIfNeeded();
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll to Bottom of Page
</h5>

```typescript
await page.evaluate(() => window.scrollTo(0, document.body.scrollHeight));
```
or
```typescript
await page.keyboard.press("End");
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll to Top of Page
</h5>

```typescript
await page.evaluate(() => window.scrollTo(0, 0));
```
or
```typescript
await page.keyboard.press("Home");
```
</ol>

<h2 id="13authentication-popup" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">13. Authentication Popup </h2>

- `httpCredentials: { username: 'admin', password: 'admin' }` is an option available in `context()` to pass the credentials
<ol style="padding-left: 20px;">

```typescript
// storing the credentials in browser context Level
const contextA = await browser.newContext({
  httpCredentials: { username: 'admin', password: 'admin' }
});

// launching the page using context page
const masterPage = await contextA.newPage();

// launching page with credentials
await masterPage.goto("http://the-internet.herokuapp.com/basic_auth");

// page.goto("https://username:password@the-internet.herokuapp.com/basic_auth") => Not Recommended
```

</ol>

<h2 id="14-datepicker" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">14. Datepicker </h2>
<ol style="padding-left: 20px;">

- Use the Locator techniques based on the requirement

```typescript
// Approach 1: Directly typing the date into input field
const dateInput = page.locator("#datepicker");
await dateInput.fill("2026-05-20");

// Approach 2: Selecting date via calendar widget
await dateInput.click();
await page.locator(".ui-datepicker-year").selectOption("2026");
await page.locator(".ui-datepicker-month").selectOption("4"); // May (0-indexed)
await page.getByRole("link", { name: "20" }).click();
```

</ol>

<h2 id="draft" style="color: #087F73; font-size: 20px; margin-bottom: 12px;">draft </h2>
<ol style="padding-left: 20px;">
- Workspace for drafting, snippets, and quick tests.
</ol>

<h2 id="assertions" style="color: #3aa3ed; font-size: 26px; margin-bottom: 12px; ">Assertions </h2>
<ol style="padding-left: 20px;">

<table style="border-collapse: collapse; width: 100%; border: 1px solid black;">
  <thead style="text-align: center; background-color: #00126ab1; color: #ffffff;">
    <tr>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Element / Target</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Auto retry Assertion (Async)</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">No-Retry Assertion (Sync)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Radio Button / Checkbox</td>
      <td style="border: 1px solid black; padding: 8px;"><code>await expect(locator).toBeChecked()</code></td>
      <td style="border: 1px solid black; padding: 8px;"><code>expect(await locator.isChecked()).toBe(true)</code></td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Radio Button / Checkbox</td>
      <td style="border: 1px solid black; padding: 8px;"><code>await expect(locator).not.toBeChecked()</code></td>
      <td style="border: 1px solid black; padding: 8px;"><code>expect(await locator.isChecked()).toBe(false)</code></td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Textbox Value</td>
      <td style="border: 1px solid black; padding: 8px;"><code>await expect(locator).toHaveValue("text")</code></td>
      <td style="border: 1px solid black; padding: 8px;"><code>expect(await locator.inputValue()).toBe("text")</code></td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Textbox Empty State</td>
      <td style="border: 1px solid black; padding: 8px;"><code>await expect(locator).toBeEmpty()</code></td>
      <td style="border: 1px solid black; padding: 8px;"><code>expect(await locator.inputValue()).toBe("")</code></td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Text Element Visibility</td>
      <td style="border: 1px solid black; padding: 8px;"><code>await expect(locator).toBeVisible()</code></td>
      <td style="border: 1px solid black; padding: 8px;"><code>expect(await locator.isVisible()).toBe(true)</code></td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Text Content Match</td>
      <td style="border: 1px solid black; padding: 8px;"><code>await expect(locator).toHaveText("Exact Text")</code></td>
      <td style="border: 1px solid black; padding: 8px;"><code>expect(await locator.textContent()).toBe("Exact Text")</code></td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Text Content Partial</td>
      <td style="border: 1px solid black; padding: 8px;"><code>await expect(locator).toContainText("Part")</code></td>
      <td style="border: 1px solid black; padding: 8px;"><code>expect(await locator.textContent()).toContain("Part")</code></td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Button / Input State</td>
      <td style="border: 1px solid black; padding: 8px;"><code>await expect(locator).toBeEnabled()</code><br><code>await expect(locator).toBeDisabled()</code></td>
      <td style="border: 1px solid black; padding: 8px;"><code>expect(await locator.isEnabled()).toBe(true)</code></td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Element Count / List</td>
      <td style="border: 1px solid black; padding: 8px;"><code>await expect(locator).toHaveCount(5)</code></td>
      <td style="border: 1px solid black; padding: 8px;"><code>expect(await locator.count()).toBe(5)</code></td>
    </tr>
  </tbody>
</table>
</ol>

<h2 id="event-handlers" style="color: #ef0808; font-size: 26px; margin-bottom: 12px; ">Event Handlers</h2>
<table style="border-collapse: collapse; width: 100%; border: 1px solid black;">
  <thead style="text-align: center; background-color: #00126ab1; color: #ffffff;">
    <tr>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Event Handler</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Syntax </th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Applicable scenario</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">filechooser</td>
      <td style="border: 1px solid black; padding: 8px;"><code>Promise.all([ page.waitForEvent("filechooser"), uploadBtn2.click()])</code></td>
      <td style="border: 1px solid black; padding: 8px;">File upload using button</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">dialog</td>
      <td style="border: 1px solid black; padding: 8px;"><code>page.on("dialog", async (dialog) => {<br>&nbsp;&nbsp;// code<br>});</code></td>
      <td style="border: 1px solid black; padding: 8px;">Alert Handling</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">download</td>
      <td style="border: 1px solid black; padding: 8px;"><code>Promise.all([ page.waitForEvent("download"), downloadLink.click()])</code></td>
      <td style="border: 1px solid black; padding: 8px;">File download Handling</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">page / popup</td>
      <td style="border: 1px solid black; padding: 8px;"><code>context.waitForEvent("page")</code> / <code>page.waitForEvent("popup")</code></td>
      <td style="border: 1px solid black; padding: 8px;">New Tab & Window Popup Handling</td>
    </tr>
</tbody>
</table>

<h2 id="screenshot" style="color: #087F73; font-size: 26px; margin-bottom: 12px; ">Screenshot</h2>

- Supported image formats `png`, `jpeg`, `webp`

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 1. Visible page screenshot (basic Syntax)
</h5>
<ol style="padding-left: 20px;">

```typescript
await page.screenshot({ path: './screenshot/Image.png' });
```

</ol>
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 2. screen shot using the type and quality option
</h5>

- For `png` format, quality option is <strong style="color: #ef0808;">not supported</strong>
- For `jpeg`/`webp` format, quality option is <strong style="color: #006613;">supported</strong>
- Default quality for jpeg is `80` & webp is `100`
- Default type is `png`
<ol style="padding-left: 20px;">

```typescript
await page.screenshot({
  path: "./screenshot/2_Image.jpg",
  type: "jpeg",
  quality: 70,
});

await page.screenshot({
  path: "./screenshot/2_Image.png",
  type: "png"
});

await page.screenshot({
  path: "./screenshot/2_Image.webp",
  type: "webp",
  quality: 70,
});
```

</ol>
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 3. Full page screen shot
</h5>

- It takes boolean as value: `fullPage: true` (by default it is **false**)
<ol style="padding-left: 20px;">

```typescript
await page.screenshot({
  path: "./screenshot/3_Image_fullpage.jpg",
  type: "jpeg",
  quality: 100,
  fullPage: true,
});
```
</ol>
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 4. Screenshot of specific area
</h5>
<ol style="padding-left: 20px;">

```typescript
await page.screenshot({
  path: './screenshot/Section.png',
  clip: {
    x: 100,
    y: 100,
    width: 500,
    height: 300
  }
});
```
</ol>

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 5. Screenshot with masking
</h5>
<ol style="padding-left: 20px;">

```typescript
const masklocator = page.getByTestId("input-address");
await page.screenshot({
  path: "./screenshot/5_mask_locator.png",
  mask: [masklocator],
  maskColor: "#878282",
});
```
</ol>
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 6. Screenshot with no animation or disable state
</h5>

<ol style="padding-left: 20px;">

```typescript
await page.screenshot({
  path: "./screenshot/6_No_Animation.png",
  animations: "disabled",
});
```
</ol>

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 7. Screenshot buffer
</h5>
<ol style="padding-left: 20px;">

```typescript
test.only("page screenshot - 7 buffer", async ({ page }, testInfo) => {
  const screenbuffer = await page.screenshot();
  console.log(screenbuffer.length);
  await testInfo.attach('screenshot', { body: screenbuffer, contentType: 'image/png' });
});
```
</ol>

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 8. Screenshot of Element
</h5>
<ol style="padding-left: 20px;">

```typescript
const locator = page.getByTestId("input-address");
await locator.screenshot({ path: "./screenshot/8_Element_screenshot.png" });
```
</ol>

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 9. Screenshot with no background
</h5>

- Omit background is not supported for `.jpeg` format (supported for `.png`)

<ol style="padding-left: 20px;" type=1>

```typescript
const locator = page.getByTestId("input-address");
await locator.screenshot({
  path: "./screenshot/9_Element_no_bg.png",
  omitBackground: true,
});
```
</ol>

<h2 id="video-recording" style="color: #087F73; font-size: 26px; margin-bottom: 12px; "> Video Recording </h2>

- Video Recording is enabled at the Context level.
- Context should be closed in order to save video cleanly, otherwise it won't save.

<ol style="padding-left: 20px;" >

```typescript
const browser = await chromium.launch();
const browserContext = await browser.newContext({
  recordVideo: {
    dir: 'videos/',
    size: {
      width: 1280,
      height: 720
    }
  }
});

const page = await browserContext.newPage();
// test code here...

// Close context to finish writing video
await browserContext.close();

// reads the path of video
const videopath = await page.video()?.path();

// attach the path to Test Report
if (videopath) {
  await testInfo.attach("Login Video", {
    path: videopath,
    contentType: 'video/webm'
  });
}
```
</ol>

<h2 id="grouping" style="color: #087F73; font-size: 26px; margin-bottom: 12px; "> Grouping </h2>

- `test.describe()` is used to create the test group
- Can create nested groups, i.e., grouping inside the main group
<ol style="padding-left: 20px;" >

```typescript
test.describe('Login Tests', () => {
  test('Test 1 title', async ({ page }) => {
    // test 1 code
  });

  test('Test 2 title', async ({ page }) => {
    // test 2 code
  });
  // write tests as required
});
```
</ol>

- To run test cases based on group, use the command below:
<ol style="padding-left: 20px;" >

```bash
npx playwright test --grep "Login Tests" --headed
```
</ol>

<h2 id="annotations" style="color: #087F73; font-size: 26px; margin-bottom: 12px; "> Annotations </h2>

<ol style="padding-left: 20px;" >
➔ 1. test.skip

```typescript
test.skip('Verify username field', async ({ page }) => {
  await page.goto('https://www.saucedemo.com/');
  await expect(page.locator('#user-name')).toBeVisible();
});
```
</ol>

<ol style="padding-left: 20px;" >
➔ 2. test.fixme

```typescript
test.fixme('Verify forgot password functionality', async ({ page }) => {
  await page.goto('https://www.saucedemo.com/');
  // Assume this feature needs to be fixed
  await page.locator('#forgot-password').click();
  await expect(page.locator('#reset-password')).toBeVisible();
});
```
</ol>

<ol style="padding-left: 20px;" >
➔ 3. test.step

```typescript
test('Test with sub-steps', async ({ page }) => {
  await test.step('Step 1: Open login page', async () => {
    await page.goto('https://www.saucedemo.com/');
  });

  await test.step('Step 2: Enter username', async () => {
    await page.locator('#user-name').fill('standard_user');
  });
});
```
</ol>

<ol style="padding-left: 20px;" >
➔ 4. test.fail

```typescript
test.fail('Known issue test', async ({ page }) => {
  // Playwright expects this test to fail. If it fails, test passes; if it succeeds, test fails.
  await page.goto('https://www.saucedemo.com/');
  await expect(page.locator('#non-existing-element')).toBeVisible({ timeout: 2000 });
});
```
</ol>

<ol style="padding-left: 20px;" >
➔ 5. test.slow

```typescript
test('Slow running flow', async ({ page }) => {
  // Triples the default timeout for this specific test
  test.slow();
  await page.goto('https://www.demoblaze.com/index.html');
});
```
</ol>

<h2 id="hooks" style="color: #087F73; font-size: 26px; margin-bottom: 12px; "> Hooks </h2>
➔ 1. before all<br>
➔ 2. before each<br>
➔ 3. after each<br>
➔ 4. after all

```typescript
import { test, expect } from '@playwright/test';

test.describe('Authentication Test Suite', () => {
  // 1. Executes once before all tests
  test.beforeAll(async () => {
    console.log('Before All: Starting Login Test Suite');
  });

  // 2. Executes before every test
  test.beforeEach(async ({ page }) => {
    console.log('Before Each: Opening Login Page');
    await page.goto('https://www.saucedemo.com/');
  });

  // Test Case 1
  test('Verify page title', async ({ page }) => {
    console.log('Test 1: Verify Page Title');
    await expect(page).toHaveTitle('Swag Labs');
  });

  // Test Case 2
  test('Verify username field', async ({ page }) => {
    console.log('Test 2: Verify Username Field');
    await expect(page.locator('#user-name')).toBeVisible();
  });

  // Test Case 3
  test('Verify login with valid credentials', async ({ page }) => {
    console.log('Test 3: Verify Valid Login');

    await page.locator('#user-name').fill('standard_user');
    await page.locator('#password').fill('secret_sauce');
    await page.locator('#login-button').click();

    await expect(page).toHaveURL(/inventory/);
  });

  // 3. Executes after every test
  test.afterEach(async () => {
    console.log('After Each: Test Completed');
  });

  // 4. Executes once after all tests
  test.afterAll(async () => {
    console.log('After All: Login Test Suite Completed');
  });
});
```

<h2 id="tracing" style="color: #087F73; font-size: 26px; margin-bottom: 12px;"> Tracing </h2>

```typescript
test("Tracing", async ({}, testInfo) => {
  const browser = await chromium.launch();
  const context = await browser.newContext();

  // trace should initiate in context level
  await context.tracing.start({
    screenshots: true,
    snapshots: true,
    sources: true
  });

  const page = await context.newPage();
  await page.goto("https://www.demoblaze.com/index.html");

  const login = await page.locator("#login2").click();

  await page.locator("#loginusername").fill("deepthi123");
  await page.locator("#loginpassword").fill("1234");
  await page.getByRole("button", { name: 'Log in' }).click();
  const welcome = page.getByText("Welcome deepthi123");
  await expect(welcome).toBeVisible();

  const tracepath = `traces/trace_${Date.now()}.zip`;

  // trace should be stopped and saved
  await context.tracing.stop({ path: tracepath });

  // to attach in HTML report
  await testInfo.attach('trace', {
    path: tracepath,
    contentType: 'application/zip',
  });
});
```
---

<h1 id="page-object-model" style="color: #087F73; font-size: 26px; margin-bottom: 12px; ">Page Object Model</h1>

- Page Object Model is a design pattern used in test automation to improve code reusability, maintainability, and readability.
- In POM, each webpage or application is defined in a separate class which contains:
  1. Locators for web elements.
  2. Methods representing user actions.
  3. Page-specific operations.
- Test scripts interact with methods instead of web elements directly.

```typescript
// Example POM Class (pages/LoginPage.ts)
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly usernameInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.usernameInput = page.locator('#user-name');
    this.passwordInput = page.locator('#password');
    this.loginButton = page.locator('#login-button');
  }

  async goto() {
    await this.page.goto('https://www.saucedemo.com/');
  }

  async login(user: string, pass: string) {
    await this.usernameInput.fill(user);
    await this.passwordInput.fill(pass);
    await this.loginButton.click();
  }
}
```

<h2 id="data-driven-testing" style="color: #087F73; font-size: 20px; margin-bottom: 12px; text-align: center;">Data Driven Testing</h2>

<h3 style="color: #130bef; font-size: 16px; margin-bottom: 12px;padding-left: 20px;">1. Using JSON file</h3>

```typescript
import fs from "fs";

const jsonpath = "testData/data.json";

const logindata = JSON.parse(fs.readFileSync(jsonpath, "utf-8")); // unicode file transfer format

// for loop syntax for JSON data
for (const { email, password, validity } of logindata) {
  test(`Data driven test for ${email}`, async ({ page }) => {
    // test execution logic
  });
}
```

- Data is accessed from the JSON file using the above syntax by assigning to a variable.
- Using a `for` loop, we can access the data from the variable for each test iteration.

<h3 style="color: #130bef; font-size: 16px; margin-bottom: 12px;padding-left: 20px;">2. Using CSV file</h3>

- By default, CSV support is not available in Playwright.
- We need to install the library using the command below:

```bash
npm install csv-parse
```

- Syntax:

```typescript
import fs from "fs";
import { parse } from "csv-parse/sync";

const csvpath = "testData/data.csv";
const csvfile = fs.readFileSync(csvpath, "utf-8");

const csvdata: any[] = parse(csvfile, {
  columns: true,
  skip_empty_lines: true,
});

for (const data of csvdata) {
  console.log(data.email, data.password); // email and password are headers of the csv file
}
```

<h3 style="color: #130bef; font-size: 16px; margin-bottom: 12px;padding-left: 20px;">3. Using Excel(xlsx) file</h3>

- Below command is used to install the `xlsx` library:

```bash
npm install xlsx
```

- Converting the `.xlsx` sheet data to JSON format:

```typescript
import * as xlsx from 'xlsx';

const excelPath = "testData/data.xlsx";

const excelWorkBook = xlsx.readFile(excelPath); // reads the complete excel file
const sheetNames = excelWorkBook.SheetNames[0]; // reads the excel sheet name of 1st sheet (0 indicates the index of sheet)
const workSheet = excelWorkBook.Sheets[sheetNames]; // reads the complete sheet 1

const excelToJsonFile: any[] = xlsx.utils.sheet_to_json(workSheet); // converts the excel file to json array
for (const { email, password, validity } of excelToJsonFile) {
  console.log(email, password, validity);
}
```