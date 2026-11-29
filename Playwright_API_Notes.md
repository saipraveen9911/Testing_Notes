# Playwright API Notes

## 1. Http methods

1. Post Request
2. Get Request
3. Put Request
4. Patch Request
5. Delete Request

- Postman is used for manual API testing
- `request` fixture is used instead of page in arrow function of API test

## 2. Status Code
postman token : 91dab0f3f7b9874

<table style="width: 100%; border-collapse: collapse; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; font-size: 14px; border: 1px solid #d1d5db;">
  <thead>
    <tr style="background-color: #145369; color: #ffffff;">
      <th style="padding: 12px 16px; text-align: left; font-weight: 600; width: 15%; border-right: 1px solid #23657c;">Status Code</th>
      <th style="padding: 12px 16px; text-align: left; font-weight: 600; width: 25%; border-right: 1px solid #23657c;">Reason Phrase</th>
      <th style="padding: 12px 16px; text-align: left; font-weight: 600;">Explanation</th>
    </tr>
  </thead>
  <tbody>
    <!-- 1xx Informational -->
    <tr style="background-color: #e0f2fe; color: #0369a1; font-weight: bold; border-top: 1px solid #d1d5db; border-bottom: 1px solid #d1d5db;">
      <td colspan="3" style="padding: 10px 16px;">1. 1xx: Informational</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">100</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Continue</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Server received request headers; client can proceed to send the request body.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">101</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Switching Protocols</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Requester asked the server to switch protocols (e.g., upgrading to WebSocket).</td>
    </tr>
    <!-- 2xx Success -->
    <tr style="background-color: #e0f2fe; color: #0369a1; font-weight: bold; border-top: 1px solid #d1d5db; border-bottom: 1px solid #d1d5db;">
      <td colspan="3" style="padding: 10px 16px;">2. 2xx: Success</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">200</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>OK</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Standard response for successful HTTP requests (<code style="background-color: #f3f4f6; padding: 2px 4px; border-radius: 3px;">GET</code>, <code style="background-color: #f3f4f6; padding: 2px 4px; border-radius: 3px;">PUT</code>, <code style="background-color: #f3f4f6; padding: 2px 4px; border-radius: 3px;">PATCH</code>).</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">201</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Created</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Request succeeded and a new resource was created as a result (<code style="background-color: #f3f4f6; padding: 2px 4px; border-radius: 3px;">POST</code>).</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">202</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Accepted</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Request accepted for processing, but processing has not yet finished (async tasks).</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">204</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>No Content</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Request succeeded, but server intentionally returns an empty response body (<code style="background-color: #f3f4f6; padding: 2px 4px; border-radius: 3px;">DELETE</code>).</td>
    </tr>
    <!-- 3xx Redirection -->
    <tr style="background-color: #e0f2fe; color: #0369a1; font-weight: bold; border-top: 1px solid #d1d5db; border-bottom: 1px solid #d1d5db;">
      <td colspan="3" style="padding: 10px 16px;">3. 3xx: Redirection</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">301</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Moved Permanently</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Resource has been permanently moved to a new URI; clients should update links.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">302</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Found</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Resource is temporarily located at a different URI (temporary redirect).</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">304</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Not Modified</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Cached version of resource is still valid; client uses cached copy.</td>
    </tr>
    <!-- 4xx Client Error -->
    <tr style="background-color: #e0f2fe; color: #0369a1; font-weight: bold; border-top: 1px solid #d1d5db; border-bottom: 1px solid #d1d5db;">
      <td colspan="3" style="padding: 10px 16px;">4. 4xx: Client Error</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">400</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Bad Request</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Server cannot process request due to client error (e.g., malformed JSON syntax).</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">401</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Unauthorized</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Authentication is required and has either failed or not yet been provided.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">403</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Forbidden</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Client identity is known, but server refuses access due to insufficient permissions.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">404</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Not Found</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Requested endpoint or resource ID could not be found on the server.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">405</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Method Not Allowed</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Request HTTP method is known by server but not supported by that target endpoint.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">408</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Request Timeout</strong></td>
      
      <td style="padding: 10px 16px; color: #374151;">Server timed out waiting for the complete request from the client.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">409</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Conflict</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Request conflicts with current state of resource (e.g., duplicate unique key).</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">410</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Gone</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Resource requested used to exist but is permanently removed with no forwarding address.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">415</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Unsupported Media Type</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Request entity payload format is not supported (e.g., sending XML instead of JSON).</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">422</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Unprocessable Entity</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Request syntax is correct, but payload contains semantic/business validation errors.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">429</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Too Many Requests</strong></td>
      <td style="padding: 10px 16px; color: #374151;">User has sent too many requests in a given amount of time (rate limited).</td>
    </tr>
    <!-- 5xx Server Error -->
    <tr style="background-color: #e0f2fe; color: #0369a1; font-weight: bold; border-top: 1px solid #d1d5db; border-bottom: 1px solid #d1d5db;">
      <td colspan="3" style="padding: 10px 16px;">5. 5xx: Server Error</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">500</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Internal Server Error</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Generic error indicating an unhandled exception or crash on the server.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">501</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Not Implemented</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Server does not support the functionality required to fulfill the request.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">502</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Bad Gateway</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Server acting as a gateway or proxy received an invalid response from upstream.</td>
    </tr>
    <tr style="border-bottom: 1px solid #e5e7eb;">
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">503</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Service Unavailable</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Server is temporarily overloaded, under maintenance, or cannot handle requests.</td>
    </tr>
    <tr>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><code style="background-color: #f1f5f9; color: #991b1b; padding: 2px 6px; border-radius: 4px; font-family: monospace;">504</code></td>
      <td style="padding: 10px 16px; border-right: 1px solid #e5e7eb;"><strong>Gateway Timeout</strong></td>
      <td style="padding: 10px 16px; color: #374151;">Server acting as a gateway or proxy did not receive a timely response from upstream.</td>
    </tr>
  </tbody>
</table>
assymetric assertions

playwrightai01
playwrightai1

## Post Request in API

**Syntax**

```typescript
await request.post("URL", { data: "" });
```

```typescript
const Response = await request.post(`${baseurl}/booking`, {
  data: requestBody,
});

const responsebody = await response.json(); //json format conversion
```

**Explanation**

- `request` -> API fixture
- `.post("URL", {data: requestBody});` => needs **url** need to send post request ,**requestBody** what data we going to send

### Convert response to json

```typescript
const Responsebody = await Response.json();
```

**Explanation**

- `response.json()` used to convert the received data to json format

### Post Request Validation

```typescript
expect(Response.status()).toBe(200);
expect(Response.statusText()).toBe("OK");
expect(Responsebody).toHaveProperty("bookingid");
expect(Responsebody.bookingid).toEqual(expect.any(Number));
```

**Explanation**

- `.status(number)` Read the status code from response
- `.statusText(string)` Read status text from response
- `.toHaveProperty(string)` Check wether the given property is present or not
- `Responsebody.bookingid` Read the particular property (eq: bookingid)
- `.toEqual(expect.any(Number))` checks the value is matching to the given property in post or not

## Get Request in API
* get request is used to read the data through API

**Syntax**

```typescript
request.get(`${baseurl}/booking/${bookingid}`)
```