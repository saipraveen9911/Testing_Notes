## Typescript Commands



## Playwright commands

| Command                                         | Description                                           |
| ----------------------------------------------- | ----------------------------------------------------- |
| `npm init playwright@latest`                    | Install Playwright library in project                 |
| `npx playwright install`                        | install playwright browsers (chromium/firefox/webkit) |
| `npx playwright install --with-deps `           | installs OS libraries along with browsers             |
| `npx playwright test`                           | Run all tests in  headless                            |
| `npx playwright test tests/home.spec.ts`        | Run only particular tests                             |
| `npx playwright test -g 'has a title'`          | tests whose name matches                              |
| `npx playwright test --project=chromium`        | Run the Test on chrome browser only                   |
| `npx playwright test --headed`                  | Run all tests in Headed mode                          |
| `npx playwright test --ui`                      | Run all Tests in UI mode                              |
| `npx playwright test --debug`                   | Run all Tests in debug mode                           |
| `npx playwright test --workers=1`               | Run all tests **No Parallelism**                      |
| `npx playwright test --reporter=list`           | Run all tests and give report in list(console output) |
| `npx playwright test --last-failed`             | Run last failed Test                                  |
| `npx playwright show-report`                    | Show the Run reports                                  |
| `npx playwright codegen https://playwright.dev` | Opens the Codegen UI to record step                   |

## External Modules installation commands