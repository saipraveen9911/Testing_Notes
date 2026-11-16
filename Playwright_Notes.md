<h1 style="color: #087F73; font-size: 26px; margin-bottom: 12px; text-align: center;">Playwright Notes </h1>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">Index </h2>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">Playwright Terminal Commands </h2>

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
npx playwright show-reports
```

</ol>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">1. Locators </h2>

<h3 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 20px;">1.1 In-Built Locators</h3>

<ol style="padding-left: 40px;">

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> a. getByRole(Role,{name: 'accessibile text'}) - Syntax
</h4>

```typescript
//For Buttons
page.getByRole(Role, { name: "Submit" });
```

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> Explanation:</h4>

- `getByRole()` — Locates an element by its ARIA role.
- `Role` — The role of the element in string.
- `name` — Parameter to Matches the accessible name(Key value pair).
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

- `getByPlaceholder()` — Locates an element using its placeholder attribute .
- `"Enter your email"` — The placeholder text defined in the HTML element.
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

- `getByLabel` - Locate th element using the Label (visible text of label)
- Applicable for Checkboxes, radio buttons and others

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> d. getByAltText("alt-text attribute value") - Syntax
</h4>

```typescript
page.getByAltText("image-brazil");
```

- `getByAltText()` takes the alttext attribute as input and identifies the element in webpage.
- -generally it is used for the `<img>` tag or elements using alt attribute

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> e. getByText("Visible text") - Syntax </h4>

```typescript
page.getByText("welcome user");
```

- it takes the input as visible text and generally used for visibility of text in page or not

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> f. getByTestID("data-testid attribute") - Syntax
</h4>

```typescript
page.getByTestId("");
```

- it takes the data-testid attribute value as input.

<h4 style="color: #4A4A4A; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> g. getByTitle("title attribute") - Syntax
</h4>

```typescript
page.getByTitle("");
```

- its take title attribute as input and finds the element
  1.2 Generic Locator

```typescript
page.locator("css/xpath");
```

</ol>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">2. Radio buttons handling</h2>

<ol style="padding-left: 20px;">

```typescript
await RB_element.check();
await expect(RB_element).toBeChecked();
await expect(RB_element).not.toBeChecked();
```

- `.check()` is used to select the radio button

<strong style="color: #007bff;">Assertion</strong> the radio button.

- we can select only **one** Radio button option in that group
- `.toBeChecked()` ⇒ It returns `true` if the radio buttton is selected or else `false`
- `.not.toBeChecked()` ⇒ It returns `false` if the radio buttton is selected or else `true`

</ol>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">3. CheckBox Handling</h2>

<ol style="padding-left: 20px;">

```typescript
await CB_element.check();
await expect(CB_element).toBeChecked();
await expect(CB_element).not.toBeChecked();
```

- we can select **one** or more Checkbox option in that group
- `.toBeChecked()` ⇒ It returns `true` if the radio buttton is selected or else `false`
- `.not.toBeChecked()` ⇒ It returns `false` if the radio buttton is selected or else `true`

</ol>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">4. DropDown Handling</h2>

<ol style="padding-left: 20px;">

```typescript
await DD_element.selectOption("India"); // By visible Text
await DD_element.selectOption({ value: "Germany" }); // By using Value attribute
await DD_element.selectOption({ index: 5 }); //By using index
await DD_element.selectOption({ label: "brazil" }); //By using label
await DD_element.selectOption([{ value: "brazil" }, { value: "india" }]); // multi select Dropdown
await expect(DD_element).toHaveValue("japan");
```

- `.selectOption("India")` is used for selecting the dropDown value
- we can select the dropdown value with `index`, `label`,`value` attributes
- we can select multiple dropdown values if applicable by passing the input as array

</ol>
<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">
  1. Alert Handling or dialog Handling</h2>

1. simple alerts
2. Confirmational alerts
3. Prompt alert

- Listener should be created before clicking the alert button

<ol style="padding-left: 20px;">

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> listener Syntax
</h4>

```typescript
page.on("dialog", async (dialog) => {
  //code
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
  dialog.accept();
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
  dialog.accept();

  // clicking the Ok button on Dialog box
  dialog.dismiss();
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

  // clicking the Ok button on Dialog box
  dialog.accept(); // text box will be empty in alert
  dialog.accept("hello"); //value is passed to TextBox

  // clicking the Ok button on Dialog box
  dialog.dismiss();
});
// clicking the button to launch the dialog
await Prompt_AlertBtn.click();
```

| Method                                                               | Simple Alert  | Confirmation Alert | Prompt alert |
| -------------------------------------------------------------------- | ------------- | ------------------ | ------------ |
| <strong> Listener</strong> `page.on("dialog", async (dialog) => {})` | Supported     | Supported          | Supported    |
| `dialog.accept()`                                                    | Supported     | Supported          | Supported    |
| `dialog.accept("i am QA Tester")`                                    | Not Supported | Not Supported      | Supported    |
| `dialog.dismiss()`                                                   | Not supported | Supported          | Supported    |
| `dialog.type()`                                                      | Supported     | Supported          | Supported    |
| `dialog.message()`                                                   | Supported     | Supported          | Supported    |

</ol>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">
6. Frame Handling
</h2>

```typescript
const frame1 = page.frameLocator("CSS/Xpath");
```

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">
7. Pages Handling
</h2>

<ol style="padding-left: 20px;">

1. Multiple Page/Tab Handling
2. Popup window Handling

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;">Steps need to follow</h4>

- Create the Browser instance (based on the Requirement)
- create the Browser Context (mandatory)
- Create the new Page(mandatory)
- create a `promise.all()` to get the page instance when we click the New page related link/button

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> 1. Multiple Page/Tab Handling</h4>

```typescript
test(" popup window handling", async () => {
  const Browser = await chromium.launch();
  const contextA = await Browser.newContext();
  const masterPage = await contextA.newPage();

  const [childPage] = await Promise.all([
    context1.waitForEvent("page"),
    masterPage.getByRole("button", { name: "New Tab" }).click(),
  ]);
});
```

- Pages are context level so wait for event is triggered in context level `context1.waitForEvent("page")`

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;"> 2. Popup window Handling </h4>

```typescript
test(" popup window handling", async () => {
  const Browser = await chromium.launch();
  const contextA = await Browser.newContext();
  const masterPage = await contextA.newPage();
  await masterPage.goto("https://testautomationpractice.blogspot.com/");

  const [popuppage] = await Promise.all([
    masterPage.waitForEvent("popup"),
    masterPage.getByText("Popup Windows").click(),
  ]);
});
```

- popup Pages are context level so wait for event is triggered in Page level `masterPage.waitForEvent("popup")`
</ol>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">8.File upload </h2>

- `singlefile.setInputFiles()` Applicable to element having attribute type ="file" i.e `<input type="file">`

<ol style="padding-left: 20px;">

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;">Single File upload type</h4>
  
  ```typescript 
  /*
  <input type="file" id="upload-single" name="upload-single" data-testid="upload-single" accept=".txt,.pdf,.png,.jpg,.csv,.xlsx" >
  */
  await singlefile.setInputFiles("/Users/praveen/Desktop/upload_draft.txt");

````

<h4 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 1px;">Multi File upload type</h4>

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Listener for file download
</h5>

```typescript
/*
<input type="file" id="upload-multiple" name="upload-multiple" data-testid="upload-multiple" multiple="" accept=".txt,.pdf,.png,.jpg,.csv,.xlsx" >
*/
await singlefile.setInputFiles(["upload_draft_1.txt","upload_draft_2.txt"]);

```

</ol>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">9.File download </h2>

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
➔ to save the file with desired name and path
</h5>

```typescript
const path1 = "test_downloadfile/newdownload_1.txt";
await download.saveAs(path1);
```
</ol>
<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">10. Mouse actions </h2>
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

</ol>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">11. Keyboard action</h2>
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
  await page.keyboard.press("A");
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ KeyBoard Release operations
</h5>

```typescript
  await page.keyboard.up("Meta");// in MACOS
  await page.keyboard.up("Control");// in Windows/Linux
```

</ol>
<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">12. Scrolling</h2>
<ol style="padding-left: 20px;">
<h3 style="color: #130bef; font-size: 18px; margin-bottom: 12px;padding-left: 0px;">Scroll using pixels</h3>

- scrollBy method starts from the Current position

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll By Y-axis
</h5>

```typescript
await page.evaluate(() => {
   window.scrollBy(0,3000)
})
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll By X-axis
</h5>

```typescript
await page.evaluate(() => {
   window.scrollBy(200,0)
})
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll By X,Y-axis
</h5>

```typescript
await page.evaluate(() => {
   window.scrollBy(200,3000)
})
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll To method
</h5>

- scrollTo method starts from the starting position

```typescript
await page.evaluate(() => {
   window.scrollTo(0,3000)
})
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ To read the current Y Position
</h5>

```typescript
const position = await page.evaluate(() => window.scrollY)  // to know the current position
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll to particular element
</h5>

```typescript
await brazilLocator.scrollIntoViewIfNeeded()
```

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll to Bottom of Page
</h5>

```typescript
await page.evaluate(() => window.scrollTo(0,document.body.scrollHeight))
```
or
```typescript
await page.keyboard.press("End")
```
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ Scroll to Top of Page
</h5>

```typescript
await page.evaluate(() => window.scrollTo(0,-document.body.scrollHeight))
```
or
```typescript
 await page.evaluate(() => window.scrollTo(0,0))
```
</ol>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">13.Authentication Popup </h2>

- `httpCredentials:{username:'admin',password:'admin'}` is option available in `context()` to pass the credentials
<ol style="padding-left: 20px;">



```typescript
//storing the credentials in browser context Level
const contextA=await browser.newContext({
        httpCredentials:{username:'admin',password:'admin'}
    })
    // launching the page using context  page
    const Masterpage=await contextA.newPage()

    // launching page with credentials
    await Masterpage.goto("http://the-internet.herokuapp.com/basic_auth")

    //page.goto("https://username:password@the-internet.herokuapp.com/basic_auth") => Not Recommended

```

</ol>
<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">14. Datepicker </h2>
<ol style="padding-left: 20px;">

- Use the Locator techniques based on the requirement
</ol>


<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">draft </h2>
<ol style="padding-left: 20px;">

</ol>

<h2 style="color: #3aa3ed; font-size: 26px; margin-bottom: 12px; text-align:center">Assertions </h2>
<ol style="padding-left: 20px;">

<table style="border-collapse: collapse; width: 100%; border: 1px solid black;">
  <thead style="text-align: center ;background-color: #00126ab1; color: #ffffff;">
    <tr>
      <th style="border: 1px solid black; padding: 8px;text-align: center">Element</th>
      <th style="border: 1px solid black; padding: 8px;text-align: center">Auto retry Assertion</th>
      <th style="border: 1px solid black; padding: 8px;text-align: center">No-Retry Assertion</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Radio Button / Checkbox</td>
      <td style="border: 1px solid black; padding: 8px;"><code>.toBeChecked()</code></td>
      <td style="border: 1px solid black; padding: 8px;">Row 1 C</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Radio Button / Checkbox</td>
      <td style="border: 1px solid black; padding: 8px;"><code>.not.toBeChecked()</code></td>
      <td style="border: 1px solid black; padding: 8px;">Row 2 C</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Textbox</td>
      <td style="border: 1px solid black; padding: 8px;"><code>.toHaveValue("")</code></td>
      <td style="border: 1px solid black; padding: 8px;">Row 2 C</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Textbox</td>
      <td style="border: 1px solid black; padding: 8px;"><code>.toHaveValue("")</code></td>
      <td style="border: 1px solid black; padding: 8px;">Row 2 C</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Text Element</td>
      <td style="border: 1px solid black; padding: 8px;"></td>
      <td style="border: 1px solid black; padding: 8px;">Row 2 C</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Textbox</td>
      <td style="border: 1px solid black; padding: 8px;"><code></code></td>
      <td style="border: 1px solid black; padding: 8px;">Row 2 C</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Textbox</td>
      <td style="border: 1px solid black; padding: 8px;"></td>
      <td style="border: 1px solid black; padding: 8px;">Row 2 C</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Textbox</td>
      <td style="border: 1px solid black; padding: 8px;"><code></code></td>
      <td style="border: 1px solid black; padding: 8px;">Row 2 C</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Textbox</td>
      <td style="border: 1px solid black; padding: 8px;"><code></code></td>
      <td style="border: 1px solid black; padding: 8px;">Row 2 C</td>
    </tr>
  </tbody>
</table>
</ol>


<h2 style="color: #ef0808; font-size: 26px; margin-bottom: 12px; text-align:center">Event Handlers</h2>
<table style="border-collapse: collapse; width: 100%; border: 1px solid black;">
  <thead style="text-align: center ;background-color: #00126ab1; color: #ffffff;">
    <tr>
      <th style="border: 1px solid black; padding: 8px;text-align: center">Event Handler</th>
      <th style="border: 1px solid black; padding: 8px;text-align: center">Syntax </th>
      <th style="border: 1px solid black; padding: 8px;text-align: center">Applicable scenario</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid black; padding: 8px;">Radio filechooser</td>
      <td style="border: 1px solid black; padding: 8px;"><code>Promise.all([ page.waitForEvent("filechooser"), uploadBtn2.click()]) </code></td>
      <td style="border: 1px solid black; padding: 8px;">File upload using button</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"> dialog</td>
      <td style="border: 1px solid black; padding: 8px;"><code>page.on("dialog", async (dialog) => {
  //code
}); </code></td>
      <td style="border: 1px solid black; padding: 8px;">Alert Handling</td>
    </tr>
</tbody>
</table>



<h2 style="color: #087F73; font-size: 26px; margin-bottom: 12px; text-align:center">Screenshot</h2>

- Supported image formats `png`,`jpeg`,`webp`

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 1. Visible page screenshot (basic Syntax)
</h5>
<ol style="padding-left: 20px;">

```typescript
page.screenshot({path:'./screenshot/Image.png'})
```



</ol>
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 2. screen shot using the type and quality option
</h5>

- for `png` format, quality option is <strong style="color: #ef0808;">not supported</strong>
- for `jpg/webp` format, quality option is <strong style="color: #006613;">supported</strong>
- Default quality for jpg is `80` & webp is `100`
- Default type is `png`
<ol style="padding-left: 20px;">

```typescript
 await  page.screenshot({
    path: "./screenshot/2_Image.jpg",
    type: "jpeg",
    quality: 70,
  });
  await  page.screenshot({
    path: "./screenshot/2_Image.png",
    type: "png"
  });
  await  page.screenshot({
    path: "./screenshot/2_Image.webp",
    type: "webp",
    quality: 70,
  });
```

</ol>
<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 3. Full page screen shot
</h5>

- it take boolean as value `fullPage: true` by default it is **false**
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
➔ 4. Screeshot of specific area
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
test.only("page screenshot - 7 buffer ", async ({ page },testinfo) => {
  const screenbuffer = await page.screenshot();
  console.log(screenbuffer.length);
  testinfo.attach('screenshot',{body:screenbuffer,contentType:'image/png'})
});
  ```
</ol>

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 8. Screenshot of Element
</h5>
<ol style="padding-left: 20px;">

```typescript
const locator = page.getByTestId("input-address");
await locator.screenshot({ path: "./screenshot/8_Element screenshot.png" });
  ```
  </ol>

<h5 style="color: #4A4A4A; font-size: 14px; margin-bottom: 12px;padding-left: 1px;">
➔ 9. Screenshot of with no background
</h5>

- omit background is not supported for `.jpg` format

<ol style="padding-left: 20px;" type=1>

```typescript
const locator = page.getByTestId("input-address");
await locator.screenshot({
  path: "./screenshot/8_Element screenshot.png",
  omitBackground: true,
});
  ```
</ol>

<h2 style="color: #087F73; font-size: 26px; margin-bottom: 12px; text-align:center"> Video Recording </h2>

- Video Recording is enabled in Context level.
- Context should be closed in order to save video else it wont save

<ol style="padding-left: 20px;" >

```typescript
//start the test code

const browsercontext=await broswer.newContext({
        recordVideo:
        {
         dir: 'videos/',
         size: {
         width: 1280,height: 720
         }
        }
    })
//code for testing


await browsercontext.close()
// reads the path of video
const videopath=await page.video()?.path()
// attach the path to Test Report
await testInfo.attach("Login Video",{
    path:videopath,
    contentType:'video/webm'
})

```
</ol>
<h2 style="color: #087F73; font-size: 26px; margin-bottom: 12px; text-align:center"> Grouping </h2>

- `test.describe()` is used to create the test group
- can create Nested groups i.e grouping inside the main group
<ol style="padding-left: 20px;" >


```typescript
test.describe('title', () => {
test('Test 1 title', async ({ page }) => {
    //test 1 code
  });

test('Test 2 title', async ({ page }) => {
    //test 2 code
  });
  // write tests as required

})'
```
  </ol>

- to run the Testcase based on group use below command
<ol style="padding-left: 20px;" >


```bash
npx playwright test --grep "Login Tests" --headed
```
</ol>
<h2 style="color: #087F73; font-size: 26px; margin-bottom: 12px; text-align:center"> Annotations </h2>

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
  test.fixme('Verify forgot password functionality',
    async ({ page }) => {

      await page.goto('https://www.saucedemo.com/');

      // Assume this feature needs to be fixed
      await page.locator('#forgot-password').click();

      await expect(page.locator('#reset-password'))
        .toBeVisible();
    }
  );

```
   </ol>

<ol style="padding-left: 20px;" >
➔ 3. test.step

```typescript
 await test.step('Step 1: Open login page', async () => {
    await page.goto('https://www.saucedemo.com/');
  });
```
</ol>

<ol style="padding-left: 20px;" >

➔ 4. test.fail
```typescript

```

</ol>

<ol style="padding-left: 20px;" >
➔ 5. test.slow

```typescript

```
</ol>

<h2 style="color: #087F73; font-size: 26px; margin-bottom: 12px; text-align:center"> Hooks </h2>
➔ 1. before all
➔ 2. before each
➔ 3. after each
➔ 4. after all

```typescript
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

<h2 style="color: #087F73; font-size: 26px; margin-bottom: 12px; text-align:center"> Tracing </h2>

```typescript
test("Tracing", async({}, testInfo) => {
    const browser= await chromium.launch()
    const context = await browser.newContext()

    // trace should initiate in context level
    await context.tracing.start({
        screenshots: true,
        snapshots: true,
        sources: true
    })


    const page = await context.newPage()
    await page.goto("https://www.demoblaze.com/index.html")


    const login = await page.locator("#login2").click()


    await page.locator("#loginusername").fill("deepthi123")
    await page.locator("#loginpassword").fill("1234")
    await page.getByRole("button",{name:'Log in'}).click()
    const welcome = page.getByText("Welcome deepthi123")
    await expect(welcome).toBeVisible()


    const tracepath = `traces/trace_${Date.now()}.zip`

// trace should be stoped and saved
    await context.tracing.stop({path: tracepath})

// to attach in HTML report
    testInfo.attach('trace', {
        path: tracepath,
        contentType: 'application/zip',
    })
    await page.waitForTimeout(5000)
})

```

<h2 style="color: #087F73; font-size: 26px; margin-bottom: 12px; text-align:center">  </h2>

<h1 style="color: #087F73; font-size: 26px; margin-bottom: 12px; text-align: center;">Page Object Model</h1>

- Page Object Model is a design pattern used in test automation to improve code reusability, maintainability, and readability.
- in POM, each webpage or application is defiened in seperate class which contains
1. Locators for web elements.
2. Methods representing user actions.
3. Page-specific operations.
- test script interact with methonds insted of webelement directly


<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;text-align: center;">Data Driven Testing</h1>
<h3 style="color: #130bef; font-size: 16px; margin-bottom: 12px;padding-left: 20px;">1. Using Json file</h3>

```typescript
const jsonpath="testData/data.json"

const logindata=JSON.parse(fs.readFileSync(jsonpath,"utf-8")) //unicode file transfer format

// for loop syntax for jsaon data
for (const {email, password, validity} of logindata) // -> flower braces is mandatory
```

- Data is accessed from the Json file using the above syntax by assigning to variable
- using for loop we can access the data from variable

<h3 style="color: #130bef; font-size: 16px; margin-bottom: 12px;padding-left: 20px;">2. Using csv file</h3>

- By default csv support is not available in playwright
- we need to install the library using below command

```bash
 npm install csv-parse   // install csv library
```
- syntax
```typescript
import fs from "fs";
import { parse } from "csv-parse/sync";

const csvpath = "testData/data.csv";

const csvfile = fs.readFileSync(csvpath, "utf-8");

const csvdata: any[] = parse(csvfile, {
  columns: true,
  skip_empty_lines: true,
});

for (const data of csvdata)
{
  console.log(data.email,data.password) // email and passwords are headers of csv file
}

```

<h3 style="color: #130bef; font-size: 16px; margin-bottom: 12px;padding-left: 20px;">3. Using Excel(xlsx) file</h3>

- below command used to install the library xlsx
-
```bash
npm install xlsx
```

- onverting the xlsx to json format

```typescript
import * as xlsx from 'xlsx'

const excelPath="testData/data.xlsx"

const excelWorkBook=xlsx.readFile(excelPath) // reads th complete excel file
const sheetNames=excelWorkBook.SheetNames[0] // reads the excel sheet name of 1st sheet (0 indicate the index of sheet)
const workSheet=excelWorkBook.Sheets[sheetNames] // reads the complete sheet 1

const excelToJsonFile:any[]=xlsx.utils.sheet_to_json(workSheet) // coverts the excel file to json file
for (const {email, password, validity} of excelToJsonFile){

}
```

````
