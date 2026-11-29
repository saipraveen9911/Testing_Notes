<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">General and Core Concepts</h2>

### Q1. What is Playwright?
**Playwright** is an open-source automation framework used for testing web applications , API's across Multiple browsers.
Follows webSocket protocol
**Key Features:**
1. Cross Browser or cross Platform support
2. Multi Language Support (eg: java, typescript etc)
3. Built in Auto-waiting Mechanism
4. Inbuilt screenshot and video recording
5. Inbuilt traceability
6. Multiple  Reports
7. Browser Context isolation
8. Parallel Execution
9. Network Interception
10. Multiple Debugging tool
11. Auto retries

| **Feature**                          | **Playwright**                                              | **Selenium**                                                |
| ------------------------------------ | ----------------------------------------------------------- | ----------------------------------------------------------- |
| **Architecture**                     | Direct **WebSocket** connection (bi-directional, fast).     | **WebDriver HTTP** protocol (request-response per command). |
| **Auto-Waiting**                     | Built-in for all actions and assertions.                    | Requires manual Explicit/Fluent waits.                      |
| **Browsers Supported**               | Chromium, Firefox, WebKit (bundled out-of-the-box).         | Chrome, Firefox, Edge, Safari (requires driver management). |
| **Built-in Test Runner & Reporting** | Included (`@playwright/test`, HTML reporter, Trace Viewer). | Needs external runners (TestNG, JUnit, PyTest, Allure).     |
| **API Testing & Network Mocking**    | Built-in (`APIRequestContext`, `page.route()`).             | Needs external libraries (RestAssured, WireMock).           |
| **Multi-Tab / Frames / Shadow DOM**  | Handled seamlessly with native locators.                    | Requires explicit `switchTo()` commands.                    |
>[!IMPORTANT]
>**Playwright** is an open-source end-to-end test automation framework created by **Microsoft** for testing modern web applications and APIs across **Chromium, Firefox, and WebKit** using languages like **TypeScript, JavaScript, Python, Java, and C#**.
>
> * **Key Strengths:** Fast WebSocket architecture, built-in auto-waiting, isolated `BrowserContext` parallel execution, native API testing/network mocking, Codegen, and Trace Viewer.

### Q2. What are the key features of Playwright?
>[!IMPORTANT]
>1. **Fast WebSocket Architecture:** Bi-directional communication with Chromium, Firefox, and WebKit across Windows, macOS, and Linux.
>2. **Built-in Auto-Waiting & Web-First Assertions:** Automatically waits for element actionability and retries assertions, drastically reducing test flakiness.
>3. **BrowserContext Isolation:** Lightweight, isolated sessions enable fast parallel execution and multi-user testing in a single browser instance.
>4. **Native API Testing & Network Mocking:** Built-in `APIRequestContext` and `page.route()` allow combining UI and API tests or mocking server responses.
>5. **Seamless Frames, Tabs & Shadow DOM:** Handles `iframe`, multiple tabs, file uploads/downloads, and Shadow DOM natively.
>6. **Powerful Debugging Suite:** Includes **Trace Viewer**, **Codegen**, **UI Mode**, and built-in **HTML Reporting** without external plugins.

### Q3. What is websocket protocol?


### Q4. What languages does Playwright support?
* Playwright officially supports **TypeScript, JavaScript, Python, Java, and C# (.NET)** across Windows, macOS, and Linux. **TypeScript/JavaScript** is the most widely used because it includes the full `@playwright/test` runner, strong type safety, and fastest feature updates

|**Language**|**Package / Ecosystem**|**Popular Test Runners**|
|---|---|---|
|**TypeScript / JavaScript**|`@playwright/test` (npm)|Built-in Playwright Test Runner _(recommended)_|
|**Python**|`playwright` / `pytest-playwright` (pip)|Pytest, Unittest|
|**Java**|`com.microsoft.playwright` (Maven/Gradle)|JUnit 5, TestNG|
|**C# (.NET)**|`Microsoft.Playwright` (NuGet)|NUnit, MSTest, xUnit|
### Q4. How is Playwright different from Selenium?
>[!Interview]
"The biggest difference between **Playwright** and **Selenium** is **architecture and reliability**. Selenium uses the W3C WebDriver HTTP protocol with separate driver binaries, which requires manual explicit waits and external frameworks for reporting, API testing, and debugging. Playwright uses a direct, persistent WebSocket connection with built-in auto-waiting, lightweight `BrowserContext` isolation for fast parallel runs, native API testing/network mocking, and out-of-the-box tools like Trace Viewer and Codegen—making modern web automation much faster and far less flaky."

>[!Important]
>1.  **Architecture:** Playwright uses a fast, bi-directional **WebSocket** connection directly with browsers, whereas Selenium uses **HTTP requests** via W3C WebDriver binaries.
>2. **Auto-Waiting:** Playwright has built-in actionability auto-waits and auto-retrying assertions, while Selenium requires manual `WebDriverWait` handling.
>3. **All-in-One Tooling:** Playwright includes `@playwright/test`, **Trace Viewer**, **Codegen**, **UI Mode**, **API testing**, and **network mocking** out-of-the-box; Selenium needs external runners and libraries (TestNG, RestAssured, Allure).
>4. **Isolation:** Playwright's `BrowserContext` creates isolated sessions in milliseconds, while Selenium launches full browser instances.
>5. **Where Selenium Still Wins:** Real macOS Safari / legacy browser testing and mobile native automation via Appium.

### Q5. What are the components of Playwright?
```mermaid
flowchart TD
    PW["1. Playwright Object<br/>(Entry point to browser engines)"] --> BR["2. Browser<br/>(Chromium / Firefox / WebKit instance)"]
    BR --> BC1["3. BrowserContext 1<br/>(Isolated incognito session)"]
    BR --> BC2["3. BrowserContext 2<br/>(Isolated incognito session)"]
    BC1 --> P1["4. Page 1<br/>(Single browser tab/popup)"]
    BC1 --> P2["4. Page 2<br/>(Second tab in same session)"]
    P1 --> FR["5. Frame / FrameLocator<br/>(Main frame & nested iframes)"]
    FR --> LOC["6. Locator<br/>(Auto-waiting element handle)"]
    P1 --> API["7. APIRequestContext<br/>(Direct REST API calls)"]
```

>[!Important]
>Playwright follows a clean hierarchical architecture:
>1. **Playwright:** Root library entry point providing `chromium`, `firefox`, `webkit`, and `request`.
>2. **Browser:** A running browser instance (`chromium.launch()`).
>3. **BrowserContext:** A lightweight, isolated incognito-like session with separate cookies and storage—enabling fast parallel tests and multi-user scenarios.
>4. **Page:** A single browser tab or popup window inside a `BrowserContext`.
>5. **Frame / FrameLocator:** Handles the main document and nested `<iframe>` elements seamlessly.
>6. **Locator:** Auto-waiting, re-evaluating element references (`getByRole()`, `locator()`) used for actions and assertions.
>7. **APIRequestContext:** Built-in HTTP client (`request` fixture) for REST API testing and data setup.
>8. **Test Runner & Tools:** `@playwright/test` runner, auto-retrying `expect` assertions, **Trace Viewer**, **Codegen**, and **UI Mode**.
### Q6. What is a BrowserContext in Playwright?

```mermaid
flowchart TD
    BR["Browser Instance<br/>(Single Chromium / Firefox / WebKit Process)"]
    BR --> BC1["BrowserContext 1<br/>(User A: Admin Session)<br/>Separate Cookies & Storage"]
    BR --> BC2["BrowserContext 2<br/>(User B: Customer Session)<br/>Separate Cookies & Storage"]
    BC1 --> P1["Page 1 (Tab 1)"]
    BC1 --> P2["Page 2 (Tab 2 - Shares User A Session)"]
    BC2 --> P3["Page 1 (Tab 1 - Isolated User B Session)"]
```
>[!Important]
A **`BrowserContext`** is a lightweight, isolated incognito-like session inside a single `Browser` instance. Each context has its own separate **cookies, `localStorage`, `sessionStorage`, cache, and device/permission settings**.
>**Why it matters:**
>1. **Fast Parallel Execution:** Creates isolated sessions in milliseconds without launching new browsers.
>2. **Zero Test Interference:** Prevents login sessions or state from leaking between tests.
>3. **Multi-User Testing:** Lets you run multiple logged-in roles (e.g., Admin + Customer) simultaneously in a single test.
### Q7. What is a Locator?
### Q8. How is auto-waiting implemented in Playwright?
### Q9. What is the role of Expect?
### Q10. What is the difference between Page and Context?

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">Browser and Element Interactions</h2>

<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q11. How do you handle a browser in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q12. What is the use of Headless mode in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q13. How do you capture screenshot in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q14. How do you record video in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q15. How do you handle multiple tabs in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q16. How do you handle popups in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q17. How do you handle frames in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q18. How do you run tests in parallel?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q19. How do you configure test retries?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q20. How do you capture API response in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q21. How do you mock APIs in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q22. How do you handle authentication?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q23. How do you integrate Playwright with CI/CD?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q24. How do you debug tests in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q25. How do you generate test report in Playwright?</h3>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">Automation Strategies and Scenarios</h2>

<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q26. What is Page Object Model (POM) in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q27. How do you wait in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q28. How do you handle file upload?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q29. How do you handle scrolling in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q30. How do you handle alerts in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q31. How do you perform drag and drop?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q32. How do you handle network failures?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q33. How do you test on mobile devices?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q34. How do you test login functionality?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q35. How do you handle cookies in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q36. What is Trace Viewer in Playwright?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q37. How do you generate trace?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q38. How do you perform visual testing?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q39. How do you test file download?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q40. How do you test WebSockets?</h3>

<h2 style="color: #087F73; font-size: 20px; margin-bottom: 12px;">Advanced Performance and Maintenance</h2>

<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q41. How do you handle slow network?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q42. How do you test accessibility?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q43. How do you handle sessions and storage?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q44. How do you test in different browsers?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q45. How do you handle dynamic content?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q46. How do you structure a Playwright project?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q47. How do you test performance?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q48. How do you handle flaky tests?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q49. How do you test on different environments?</h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q50. How do you keep tests stable?</h3>


<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q1. what are the annotations supported by playwright </h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q2. how to enable traces in playwright </h3>
<h3 style="color: #405A78; font-size: 14px; margin-bottom: 12px;">Q4. what are the hooks supported by playwright? </h3>

Network interception
mocking api
sql injection