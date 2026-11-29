# Interview By AI Gemini
### Q1. "In Playwright with TypeScript, why is every action and assertion asynchronous (returning a `Promise`), and what actually happens under the hood if you forget to put `await` before a line like `page.locator('#submit').click()`?"

>_"Playwright commands are asynchronous because the Playwright test runner executes in Node.js while the browser runs in a separate process over a WebSocket/RPC connection. Every action—like `.click()`—involves over-the-wire communication plus Playwright's built-in actionability checks (checking visibility, stability, and enabled state). Returning a `Promise` lets Node stay non-blocking while waiting for the browser to finish.
>
>If you forget `await` on `page.locator('#submit').click()`, the `Promise` is created and left floating. Execution immediately moves to the next line without waiting for the click or actionability checks to complete—causing race conditions, missed assertions, or unhandled rejections if the action later fails."

