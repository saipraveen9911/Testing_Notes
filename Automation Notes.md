# TypeScript & Playwright for Test Automation Engineers: Comprehensive Career Reference

## Table of Contents

- [TypeScript for Test Automation Engineers: Comprehensive Career Reference](#typescript-for-test-automation-engineers-comprehensive-career-reference)
  - [Table of Contents](#table-of-contents)
  - [1. Variables \& Scoping](#1-variables--scoping)
    - [Syntax \& Example](#syntax--example)
  - [2. Data Types \& Type System](#2-data-types--type-system)
    - [2.1 Primitive Types](#21-primitive-types)
    - [2.2 Special Types](#22-special-types)
    - [2.3 Union \& Literal Types](#23-union--literal-types)
    - [2.4 Non-primitive dataTypes](#24-non-primitive-datatypes)
    - [2.5 Type Assertions (`as`) \& Type Guards](#25-type-assertions-as--type-guards)
  - [3. Operators](#3-operators)
    - [3.1. Arithmetic Operator](#31-arithmetic-operator)
    - [3.2. Assignment Operators](#32-assignment-operators)
    - [3.3. Comparison Operator](#33-comparison-operator)
    - [3.4. Logical Operator](#34-logical-operator)
    - [3.5. Increment or Decrement Operator](#35-increment-or-decrement-operator)
    - [3.6. Ternary Operator](#36-ternary-operator)
    - [3.7 Strict Equality vs Loose Equality](#37-strict-equality-vs-loose-equality)
    - [3.8 Optional Chaining (`?.`) \& Nullish Coalescing (`??`)](#38-optional-chaining---nullish-coalescing-)
  - [4. Control Flow \& Loops in Automation](#4-control-flow--loops-in-automation)
    - [4.1 if-else condition](#41-if-else-condition)
    - [4.2 switch case](#42-switch-case)
    - [4.3 `for Loop`](#43-for-loop)
    - [4.4 `for...of` vs `for...in` vs `forEach`](#44-forof-vs-forin-vs-foreach)
    - [4.5 while loop](#45-while-loop)
    - [4.6 do while](#46-do-while)
  - [5. Functions](#5-functions)
    - [5.1 Named Functions vs Arrow Functions vs anonymous function](#51-named-functions-vs-arrow-functions-vs-anonymous-function)
    - [5.2 Optional and Default Parameters](#52-optional-and-default-parameters)
    - [5.3 Rest Parameters in Automation Helpers](#53-rest-parameters-in-automation-helpers)
  - [6. Arrays \& High-Order Array Methods](#6-arrays--high-order-array-methods)
    - [6.1 declaration \& initialization](#61-declaration--initialization)
    - [6.2 Array methods](#62-array-methods)
      - [6.2.1 push()](#621-push)
      - [6.2.2 unshift()](#622-unshift)
      - [6.2.3 pop()](#623-pop)
      - [6.2.4 shift()](#624-shift)
      - [6.2.5 splice()](#625-splice)
      - [6.2.6 slice()](#626-slice)
      - [6.2.7 lastIndexOf()](#627-lastindexof)
      - [6.2.8 includes()](#628-includes)
      - [6.2.9 sort()](#629-sort)
      - [6.2.10 reverse()](#6210-reverse)
      - [6.2.11 join()](#6211-join)
  - [7. Tuples \& Enums](#7-tuples--enums)
    - [7.1 Tuples](#71-tuples)
    - [7.2 Enums](#72-enums)
  - [8. Objects, Interfaces \& Type Aliases](#8-objects-interfaces--type-aliases)
    - [8.1 Interfaces](#81-interfaces)
    - [8.2 Type Aliases](#82-type-aliases)
    - [8.3 Interface Extension vs Intersection Types](#83-interface-extension-vs-intersection-types)
  - [9. Object-Oriented Programming (OOP)](#9-object-oriented-programming-oop)
    - [9.1 Class \& Object](#91-class--object)
    - [9.2 Encapsulation \& Access Modifiers](#92-encapsulation--access-modifiers)
    - [9.3 Parameter Properties (Constructor Shortcut)](#93-parameter-properties-constructor-shortcut)
    - [9.4 Inheritance (`extends` \& `super`)](#94-inheritance-extends--super)
    - [9.5 Polymorphism \& Method Overriding](#95-polymorphism--method-overriding)
    - [9.6 Abstraction (`abstract` Classes \& Methods)](#96-abstraction-abstract-classes--methods)
    - [9.7 Interfaces with Classes (`implements`)](#97-interfaces-with-classes-implements)
    - [9.8 Static Members (`static`)](#98-static-members-static)
    - [9.9 Getters \& Setters (`get` and `set`)](#99-getters--setters-get-and-set)
    - [9.10 OOP Concepts in Automation Frameworks: Summary](#910-oop-concepts-in-automation-frameworks-summary)
  - [10. Asynchronous TypeScript (`Promise`, `async/await`)](#10-asynchronous-typescript-promise-asyncawait)
    - [10.1 Typing Promises](#101-typing-promises)
    - [10.2 Parallel Asynchronous Operations with `Promise.all`](#102-parallel-asynchronous-operations-with-promiseall)
    - [10.3 Resilient Test Automation with `Promise.allSettled`](#103-resilient-test-automation-with-promiseallsettled)
  - [11. TypeScript Generics in Automation](#11-typescript-generics-in-automation)
    - [11.1 Generic Functions \& API Wrappers](#111-generic-functions--api-wrappers)
    - [11.2 Generics with Constraints](#112-generics-with-constraints)
  - [12. Utility Types for Test Data Management](#12-utility-types-for-test-data-management)
  - [13. Error Handling \& Type-Safe Assertions in Automation](#13-error-handling--type-safe-assertions-in-automation)
  - [14. Modules, Imports \& `tsconfig.json` Path Aliases](#14-modules-imports--tsconfigjson-path-aliases)
    - [14.1 Exporting \& Importing](#141-exporting--importing)
    - [14.2 Recommended `tsconfig.json` for Automation](#142-recommended-tsconfigjson-for-automation)
  - [15 Shell/Terminal Commands](#15-shellterminal-commands)

---
## 1. Variables & Scoping

In TypeScript automation frameworks, 95% of declarations should be `const`, with `let` reserved for mutable loop counters or state toggles. `var` is legacy and should be avoided.

| Keyword | Scope      | Reassignable? | Redeclarable? | Hoisted?          | Automation Best Practice                                                 |
| :------ | :--------- | :------------ | :------------ | :---------------- | :----------------------------------------------------------------------- |
| `const` | Block `{}` | ❌ No         | ❌ No         | No (TDZ)          | **Default choice** for locators, page instances, test data, and configs. |
| `let`   | Block `{}` | ✅ Yes        | ❌ No         | No (TDZ)          | Use for retry counts, dynamic locators, polling loops.                   |
| `var`   | Function   | ✅ Yes        | ✅ Yes        | Yes (`undefined`) | ❌ **Do not use**; causes scope leak issues across async test steps.     |

### Syntax & Example

```typescript
// Prefer const for page handles and locators
const baseUrl: string = "https://automationexercise.com";

// Use let only when values need reassignment
let retryAttempts: number = 0;
retryAttempts += 1;
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Using `const` protects against unintentional locator or context reassignments mid-test. Avoid `var` completely because variables declared with `var` leak out of loops and conditional blocks into the enclosing function.

</div>

---

## 2. Data Types & Type System

TypeScript guarantees compile-time safety, preventing `TypeError: undefined is not a function` during test runs.

```mermaid
flowchart TD
    A[datatypes] --> B[Primitive]
    A --> C[Non Primitive]
```

### 2.1 Primitive Types

- **`string`**: Textual data enclosed in single quotes, double quotes, or backticks (template literals).
- **`number`**: Double-precision 64-bit floating point numbers (integers, floats, Infinity, NaN).
- **`boolean`**: Logical values: either true or false.
- **`null`**: An intentional absence of any object value.
- **`undefined`**: A variable that has been declared but not assigned a value.
- **`bigint`**: Large integers beyond the safe integer limit for number (> 2^53 - 1).
- **`symbol`**: Unique and immutable identifier, often used as private object keys.

**Syntax & example**

```typescript
let testCaseName: string = "Verify User Login";
let timeoutMs: number = 30000;
let isHeadless: boolean = true;
let sessionToken: null = null;
let serverResponse: undefined = undefined;
let bigId: bigint = 9007199254740991n;
const uniqueKey: symbol = Symbol("testId");
```

```mermaid
flowchart TD
    A[Primitive] --> B[string]
    A --> C[number]
    A --> D[boolean]
    A --> E[null]
    A --> F[undefined]
    A --> G[bigint]
    A --> H[symbol]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Primitive types are stored on the **stack** and compared by **value**. Modifying a variable holding a primitive creates an independent copy and will not mutate other variables.

</div>

### 2.2 Special Types

- **`any`**: Turns off type checking. Avoid in automation code except when dealing with arbitrary 3rd party payloads.
- **`unknown`**: Safe alternative to `any`. You must narrow or cast before operating on it.
- **`void`**: Used as a function return type when nothing is returned.
- **`never`**: Represents functions that never return (e.g., throwing an unhandled framework exception).

```typescript
// unknown requires narrowing
function processApiResponse(payload: unknown): void {
  if (typeof payload === "string") {
    console.log(payload.toUpperCase());
  }
}
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Do not rely on `any` to silence compilation errors in test suites. Using `any` defeats TypeScript's auto-completion and compile-time validation. Use `unknown` with type guards whenever handling unpredictable third-party API payloads.

</div>

### 2.3 Union & Literal Types

Union and literal types eliminate invalid test parameters and hardcoded magic strings.

```typescript
// Literal union type
type Environment = "dev" | "qa" | "staging" | "prod";
type BrowserType = "chromium" | "firefox" | "webkit";

function launchBrowser(browser: BrowserType, env: Environment): void {
  console.log(`Running on ${browser} in ${env}`);
}

launchBrowser("chromium", "qa"); // Valid
// launchBrowser("safari", "qa"); // Compile error: Argument of type '"safari"' is not assignable
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Union types (`|`) are essential in test frameworks to limit valid inputs for test execution configurations (e.g., restricting viewport sizes, user personas, or environments).

</div>

### 2.4 Non-primitive dataTypes

**Non-primitive types store collections of values or complex entities.**

- **`Object`**: Key-value collections representing structured data, page states, or configs.
- **`Array`**: Ordered collections of elements of a specified type.
- **`Function`**: Executable blocks of code, closures, and callbacks.
- **`Class`**: Blueprints for creating objects, used heavily in Page Object Model (POM) design.
- **`Tuple (TypeScript-specific)`**: Fixed-length arrays with predefined types at specific positions.
- **`Enum (TypeScript-specific)`**: A way of giving user-friendly names to sets of numeric or string constants.
- **`Interface & Type aliases (TypeScript-specific)`**: Compile-time non-primitive contracts used to define shapes of data and fixtures.

**Syntax & example**

```typescript
//Object
let userConfig: { username: string; role: string } = {
  username: "admin_user",
  role: "superadmin",
};

//Array
let browsers: string[] = ["chromium", "firefox", "webkit"];
let statusCodes: Array<number> = [200, 201, 204];

//function
const clickElement = (selector: string): void => {
  console.log(`Clicking ${selector}`);
};

//class
class LoginPage {
  url: string = "/login";
  open(): void {
    console.log(`Navigating to ${this.url}`);
  }
}

//Tuple
let endpointInfo: [string, number] = ["/api/v1/auth", 200];

//Enum
enum Environment {
  DEV = "dev",
  STAGING = "staging",
  PROD = "prod",
}
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Non-primitive types are passed by **reference**. If you pass a test configuration object to a helper function that mutates a property, that change affects all downstream test steps sharing that object reference. Use spread syntax `{ ...config }` or `structuredClone(config)` to prevent shared state contamination.

</div>

### 2.5 Type Assertions (`as`) & Type Guards

In automation, API responses or third-party JSON files often return `unknown` or general types. Assertions and guards allow type-safe access.

```typescript
// Type Assertion ('as')
const rawResponse: unknown = { id: 101, username: "admin" };
interface AuthUser {
  id: number;
  username: string;
}
const user = rawResponse as AuthUser;
console.log(user.username);

// Type Guard (typeof & instanceof)
function formatLocator(selectorOrElement: string | object): void {
  if (typeof selectorOrElement === "string") {
    console.log(`Selecting element via CSS: ${selectorOrElement}`);
  } else {
    console.log(`Working directly with element handle`);
  }
}
```

---

## 3. Operators

### 3.1. Arithmetic Operator

- The Arithmetic operators are used to perform mathematical operations.

<strong style="color: #236477;">Key Points:</strong>

- `+` ⇒ Used to perform Addition
- `-` ⇒ Used to perform subtraction
- `*` ⇒ Used to Perform Multiplication
- `/` ⇒ Used to Perform Division (Returns Quotient)
- `%` ⇒ Used to perform modulus Operation (Returns Remainder)

```typescript
let a: number = 10;
let b: number = 3;

// addition
console.log(`addition of ${a} and ${b} is ${a + b}`);

// subtraction
console.log(`subtraction of ${a} and ${b} is ${a - b}`);

// multiplication
console.log(`multiplication of ${a} and ${b} is ${a * b}`);

// division. returns quotient
console.log(`division of ${a} and ${b} is ${a / b}`);

// modulus returns remainder
console.log(`modulus of ${a} and ${b} is ${a % b}`);
```

**Output:**

```text
addition of 10 and 3 is 13
subtraction of 10 and 3 is 7
multiplication of 10 and 3 is 30
division of 10 and 3 is 3.3333333333333335
modulus of 10 and 3 is 1
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Be cautious when adding numbers retrieved from web element attributes or input fields (e.g., `await locator.inputValue()`). They are strings and using `+` performs string concatenation unless explicitly parsed with `Number()` or `parseInt()`.

</div>

### 3.2. Assignment Operators

- It is used to assign a computed value directly to a variable after performing an arithmetic operation.

<strong style="color: #236477;">Key Points:</strong>

- `+=` ⇒ Add and assign
- `-=` ⇒ Subtract and assign
- `*=` ⇒ Multiply and assign
- `/=` ⇒ Divide and assign (Stores Quotient)
- `%=` ⇒ Modulus and assign (Stores Remainder)
- `**=` ⇒ Exponent and assign

**Syntax & Example**

```typescript
let a: number = 20;

// Addition
console.log(`addition using assignment operator ${(a += 5)}`); // 25

// Subtraction
console.log(`Subtraction using assignment operator ${(a -= 5)}`); // 20

// Multiplication
console.log(`multiplication using assignment operator ${(a *= 5)}`); // 100

// Division
console.log(`division using assignment operator ${(a /= 5)}`); // 20

// Modulus
console.log(`modulus using assignment operator ${(a %= 6)}`); // 2

// Exponential
console.log(`exponential using assignment operator ${(a **= 3)}`); // 8
```

**Output:**

```text
addition using assignment operator 25
Subtraction using assignment operator 20
multiplication using assignment operator 100
division using assignment operator 20
modulus using assignment operator 2
exponential using assignment operator 8
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Assignment operators mutate the variable in place. Ensure variables modified by assignment operators are declared with `let`, never `const`.

</div>

### 3.3. Comparison Operator

- It is used to perform comparison between two variables or values and returns a boolean result (`true` or `false`).

<strong style="color: #236477;">Key Points:</strong>

- `>` ⇒ Greater Than Operator
- `<` ⇒ Less than Operator
- `>=` ⇒ Greater than or equal to Operator
- `<=` ⇒ Less than or equal to operator
- `==` ⇒ Equal operator (loose equality)
- `===` ⇒ Strict equals operator (checks value AND type)
- `!=` ⇒ Not Equal to operator

**Syntax & Example**:

```typescript
let a: number = 10;
let b: number = 20;
let c: any = "10";

// Greater Than
console.log(`this is Greater than ${a > b}`);

// Less Than
console.log(`this is Less than ${a < b}`);

// Greater than or equal to
console.log(`this is greater than or equal to ${a >= b}`);

// Less than or Equal to
console.log(`this is less than or equal to ${a <= b}`);

// Equals
console.log(`this is equal to ${a == c}`);

// Strict Equals
console.log(`this is strict equal to ${a === c}`);

// Not Equals
console.log(`this not equal to ${a != b}`);
```

**Output:**

```text
this is Greater than false
this is Less than true
this is greater than or equal to false
this is less than or equal to true
this is equal to true
this is strict equal to false
this is not equal to true
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Always use `===` and `!==` in assertion blocks and conditions to prevent silent bugs caused by JavaScript type coercion.

</div>

### 3.4. Logical Operator

- It is used to perform comparisons between boolean expressions or conditions and returns `true` or `false`.

<strong style="color: #236477;">Key Points:</strong>

- `&&` ⇒ AND Operator (both conditions must be true)
- `||` ⇒ OR Operator (at least one condition must be true)
- `!` ⇒ NOT Operator (inverts boolean result)

**Syntax & Example**

```typescript
let a: number = 5;
let b: number = 10;
let d: number = 15;

console.log(`this is logical AND operator ${a < b && a < d}`);
console.log(`this is logical OR operator ${a < b || a > d}`);
console.log(`this is logical NOT operator ${!(a < b)}`);
```

**Output:**

```text
this is logical AND operator true
this is logical OR operator true
this is logical NOT operator false
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Logical operators use **short-circuit evaluation**: in `expr1 && expr2`, if `expr1` is false, `expr2` is never evaluated. In `expr1 || expr2`, if `expr1` is true, `expr2` is skipped.

</div>

### 3.5. Increment or Decrement Operator

- It is used to increment or decrement the value of a numeric variable by 1.

<strong style="color: #236477;">Key Points:</strong>

- `i++` ⇒ Post-increment (uses current value first, then increments)
- `i--` ⇒ Post-decrement (uses current value first, then decrements)
- `--i` ⇒ Pre-decrement (decrements first, then returns updated value)
- `++i` ⇒ Pre-increment (increments first, then returns updated value)

**Syntax & Example**

```typescript
let i = 1,
  j = 10,
  k = 20,
  l = 30;

// post increment
console.log(`the value of i: ${i}`);
console.log(`The value of i after post increment is ${i++}`);

// pre increment
console.log(`the value of j: ${j}`);
console.log(`The value of j after pre increment is ${++j}`);

// post decrement
console.log(`the value of k: ${k}`);
console.log(`The value of k after post decrement is ${k--}`);

// pre decrement
console.log(`the value of l: ${l}`);
console.log(`The value of l after pre decrement is ${--l}`);
```

**Output:**

```text
the value of i: 1
The value of i after post increment is 1
the value of j: 10
The value of j after pre increment is 11
the value of k: 20
The value of k after post decrement is 20
the value of l: 30
The value of l after pre decrement is 29
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Be mindful when using post-increment inside retry counter conditions: `while (retryCount++ < maxRetries)` compares the counter _before_ updating it.

</div>

### 3.6. Ternary Operator

- The conditional (ternary) operator takes three operands and serves as a clean, single-line shorthand for an `if-else` statement.

<strong style="color: #236477;">Key Points:</strong>

- Formatted as `condition ? valueIfTrue : valueIfFalse`.
- Frequently used in test assertions, setting dynamic timeout flags, or picking environment URLs.

<!-- SYNTAX -->
<div style="background-color: #F1F5F9;
            border-left: 4px solid #64748B;
            padding: 12px 16px;
            margin: 15px 0;">

<strong style="color: #40577A;
               font-size: 14px;">
SYNTAX
</strong>

<pre style="color: #40577A;
            font-size: 14px;
            margin-bottom: 0;"><code>condition ? statement if true : statement if false;</code></pre>

</div>

**Example**

```typescript
let a: number = 50;
console.log(
  `the output is ${a > 20 ? "given value is greater than 20" : "given value is less than 20"}`,
);
```

**Output:**

```text
the output is given value is greater than 20
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Avoid deeply nested ternary operators (`a ? b : c ? d : e`) in automation frameworks. They harm readability for test maintainers; use standard `switch` or `if-else` blocks for multi-condition branching.

</div>

### 3.7 Strict Equality vs Loose Equality

- `===` / `!==`: Strict comparison (compares value and type). **Always use this.**
- `==` / `!=`: Loose comparison (performs type coercion). Avoid.

```typescript
const statusCode: any = "200";
console.log(statusCode === 200); // false (string !== number)
console.log(statusCode == 200); // true (string coerced to number)
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Loose equality `==` evaluates `0 == ''`, `null == undefined`, and `false == '0'` as `true`. This can lead to false positives in test assertions.

</div>

### 3.8 Optional Chaining (`?.`) & Nullish Coalescing (`??`)

- Crucial when asserting nested API responses or optional configuration settings.

```typescript
interface TestConfig {
  retries?: number;
  user?: {
    profile?: {
      email?: string;
    };
  };
}

const config: TestConfig = {};

// Optional chaining safely returns undefined if any property is nullish
const email = config.user?.profile?.email;

// Nullish Coalescing: fallback only if null or undefined (preserves 0 and false)
const testRetries = config.retries ?? 3; // defaults to 3
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Use `??` instead of `||` for default config values. The `||` operator treats `0`, `""`, and `false` as falsy, which unintentionally overrides legitimate test settings (e.g., `retries: 0`).

</div>

---

## 4. Control Flow & Loops in Automation

### 4.1 if-else condition

- It is a control flow statement used to execute an `if` block statement only when a specific condition is true.
- `if-else` or `if-else if-else` are one-time execution blocks.
- Nested If statements are possible.

```typescript
// If condition
if (true) {
  console.log("i am inside the if Condition");
}

// If else
if (false) {
  console.log("i am inside the if Condition");
} else {
  console.log("i am inside the else block");
}

// if elseif
if (false) {
  console.log("i am inside the if Condition");
} else if (true) {
  console.log("i am inside the else if block");
} else {
  console.log("i am inside the else block");
}
```

**Flowchart**

```mermaid
flowchart TD
    A([Start]) --> B[Evaluate Condition]
    B --> C{Condition True?}
    C -->|Yes| D[Execute If Block]
    C -->|No| E[Else block]
    D --> F([End])
    E --> F
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Do not use `if-else` to handle conditional UI timing or element waits. Always use framework-level explicit assertions or auto-waiting locators instead of conditional checks that can mask flakiness.

</div>

### 4.2 switch case

- A switch case statement is a decision-making control flow statement used to execute one block of code from multiple alternatives based on the value of a given expression.
- It provides an alternative to multiple if-else-if statements when comparing a single expression against multiple possible values.
- Matches case values using strict equality (`===`).

```typescript
let expression = "case1";

switch (expression) {
  case "case1":
    // Code block 1
    break;

  case "case2":
    // Code block 2
    break;

  case "case3":
    // Code block 3
    break;

  default:
    // Default code block
    break;
}
```

**Flowchart**

```mermaid
flowchart TD
    A([Start]) --> B[Evaluate Expression]
    B --> C{Matching Case?}
    C -->|Case 1| D[Execute Case 1]
    C -->|Case 2| E[Execute Case 2]
    C -->|Case 3| F[Execute Case 3]
    C -->|No Match| G[Execute Default]
    D --> H([End])
    E --> H
    F --> H
    G --> H
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Always include a `default` case in test automation driver factories or environment switches. If an unsupported browser or environment name is passed, throw an informative error immediately.

</div>

### 4.3 `for Loop`

- A for loop is an entry-controlled looping statement used to execute a block of code repeatedly as long as a specified condition evaluates to true.

<!-- SYNTAX -->
<div style="background-color: #F1F5F9;
            border-left: 4px solid #64748B;
            padding: 12px 16px;
            margin: 15px 0;">

<strong style="color: #40577A;
               font-size: 14px;">
SYNTAX
</strong>

<pre style="color: #40577A;
            font-size: 14px;
            margin-bottom: 0;"><code>for (initialization; condition; increment/decrement) {
    // Statements to execute in each iteration
}</code></pre>

</div>

**Example**

```typescript
for (let i: number = 1; i <= 5; i++) {
  console.log(`Attempt: ${i}`);
}
```

**Output:**

```text
Attempt: 1
Attempt: 2
Attempt: 3
Attempt: 4
Attempt: 5
```

**Flowchart**

```mermaid
flowchart TD
    A([Start]) --> B[Initialization]
    B --> C{Condition}
    C -->|True| D[Execute Loop Body]
    D --> E[Increment/decrement]
    E --> C
    C -->|False| F([End])
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Ensure loop counters in traditional `for` loops are scoped with `let`. If declared with `var`, the variable leaks to the outer scope and produces unexpected indices in asynchronous step execution.

</div>

### 4.4 `for...of` vs `for...in` vs `forEach`

When dealing with **asynchronous actions** (e.g., iterating locators or row assertions in Playwright/Cypress), standard `Array.prototype.forEach` **does not wait for promises**. Use `for...of` instead.

<!-- SYNTAX -->
<div style="background-color: #F1F5F9;
            border-left: 4px solid #64748B;
            padding: 12px 16px;
            margin: 15px 0;">

<strong style="color: #40577A;
               font-size: 14px;">
SYNTAX: for...of (Values) vs for...in (Keys)
</strong>

<pre style="color: #40577A;
            font-size: 14px;
            margin-bottom: 0;"><code>// for...of iterates over VALUES (supports async/await)
for (const item of iterableArray) { ... }

// for...in iterates over KEYS / INDEXES
for (const key in targetObject) { ... }</code></pre>

</div>

**Syntax & Example**

```typescript
// 1. Safe async iteration over an array of locators or test data
async function fillFormFields(fieldValues: string[]): Promise<void> {
  for (const value of fieldValues) {
    // await properly pauses each iteration
    await console.log(`Filling field with: ${value}`);
  }
}

// 2. Iterating object keys with for...in
const testUserConfig = { username: "admin", role: "qa", active: "true" };
for (const key in testUserConfig) {
  console.log(
    `Setting: ${key} = ${testUserConfig[key as keyof typeof testUserConfig]}`,
  );
}

fillFormFields(["TestInput1", "TestInput2"]);
```

**Output:**

```text
Filling field with: TestInput1
Filling field with: TestInput2
Setting: username = admin
Setting: role = qa
Setting: active = true
```

**Flowchart: Async Handling Comparison**

```mermaid
flowchart TD
    A([Start Iteration]) --> B{Loop Type?}
    B -->|for...of| C[Executes Step]
    C --> D[await Promise Resolves]
    D --> E[Proceeds to Next Item Sequentially]

    B -->|forEach| F[Fires all Callbacks Immediately]
    F --> G[Ignores inner await]
    G --> H[Causes Race Conditions / Premature Test End]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

- `for...of`: Iterates over array **values** and supports `await`.
- `for...in`: Iterates over object **keys** (indexes in arrays as strings); avoid for arrays.
- `forEach`: **Never use with `await`**. It fires all iterations concurrently without waiting for their completion.

</div>

### 4.5 while loop

- A while loop is an entry-controlled looping statement used to execute a block of code repeatedly as long as a specified condition evaluates to true.
- It checks the condition before entering the loop.
- A while loop can be placed inside another while loop or other loop types.

<!-- SYNTAX -->
<div style="background-color: #F1F5F9;
            border-left: 4px solid #64748B;
            padding: 12px 16px;
            margin: 15px 0;">

<strong style="color: #40577A;
               font-size: 14px;">
SYNTAX
</strong>

<pre style="color: #40577A;
            font-size: 14px;
            margin-bottom: 0;"><code>while (condition) {
    // Statements
    // Update expression
}</code></pre>

</div>

```typescript
let i: number = 1;

while (i <= 5) {
  console.log(`Count: ${i}`);
  // Update expression
  i++;
}
```

**Output:**

```text
Count: 1
Count: 2
Count: 3
Count: 4
Count: 5
```

**Flowchart**

```mermaid
flowchart TD
   A([Start]) --> B[Initialization]
   B --> C{Condition}
   C -->|True| D[Execute Loop Body]
   D --> E[Update]
   E --> C
   C -->|False| F([End])
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

When writing polling retry loops with `while`, always set a maximum timeout or iteration guard to avoid infinite hangs if a locator or network event fails to arrive.

</div>

### 4.6 do while

- A do-while loop is an exit-controlled looping statement used to execute a block of code repeatedly as long as a specified condition evaluates to true.
- Unlike for and while loops, a do-while loop executes the loop body at least once because the condition is checked after executing the loop body.

<!-- SYNTAX -->
<div style="background-color: #F1F5F9;
            border-left: 4px solid #64748B;
            padding: 12px 16px;
            margin: 15px 0;">

<strong style="color: #40577A;
               font-size: 14px;">
SYNTAX
</strong>

<pre style="color: #40577A;
            font-size: 14px;
            margin-bottom: 0;"><code>initialization;
do {
    // Statements
    // Update expression
} while (condition);</code></pre>

</div>

```typescript
let i: number = 1;

do {
  console.log(`Executed run: ${i}`);
  // Update expression
  i++;
} while (i <= 5);
```

**Output:**

```text
Executed run: 1
Executed run: 2
Executed run: 3
Executed run: 4
Executed run: 5
```

**Flowchart**

```mermaid
flowchart TD
    A([Start]) --> B[Initialization]
    B --> C[Execute Loop Body]
    C --> D[Update]
    D --> E{Condition}
    E -->|True| C
    E -->|False| F([End])
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Use `do-while` when an action must be attempted at least once before checking status (for instance, clicking a "Load More" pagination button and then evaluating whether new items appeared).

</div>

---

## 5. Functions

- A **`Named Function`** is a function declared with a specific name using the function keyword. It is used to define a reusable block of code that performs a specific task and can be invoked multiple times using its function name.
- An **`Anonymous Function`** is a function that does not have its own name. It is commonly assigned to a variable or passed as an argument to another function.
- It uses the arrow symbol `(=>)` instead of the function keyword to define a function.

**Types of function** : Applicable for named/anonymous/arrow function

1. Function Without Parameters and Without Return Value
2. Function With Parameters and Without Return Value
3. Function Without Parameters and With Return Value
4. Function With Parameters and With Return Value

### 5.1 Named Functions vs Arrow Functions vs anonymous function

```typescript
// Named function with explicit return type
function calculateExecutionTime(startTime: number, endTime: number): number {
  return endTime - startTime;
}

// Arrow function (common for callbacks, hooks, and fixtures)
const isStatusCodeSuccess = (status: number): boolean =>
  status >= 200 && status < 300;

// Anonymous function
const generateReport = function (reportName: string): string {
  return `Report: ${reportName}`;
};
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Arrow functions do not bind their own `this`. In test framework hooks and utility helper classes, arrow functions retain the lexical `this` of their containing class, preventing scope detachment errors.

</div>

### 5.2 Optional and Default Parameters

```typescript
function takeScreenshot(
  filename: string,
  fullPage: boolean = true,
  pathPrefix?: string,
): void {
  const directory = pathPrefix ?? "./screenshots";
  console.log(`Saving ${filename} to ${directory} (FullPage: ${fullPage})`);
}

takeScreenshot("login_success.png");
// Saved to ./screenshots with fullPage = true
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

In TypeScript parameter lists, optional parameters (`param?: type`) and default parameters must always appear **after** all required parameters.

</div>

### 5.3 Rest Parameters in Automation Helpers

Rest parameters allow a function to accept any number of arguments as a strongly-typed array, which is useful when selecting multiple dropdown items or building composite locators.

```typescript
function selectMultipleOptions(dropdownId: string, ...options: string[]): void {
  console.log(`Selecting ${options.length} items in ${dropdownId}:`, options);
}

selectMultipleOptions("#user-roles", "Admin", "Reviewer", "Editor");
```

---

## 6. Arrays & High-Order Array Methods

In test automation, arrays handle collections of web elements, list assertions, and batch test datasets.

```typescript
const testUsers: string[] = [
  "Admin",
  "Standard_User",
  "Locked_Out_User",
  "Performance_User",
];

// 1. filter() - Extract matching items
const validUsers = testUsers.filter((user) => !user.includes("Locked"));

// 2. map() - Transform an array into another format
const userEmails = testUsers.map((user) => `${user.toLowerCase()}@test.com`);

// 3. find() - Retrieve the first matching item or undefined
const adminUser = testUsers.find((user) => user === "Admin");

// 4. some() and every() - Boolean validations
const hasAdmin = testUsers.some((user) => user === "Admin"); // true
const allHavePrefix = testUsers.every((user) => user.length > 3); // true
```

- An Array is a data structure used to store multiple values in a single variable. In TypeScript, an array can store elements of a specified data type, allowing type-safe storage and manipulation of multiple values.
- Arrays use zero-based indexing, meaning the first element is stored at index 0 (0 to length - 1).
- Stores multiple elements in a single variable.
- Can store elements of the same data type.
- Can store different data types when explicitly declared using **union types or tuple types**.
- Array size can increase or decrease during runtime.
- Elements can be added, removed, or modified.
- Allows duplicate values.
- Provides methods such as `push()`, `pop()`, `shift()`, `unshift()`, `map()`, `filter()`, and `reduce()`.
- Allows Array Destructuring.

### 6.1 declaration & initialization

**method-1 Using Square Brackets**

```typescript
let numbers: number[] = [10, 20, 30, 40];

console.log(numbers);
```

**Method 2 – Using Array Generic Syntax**

```typescript
let names: Array<string> = ["Sai", "Praveen", "John"];

console.log(names);
```

**Method 3 – Declaration and Initialization Separately**

```typescript
let numbers: number[];

numbers = [10, 20, 30, 40];
```

**Method 4 – Empty Array**

```typescript
let numbers: number[] = [];

numbers.push(10);
numbers.push(20);
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

- The first element starts at index 0.
- `array.length` returns the number of elements, **not** the last index.
- TypeScript checks whether inserted values match the declared array type.
- Accessing an invalid index generally returns undefined at runtime.

</div>

**Array – Conceptual Flowchart**

```mermaid
flowchart TD
    A([Start]) --> B[Declare Array]
    B --> C[Initialize Elements]
    C --> D{Choose Operation}
    D --> E[Access / Modify]
    D --> F[Add / Remove]
    D --> G[Search / Filter]
    D --> H[Iterate / Transform]
    E --> I[Display Result]
    F --> I
    G --> I
    H --> I
    I --> J([End])
```

### 6.2 Array methods

- Array Methods are built-in functions provided by JavaScript and supported in TypeScript to perform operations on arrays, such as adding, removing, searching, sorting, filtering, modifying, and iterating elements.

#### 6.2.1 push()

**Syntax & Example**

```typescript
let array = [5, 10, 50];
const element1 = 500;
const element2 = 1000;
const newLength = array.push(element1, element2);
console.log(`New Length: ${newLength}, Array: ${array}`);
```

**output**

```text
New Length: 5, Array: 5,10,50,500,1000
```

- Adds one or more elements at the end of an array.
- Modifies the original array.
- `push()` returns the length, not the inserted element.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

`push()` mutates the source array directly. If immutability is desired (such as when preserving base test cases), use the spread operator instead: `const updated = [...array, element1]`.

</div>

#### 6.2.2 unshift()

**Syntax & Example**

```typescript
let array = [5, 10, 50];
const element1 = 500;
const element2 = 1000;
const newLength = array.unshift(element1, element2);
console.log(`New Length: ${newLength}, Array: ${array}`);
```

**output**

```text
New Length: 5, Array: 500,1000,5,10,50
```

- Adds one or more elements at the beginning of an array.
- Modifies the original array.
- Returns the new array length.
- Can add multiple elements.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

`unshift()` alters the indices of all existing array elements. If tests depend on fixed index lookups, modifying the array from the front can cause off-by-one errors.

</div>

#### 6.2.3 pop()

**Syntax & Example**

```typescript
let array = [5, 10, 50];
const removedElement = array.pop();
console.log(`Removed: ${removedElement}, Array: ${array}`);
```

**output**

```text
Removed: 50, Array: 5,10
```

- Removes only the last element.
- Modifies the original array.
- Returns the removed element.
- Reduces array length by one when an element is removed.
- Returns undefined if the array is empty.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

When executing `pop()` on an empty array, the returned value is `undefined`. TypeScript types the return value as `T | undefined`.

</div>

#### 6.2.4 shift()

**Syntax & Example**

```typescript
let array = [5, 10, 50];
const removedFirst = array.shift();
console.log(`Removed: ${removedFirst}, Array: ${array}`);
```

**output**

```text
Removed: 5, Array: 10,50
```

- Removes the first element from an array and returns the removed element.
- Modifies the original array.
- Returns the removed element.
- Reduces array length by one when an element is removed.
- Returns undefined if the array is empty.
- Remaining elements shift to lower indexes.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

`shift()` is commonly used to process test queue items sequentially (FIFO: First-In-First-Out).

</div>

#### 6.2.5 splice()

**Syntax & Example**

```typescript
let array = [1, 2, 3, 4, 5];
// splice(startIndex, deleteCount, item1, item2);
const removedItems = array.splice(1, 2, 100, 200);
console.log(`Removed: ${removedItems}, Array: ${array}`);
```

**output**

```text
Removed: 2,3, Array: 1,100,200,4,5
```

- Adds, removes, or replaces elements at a specified position in an array.
- Modifies the original array.
- Returns an array containing the removed elements.
- deleteCount = 0 means insertion without deletion.
- Can add multiple elements.
- Negative startIndex counts from the end.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

- `splice()` modifies the original array, unlike `slice()`.
- The returned value is an array of deleted items, even if only one element was deleted.

</div>

#### 6.2.6 slice()

**Syntax & Example**

```typescript
let array = [10, 20, 30, 40, 50];
let subArray = array.slice(1, 4); // Extracts indices 1, 2, 3
console.log(`Extracted: ${subArray}, Original: ${array}`);
```

**output**

```text
Extracted: 20,30,40, Original: 10,20,30,40,50
```

- Extracts a portion of an array and returns it as a new array without modifying the original array.
- **Does not modify** the original array.
- Returns a new array.
- The start index is inclusive & The end index is exclusive.
- If the start index is greater than or equal to the end index, an empty array is returned.
- Omitting the end index extracts elements until the end.
- Negative startIndex counts from the end.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

- `slice(1, 4)` extracts indexes 1, 2, 3, **not** index 4.
- `slice()` creates a shallow copy, making it suitable for creating pure clones of primitive lists: `const clone = array.slice()`.

</div>

#### 6.2.7 lastIndexOf()

**Syntax & Example**

```typescript
let array = [10, 20, 30, 20, 40];
let lastIndex = array.lastIndexOf(20); // returns 3
console.log(`Last index of 20: ${lastIndex}`);
```

**output**

```text
Last index of 20: 3
```

- Searches from right to left.
- Returns the last matching index.
- Returns -1 if the element is not found.
- Does not modify the original array.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

- `indexOf()` searches for the first occurrence.
- `lastIndexOf()` searches for the last occurrence.
- Both return `-1` when the target element does not exist.

</div>

#### 6.2.8 includes()

**Syntax & Example**

```typescript
let browserList: string[] = ["chromium", "firefox", "webkit"];
let isPresent: boolean = browserList.includes("firefox");
console.log(`Contains firefox: ${isPresent}`);
```

**output**

```text
Contains firefox: true
```

- Checks whether an array contains a specified element and returns a Boolean value.
- Returns only true or false.
- Uses SameValueZero comparison.
- Can search from a specified index.
- Does not modify the original array.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Unlike `indexOf()`, `includes()` correctly handles and detects `NaN`.

</div>

#### 6.2.9 sort()

**Syntax & Example**

```typescript
let numbers: number[] = [40, 100, 1, 5, 25, 10];
// Correct numeric sorting using comparator:
numbers.sort((a, b) => a - b);
console.log(`Sorted numbers: ${numbers}`);
```

**output**

```text
Sorted numbers: 1,5,10,25,40,100
```

- Sorts the elements of an array in place and returns the same array reference.
- Modifies the original array.
- Returns the sorted array.
- Default sorting converts elements to strings and compares their UTF-16 code units.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Default `array.sort()` without arguments sorts **alphabetically** (`[1, 100, 25, 5]`). When verifying table sorting for numeric prices, dates, or IDs in automated assertions, always pass an explicit comparator function: `(a, b) => a - b`.

</div>

#### 6.2.10 reverse()

**Syntax & Example**

```typescript
let array = [1, 2, 3, 4, 5];
array.reverse();
console.log(`Reversed: ${array}`);
```

**output**

```text
Reversed: 5,4,3,2,1
```

- Reverses the order of elements in an array in place.
- Modifies the original array.
- Returns the same array reference.
- Reverses element order, not the values themselves.
- Can be used with strings, numbers and objects.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

`reverse()` mutates the source array. If you need to keep the original intact for comparison assertions, copy it first (`[...array].reverse()`) or use `toReversed()` in ES2023+.

</div>

#### 6.2.11 join()

**Syntax & Example**

```typescript
let pathSegments = ["tests", "e2e", "login.spec.ts"];
let filePath = pathSegments.join("/");
console.log(`Joined Filepath: ${filePath}`);
```

**output**

```text
Joined Filepath: tests/e2e/login.spec.ts
```

- Combines all array elements into a single string using a specified separator.
- Returns a string.
- Does not modify the original array.
- Default separator is a comma.
- An empty separator joins elements without spaces.
- null and undefined elements are converted to empty strings.

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

`join()` returns a single concatenated string, not an array. Useful when serializing CSV test payloads or constructing dynamic URLs and filepaths.

</div>

**Methods That Modify vs Do Not Modify Original Array**

<table style="border-collapse: collapse; width: 100%; border: 1px solid black;">
  <thead style="background-color: #164E63; color: #F0FDFA;">
    <tr>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Method</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Modifies Original Array</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Does Not Modify Original Array</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Remarks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.push()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px;">Appends elements to the end; returns new length</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.pop()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px;">Removes last element; returns removed element</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.shift()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px;">Removes first element; returns removed element</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.unshift()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px;">Inserts elements at start; returns new length</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.splice()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px;">Adds/removes elements at index; returns removed items</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.sort()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px;">Sorts in-place; returns the same array reference</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.reverse()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px;">Reverses order in-place; returns the same array reference</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.fill()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px;">Fills elements from static start to end index</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.copyWithin()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px;">Copies array elements to another position in-place</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.slice()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Extracts a portion and returns a shallow copy</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.map()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Transforms each element and returns a new array</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.filter()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Returns new array containing matching elements</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.concat()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Merges arrays/values into a new array</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.find()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Returns first matching element or undefined</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.findIndex()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Returns index of first match or -1</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.includes()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Checks if value exists; returns true or false</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.indexOf()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Returns first index of item or -1</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.flat()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Flattens sub-array dimensions into a new array</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.toSorted()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Returns a sorted copy without changing the original</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><code>.toReversed()</code></td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">❌</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">✅</td>
      <td style="border: 1px solid black; padding: 8px;">Returns a reversed copy without changing the original</td>
    </tr>
  </tbody>
</table>

**Important Method Differences**

<table style="border-collapse: collapse; width: 100%; border: 1px solid #CBD5E1; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; font-size: 14px;">
  <thead style="background-color: #164E63; color: #F0FDFA;">
    <tr>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Method</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Difference</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Remarks</th>
    </tr>
  </thead>
  <tbody>
    <!-- Group 1: Adding Elements -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>push()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        Adds elements to the <strong>end</strong> vs. the <strong>beginning</strong> of the array.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Appends one or more elements to the end; returns new array length.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>unshift()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Inserts one or more elements at the start; returns new array length.</td>
    </tr>
    <!-- Group 2: Removing Elements -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>pop()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        Removes elements from the <strong>end</strong> vs. the <strong>beginning</strong> of the array.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Removes and returns the last element; decreases length by 1.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>shift()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Removes and returns the first element; shifts subsequent indices down.</td>
    </tr>
    <!-- Group 3: Subsets / Extraction -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>slice()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        <strong>Extracts</strong> a shallow copy vs. <strong>modifies/mutates</strong> the original array in place.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Does not mutate original array; end index is exclusive.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>splice()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Mutates original array; adds, removes, or replaces items; returns deleted items.</td>
    </tr>
    <!-- Group 4: Iteration & Transformation -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>map()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        <strong>Transforms</strong> elements into a new array vs. <strong>executes</strong> side-effects without returning a value.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns a brand new array with transformed elements.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>forEach()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Always returns <code>undefined</code>; does not await async promises.</td>
    </tr>
    <!-- Group 5: Element Search -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>filter()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        Returns <strong>all matches</strong> in a new array vs. returns only the <strong>first match</strong>.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns a new array with all matching elements (or empty array).</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>find()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns the single first matching item or <code>undefined</code> if absent.</td>
    </tr>
    <!-- Group 6: Index Finding -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>find()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        Retrieves the <strong>element value</strong> itself vs. the <strong>numerical index</strong>.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns matching item or <code>undefined</code>.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>findIndex()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns matching index (<code>0+</code>) or <code>-1</code> if not found.</td>
    </tr>
    <!-- Group 7: Index Position Checking -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>indexOf()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        Searches left-to-right (<strong>first</strong> occurrence) vs. right-to-left (<strong>last</strong> occurrence).
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns index of first match or <code>-1</code>.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>lastIndexOf()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns index of last match or <code>-1</code>.</td>
    </tr>
    <!-- Group 8: Predicate Evaluation -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>some()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        Checks if <strong>at least one</strong> item matches vs. requires <strong>every item</strong> to match.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns <code>true</code> as soon as one condition passes; short-circuits.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>every()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns <code>false</code> as soon as one item fails; returns <code>true</code> only if all pass.</td>
    </tr>
    <!-- Group 9: In-place vs Immutable Sorting -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>sort()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        <strong>Mutates</strong> original array in-place vs. <strong>returns a new</strong> sorted copy.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Modifies source array; supply comparator <code>(a, b) =&gt; a - b</code> for numbers.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>toSorted()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Leaves source array unchanged; returns a new sorted array.</td>
    </tr>
    <!-- Group 10: In-place vs Immutable Reversing -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>reverse()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        <strong>Mutates</strong> original order in-place vs. <strong>returns a new</strong> reversed copy.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Inverts index sequence directly on existing reference.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>toReversed()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Leaves source array intact; returns inverted copy.</td>
    </tr>
    <!-- Group 11: Reduction Direction -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>reduce()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        Accumulates elements from <strong>left-to-right</strong> vs. <strong>right-to-left</strong>.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Processes from index 0 upward to aggregate values.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>reduceRight()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Processes from highest index downward to aggregate values.</td>
    </tr>
    <!-- Group 12: Flattening -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>flat()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC;">
        Flattens array by <strong>depth level</strong> vs. runs a <strong>mapping function then flattens</strong> 1 level.
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Flattens nested array dimensions up to the specified depth (default 1).</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>flatMap()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Equivalent to calling <code>.map()</code> followed by <code>.flat(1)</code>.</td>
    </tr>
  </tbody>
</table>

**Return Values of Important Methods**

<table style="border-collapse: collapse; width: 100%; border: 1px solid #CBD5E1; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; font-size: 14px;">
  <thead style="background-color: #164E63; color: #F0FDFA;">
    <tr>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Method</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Return Value</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Remarks</th>
    </tr>
  </thead>
  <tbody>
    <!-- Group 1: Returns New Array Length -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>push()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC; font-weight: 500;">
        <code>number</code> (New array length)
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns updated length after appending elements to end.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>unshift()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns updated length after prepending elements to start.</td>
    </tr>
    <!-- Group 2: Returns Removed Element -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>pop()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC; font-weight: 500;">
        <code>T | undefined</code> (Removed element)
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns deleted trailing element; <code>undefined</code> if array is empty.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>shift()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns deleted leading element; <code>undefined</code> if array is empty.</td>
    </tr>
    <!-- Group 3: Returns Single Element or Undefined -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>find()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; font-weight: 500;">
        <code>T | undefined</code> (Matching element)
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns first item satisfying predicate; <code>undefined</code> if none match.</td>
    </tr>
    <!-- Group 4: Returns an Index (0+ or -1) -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>indexOf()</code></td>
      <td rowspan="3" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC; font-weight: 500;">
        <code>number</code> (Index or <code>-1</code>)
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns first matching index using strict equality; <code>-1</code> if missing.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>lastIndexOf()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns last matching index searching right-to-left; <code>-1</code> if missing.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>findIndex()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns index of first item passing predicate test; <code>-1</code> if not found.</td>
    </tr>
    <!-- Group 5: Returns Boolean (true / false) -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>includes()</code></td>
      <td rowspan="3" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC; font-weight: 500;">
        <code>boolean</code> (<code>true</code> | <code>false</code>)
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns <code>true</code> if element exists (supports <code>NaN</code> detection).</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>some()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns <code>true</code> if at least one item satisfies the callback.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>every()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns <code>true</code> only if all elements satisfy the callback.</td>
    </tr>
    <!-- Group 6: Returns a Brand New Array -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>slice()</code></td>
      <td rowspan="5" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC; font-weight: 500;">
        <code>Array</code> (Brand new array)
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns shallow copied subset from <code>startIndex</code> to <code>endIndex - 1</code>.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>map()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns transformed elements produced by applying callback to each item.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>filter()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns filtered array containing only items passing condition test.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>splice()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns array containing deleted elements (empty array if none removed).</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>flat()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns newly flattened array up to designated nesting depth.</td>
    </tr>
    <!-- Group 7: Returns Same Mutated Array Reference -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>sort()</code></td>
      <td rowspan="2" style="border: 1px solid #CBD5E1; padding: 10px 14px; vertical-align: middle; background-color: #F8FAFC; font-weight: 500;">
        <code>Array</code> (Same array reference)
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Mutates elements in-place and returns the same mutated array pointer.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>reverse()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Inverts array sequence in-place and returns the same array pointer.</td>
    </tr>
    <!-- Group 8: Returns Aggregated or Joined Value -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>reduce()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; font-weight: 500;">
        <code>T</code> (Accumulated single value)
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Returns final accumulator value (can be a number, string, or object).</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>join()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; font-weight: 500;">
        <code>string</code>
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Concatenates all array items separated by specified delimiter.</td>
    </tr>
    <!-- Group 9: No Return Value -->
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>forEach()</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; font-weight: 500;">
        <code>undefined</code> (<code>void</code>)
      </td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Executes function per element; cannot be chained and returns nothing.</td>
    </tr>
  </tbody>
</table>

---

## 7. Tuples & Enums

### 7.1 Tuples

A tuple is a fixed-length array with pre-defined types for each position. Useful for tabular test data (like coordinates or parameter pairs).

```typescript
// Coordinates: [X-position, Y-position]
let canvasCoordinate: [number, number] = [100, 250];

// Dynamic test dataset: [Username, ExpectedStatusCode]
type TestCaseRow = [string, number];
const testMatrix: TestCaseRow[] = [
  ["valid_user", 200],
  ["invalid_user", 401],
];
```

**Flowchart: Fixed Tuple Contract**

```mermaid
flowchart LR
    A["Tuple Index 0<br/>type: string"] --- B["Tuple Index 1<br/>type: number"]
    B --- C["Fixed Length: 2 elements"]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

TypeScript enforces tuple order and types on index assignment (`tuple[0] = 'name'`), but note that JavaScript `push()` can bypass compile checks unless the tuple is declared as `readonly [string, number]`.

</div>

### 7.2 Enums

Used to represent constant groups like HTTP statuses, environments, and test tags.

```typescript
export enum HttpStatus {
  OK = 200,
  CREATED = 201,
  BAD_REQUEST = 400,
  UNAUTHORIZED = 401,
  NOT_FOUND = 404,
  INTERNAL_SERVER_ERROR = 500,
}

// Usage in assertion
let responseStatus: number = 200;
if (responseStatus === HttpStatus.OK) {
  console.log("Request succeeded");
}
```

**Flowchart: Enum Value Mapping**

```mermaid
flowchart TD
    A[HttpStatus Enum] --> B[OK: 200]
    A --> C[CREATED: 201]
    A --> D[BAD_REQUEST: 400]
    A --> E[UNAUTHORIZED: 401]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Prefer **String Enums** or **Union of String Literals** (`type Browser = 'chrome' | 'firefox'`) over numeric enums for configuration files. String unions are more transparent when inspecting test reports and serialized JSON outputs.

</div>

---

## 8. Objects, Interfaces & Type Aliases

`interface` and `type` define shapes of objects such as test configurations, API schemas, and page object models.

### 8.1 Interfaces

Best for models representing data schemas or contracts that can be extended.

```typescript
export interface UserPayload {
  readonly id: number; // Cannot be modified after initialization
  username: string;
  email: string;
  phoneNumber?: string; // Optional field
}

const userOne: UserPayload = {
  id: 101,
  username: "john_qa",
  email: "john@qa.com",
};
```

**Flowchart: Interface Contract Validation**

```mermaid
flowchart TD
    A[UserPayload Interface] --> B[id: number - Immutable]
    A --> C[username: string - Required]
    A --> D[email: string - Required]
    A --> E[phoneNumber?: string - Optional]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Use the `readonly` modifier on sensitive test identifiers (e.g., test case ID, auth token, customer ID) to guarantee that test steps do not accidentally reassign them during execution.

</div>

### 8.2 Type Aliases

Ideal for complex types, unions, and tuples.

```typescript
type LocatorStrategy = "xpath" | "css" | "role" | "text";
type TestTag = `@smoke` | `@regression` | `@sanity`;
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

`interface` supports declaration merging (two interfaces with the same name merge their properties), which is how Playwright custom fixtures extend standard test options. `type` aliases cannot be re-opened once declared.

</div>

### 8.3 Interface Extension vs Intersection Types

In automation frameworks, test personas often inherit from base users:

```typescript
// Interface inheritance
interface BaseUser {
  id: string;
  role: string;
}

interface AdminUser extends BaseUser {
  permissions: string[];
}

// Intersection type
type Timestamped = { createdAt: Date };
type AuditedUser = BaseUser & Timestamped;
```

**Flowchart: Interface Extension**

```mermaid
flowchart TD
    A["BaseUser<br/>id: string<br/>role: string"] -->|extends| B["AdminUser<br/>permissions: string[]"]
```

---

## 9. Object-Oriented Programming (OOP)

Object-Oriented Programming (OOP) in TypeScript is a programming paradigm based on the concept of **classes** and **objects**. It structures software into reusable, maintainable blueprints to manage state, behavior, and encapsulation. In test automation, OOP serves as the architectural foundation for the **Page Object Model (POM)** framework.

```mermaid
flowchart TD
    A[OOP in TypeScript] --> B[Class & Object]
    A --> C[Encapsulation]
    A --> D[Inheritance]
    A --> E[Polymorphism]
    A --> F[Abstraction]

    C --> C1[Access Modifiers: public / private / protected]
    C --> C2[readonly]
    C --> C3[Getters & Setters]

    D --> D1[extends]
    D --> D2[super]

    E --> E1[Method Overriding]

    F --> F1[abstract classes & methods]
    F --> F2[interface / implements]
```

---

### 9.1 Class & Object

- **`Class`**: A user-defined template or blueprint that defines properties (locators, URLs) and methods (actions, assertions) representing a web page or component.
- **`Object`**: A concrete instance of a class created using the `new` keyword, holding distinct memory state and active driver sessions.
- **`Constructor`**: A special method invoked automatically upon instantiation to initialize driver handles and URL paths.

**Syntax & example**

```typescript
class LoginPage {
  pageUrl: string;

  constructor(url: string) {
    this.pageUrl = url;
  }

  navigate(): void {
    console.log(`Navigating to ${this.pageUrl}`);
  }
}

// Object Instantiation
const login = new LoginPage("https://automationexercise.com/login");
login.navigate();
```

**Output:**

```text
Navigating to https://automationexercise.com/login
```

```mermaid
flowchart LR
    A[Class: LoginPage Blueprint] -->|new LoginPage| B[Object Instance: login in Memory]
    B --> C[Executes constructor]
    B --> D[Calls navigate method]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Always instantiate Page Objects inside test hooks or custom fixtures to prevent sharing state and unhandled sessions across concurrent test workers.

</div>

---

### 9.2 Encapsulation & Access Modifiers

- **`public`** _(default)_: Accessible from any file, class, or test script.
- **`private`**: Accessible **only** within the class that declared it.
- **`protected`**: Accessible within the declaring class and its derived subclasses.
- **`readonly`**: Prevents variable reassignment after constructor initialization.

**Syntax & example**

```typescript
export class AccountPage {
  public readonly pageHeading: string = "User Profile";
  protected environment: string = "staging";
  private readonly deleteAccountBtn: string = "button#delete-account";

  public clickDeleteAccount(): void {
    console.log(`Clicking protected button: ${this.deleteAccountBtn}`);
  }
}

const account = new AccountPage();
console.log(account.pageHeading);
account.clickDeleteAccount();

// account.deleteAccountBtn; // COMPILE ERROR: Property 'deleteAccountBtn' is private!
```

**Output:**

```text
User Profile
Clicking protected button: button#delete-account
```

```mermaid
flowchart TD
    A[Access Levels] --> B[public: Accessible everywhere]
    A --> C[protected: Current Class + Child Classes]
    A --> D[private: Current Class Only]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Never expose raw element selectors (`CSS` or `XPath`) as `public`. Mark locators as `private readonly` so test files only interact with high-level action methods.

</div>

---

### 9.3 Parameter Properties (Constructor Shortcut)

- **`Parameter Property`**: TypeScript-specific feature declaring and initializing class fields directly within the constructor arguments.
- **`Boilerplate Reduction`**: Eliminates manual class member definitions and explicit `this.field = field` statements.
- **`Automation Standard`**: Industry standard for injecting driver sessions into Page Object Model classes.

**Syntax & example**

```typescript
export class BasePage {
  // Automatically creates and assigns protected readonly page property
  constructor(protected readonly page: any) {}

  public getSessionUrl(): string {
    return this.page.url();
  }
}

const mockPage = { url: () => "https://example.com" };
const base = new BasePage(mockPage);
console.log(base.getSessionUrl());
```

**Output:**

```text
https://example.com
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Prefix constructor arguments with an access modifier (`public`, `protected`, `private`, or `readonly`) to activate parameter properties; otherwise, they remain local constructor parameters.

</div>

---

### 9.4 Inheritance (`extends` & `super`)

- **`extends`**: Mechanism enabling child classes to inherit reusable navigation and assertion methods from a parent class.
- **`super()`**: Calls the parent class constructor and must be called before accessing `this` in a derived constructor.
- **`super.method()`**: Invokes parent class implementations from within child method overrides.

**Syntax & example**

```typescript
// Parent Class
class BasePage {
  protected defaultTimeout: number = 5000;

  constructor(protected pageName: string) {}

  public navigate(url: string): void {
    console.log(`[${this.pageName}] Navigating to: ${url}`);
  }
}

// Child Class
class ProductsPage extends BasePage {
  private readonly productList = ".inventory-item";

  constructor() {
    super("Products Page"); // Must invoke parent constructor
  }

  public selectFirstProduct(): void {
    console.log(
      `Selecting first item from ${this.productList} within ${this.defaultTimeout}ms`,
    );
  }
}

const products = new ProductsPage();
products.navigate("/products");
products.selectFirstProduct();
```

**Output:**

```text
[Products Page] Navigating to: /products
Selecting first item from .inventory-item within 5000ms
```

**Flowchart**

```mermaid
flowchart TD
    A["BasePage<br/>- pageContext<br/>+ navigate()<br/>+ takeScreenshot()"]
    A --> B["LoginPage<br/>- usernameField<br/>- passwordField<br/>+ performLogin()"]
    A --> C["DashboardPage<br/>- headerElement<br/>+ verifyMetrics()"]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Avoid deeply nested inheritance hierarchies (more than 2 levels). Prefer page composition (aggregating smaller component classes) over rigid inheritance chains.

</div>

---

### 9.5 Polymorphism & Method Overriding

- **`Polymorphism`**: The capability of different child classes to provide specialized implementations for methods sharing the same name.
- **`override` Keyword**: TypeScript keyword ensuring compile-time verification that the base class truly contains a matching signature.
- **`Dynamic Dispatch`**: Ensures the correct method executes based on the concrete object runtime type.

**Syntax & example**

```typescript
class WebComponent {
  public render(): void {
    console.log("Rendering generic web container");
  }
}

class HeaderNav extends WebComponent {
  public override render(): void {
    console.log("Rendering top navigation header with user avatar");
  }
}

class MobileDrawer extends WebComponent {
  public override render(): void {
    console.log("Rendering slide-out hamburger navigation menu");
  }
}

const components: WebComponent[] = [new HeaderNav(), new MobileDrawer()];
components.forEach((comp) => comp.render());
```

**Output:**

```text
Rendering top navigation header with user avatar
Rendering slide-out hamburger navigation menu
```

**Flowchart**

```mermaid
flowchart TD
    A[WebComponent: render]
    A -->|Override| B[HeaderNav: render Top Navigation]
    A -->|Override| C[MobileDrawer: render Hamburger Menu]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Always add the `override` keyword when redefining parent methods so TypeScript notifies you immediately if the parent class method gets renamed or refactored.

</div>

---

### 9.6 Abstraction (`abstract` Classes & Methods)

- **`abstract class`**: Blueprint class that cannot be instantiated directly with `new`; designed solely as a parent base.
- **`abstract method`**: Method signature declared without an implementation body; all non-abstract child classes **must** implement it.
- **`Framework Enforcement`**: Enforces mandatory methods (e.g., page load verification) across all framework Page Objects.

**Syntax & example**

```typescript
abstract class CorePage {
  constructor(public pageTitle: string) {}

  public printTitle(): void {
    console.log(`Page: ${this.pageTitle}`);
  }

  // Abstract contract: all child page classes MUST implement this
  public abstract waitForPageLoaded(): Promise<boolean>;
}

class CheckoutPage extends CorePage {
  constructor() {
    super("Checkout");
  }

  public async waitForPageLoaded(): Promise<boolean> {
    console.log("Verifying checkout form inputs are ready...");
    return true;
  }
}

const checkout = new CheckoutPage();
checkout.printTitle();
checkout.waitForPageLoaded();
```

**Output:**

```text
Page: Checkout
Verifying checkout form inputs are ready...
```

**Flowchart: Abstraction Contract**

```mermaid
flowchart TD
    A["Abstract CorePage<br/>- printTitle(): concrete<br/>- waitForPageLoaded(): abstract"] -->|must implement| B["Concrete CheckoutPage<br/>- waitForPageLoaded(): implemented"]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Use abstract classes when you need to provide shared default logic (like logging and navigation) while enforcing child-specific implementations for critical steps.

</div>

---

### 9.7 Interfaces with Classes (`implements`)

- **`implements`**: Keyword used by classes to adopt structural contracts defined by interfaces.
- **`Multiple Inheritance of Type`**: A single class can implement multiple interfaces separated by commas.
- **`Decoupling`**: Enables test suites to depend on generic behavioral contracts rather than rigid concrete implementations.

**Syntax & example**

```typescript
interface Searchable {
  search(keyword: string): void;
}

interface Exportable {
  exportToCsv(): string;
}

class OrdersTablePage implements Searchable, Exportable {
  public search(keyword: string): void {
    console.log(`Filtering table by keyword: ${keyword}`);
  }

  public exportToCsv(): string {
    return "order_id,amount\n101,$45.00";
  }
}

const orders = new OrdersTablePage();
orders.search("ORD-2026");
console.log(orders.exportToCsv());
```

**Output:**

```text
Filtering table by keyword: ORD-2026
order_id,amount
101,$45.00
```

**Flowchart**

```mermaid
flowchart LR
    A[Searchable Interface] -->|implements| C[OrdersTablePage]
    B[Exportable Interface] -->|implements| C
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

An interface only defines the public contract. It cannot contain implementation details, private members, or initial values.

</div>

---

### 9.8 Static Members (`static`)

- **`static property`**: State variable belonging to the class itself rather than individual instances.
- **`static method`**: Helper function callable directly on the class identifier without calling `new`.
- **`Utility Helpers`**: Ideal for data generators, standard timeout constants, and environment configurations.

**Syntax & example**

```typescript
export class TestDataUtils {
  public static readonly DEFAULT_TIMEOUT: number = 30000;

  public static generateEmail(prefix: string = "qa_user"): string {
    return `${prefix}_${Date.now()}@testenv.com`;
  }
}

// Accessed directly without instantiation
console.log(`Default Timeout: ${TestDataUtils.DEFAULT_TIMEOUT}`);
console.log(`Generated Email: ${TestDataUtils.generateEmail("regression")}`);
```

**Output:**

```text
Default Timeout: 30000
Generated Email: regression_1715421234567@testenv.com
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Avoid storing mutable test runtime state in static variables. In parallel test runs, static variables are shared across tests within the same process and will cause race conditions.

</div>

---

### 9.9 Getters & Setters (`get` and `set`)

- **`get`**: Accessor method executed when reading a private property, allowing dynamic formatting.
- **`set`**: Mutator method executed when assigning a private property, allowing input validation.
- **`Syntax Simplicity`**: Read and modified using property syntax without parentheses (`obj.value = 5`).

**Syntax & example**

```typescript
class FrameworkConfig {
  private _retryCount: number = 1;

  public get retryCount(): number {
    return this._retryCount;
  }

  public set retryCount(value: number) {
    if (value < 0 || value > 5) {
      throw new Error("Invalid Retry: Must be between 0 and 5 retries.");
    }
    this._retryCount = value;
  }
}

const config = new FrameworkConfig();
config.retryCount = 3;
console.log(`Configured Retries: ${config.retryCount}`);
```

**Output:**

```text
Configured Retries: 3
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

If a property has a `get` accessor but no `set` accessor, TypeScript automatically infers it as `readonly`.

</div>

---

### 9.10 OOP Concepts in Automation Frameworks: Summary

<table style="border-collapse: collapse; width: 100%; border: 1px solid #CBD5E1; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; font-size: 14px;">
  <thead style="background-color: #164E63; color: #F0FDFA;">
    <tr>
      <th style="border: 1px solid #0E3B4C; padding: 12px 14px; text-align: left; font-weight: 600; width: 22%;">OOP Concept</th>
      <th style="border: 1px solid #0E3B4C; padding: 12px 14px; text-align: left; font-weight: 600; width: 28%;">TypeScript Keywords</th>
      <th style="border: 1px solid #0E3B4C; padding: 12px 14px; text-align: left; font-weight: 600; width: 50%;">Automation Framework Application</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; font-weight: 600;">Class & Object</td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>class</code>, <code>new</code>, <code>constructor</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Blueprints representing Page Object Model (POM) views and dynamic browser sessions.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; font-weight: 600;">Encapsulation</td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>private</code>, <code>protected</code>, <code>readonly</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Hides raw CSS/XPath selectors and handles internally; tests interact via public actions only.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; font-weight: 600;">Inheritance</td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>extends</code>, <code>super</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Reuses common navigation, screenshot, and assertion utilities from a centralized <code>BasePage</code>.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; font-weight: 600;">Polymorphism</td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>override</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Allows custom page wait routines or mobile-specific click behavior to override base class methods.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; font-weight: 600;">Abstraction</td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>abstract</code>, <code>implements</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Forces all concrete test page classes to adhere to standardized readiness contracts.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; font-weight: 600;">Static Members</td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px;"><code>static</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 10px 14px; color: #334155;">Shared data generation utilities, environment path constants, and database query helpers.</td>
    </tr>
  </tbody>
</table>

---

##  10. Asynchronous TypeScript (`Promise`, `async/await`)

Virtually all modern automation frameworks (Playwright, Puppeteer, WebdriverIO, Cypress tasks) are asynchronous.

### 10.1 Typing Promises

```typescript
// Function returns a Promise that eventually resolves to a boolean
async function verifyElementDisplayed(selector: string): Promise<boolean> {
  try {
    // Simulating driver wait call
    return true;
  } catch (err) {
    return false;
  }
}
```

**Flowchart: Promise Lifecycle in Test Steps**

```mermaid
flowchart LR
    A[Pending Async Action] -->|Success| B[Fulfilled: Resolved with Value]
    A -->|Failure / Timeout| C[Rejected: Throws Error]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Any function declared with `async` always wraps its return value in a `Promise`. Forgetting to add `await` when calling an `async` function results in executing subsequent assertions before the UI interaction actually finishes.

</div>

### 10.2 Parallel Asynchronous Operations with `Promise.all`

Useful when fetching multiple API endpoints or verifying multiple parallel assertions simultaneously.

```typescript
async function fetchTestPrerequisites(apiClient: any): Promise<void> {
  const [users, products, configs] = await Promise.all([
    apiClient.get("/users"),
    apiClient.get("/products"),
    apiClient.get("/configs"),
  ]);
  console.log("All prerequisite data loaded concurrently.");
}
```

**Flowchart: Fail-Fast Concurrency**

```mermaid
flowchart TD
    A[Promise.all Execution] --> B[Task 1: Users API]
    A --> C[Task 2: Products API]
    A --> D[Task 3: Configs API]
    B & C & D -->|All Resolve| E[Success: Returns Array of Results]
    C -->|Fails / Rejects| F[Immediate Failure: Rejects Entire Batch]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

`Promise.all` follows a **fail-fast** model: if any single promise rejects, the entire `Promise.all` immediately fails.

</div>

### 10.3 Resilient Test Automation with `Promise.allSettled`

When running health checks across multiple backend microservices or checking several independent UI components, `Promise.allSettled` allows every promise to finish regardless of failures:

```typescript
async function verifyServices(endpoints: string[]): Promise<void> {
  const results = await Promise.allSettled(endpoints.map((url) => fetch(url)));

  results.forEach((res, index) => {
    if (res.status === "fulfilled") {
      console.log(`Endpoint ${endpoints[index]} is UP`);
    } else {
      console.error(`Endpoint ${endpoints[index]} FAILED:`, res.reason);
    }
  });
}
```

---

## 11. TypeScript Generics in Automation

Generics allow you to write reusable helpers (API clients, database fetchers, data readers) without resorting to `any`.

### 11.1 Generic Functions & API Wrappers

```typescript
// Generic API Wrapper
interface ApiResponse<T> {
  status: number;
  data: T;
}

interface UserProfile {
  id: number;
  name: string;
}

// Reusable GET helper accepting dynamic type T
async function sendGet<T>(endpoint: string): Promise<ApiResponse<T>> {
  const response = await fetch(`https://api.test.com${endpoint}`);
  const data: T = await response.json();
  return {
    status: response.status,
    data: data,
  };
}

// Type-safe consumption
async function runTest(): Promise<void> {
  const userResponse = await sendGet<UserProfile>("/users/1");
  // TypeScript knows userResponse.data has 'id' and 'name'
  console.log(`User name: ${userResponse.data.name}`);
}
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Generics allow you to construct typed assertions and mock responses while preserving complete code completion for model fields without duplicating boilerplate client functions.

</div>

### 11.2 Generics with Constraints

You can restrict generic arguments so that only objects containing specific keys can be passed:

```typescript
interface HasId {
  id: string | number;
}

function findEntityById<T extends HasId>(
  items: T[],
  targetId: string | number,
): T | undefined {
  return items.find((item) => item.id === targetId);
}
```

---

## 12. Utility Types for Test Data Management

Utility types allow you to modify existing interfaces to build negative test cases, partial updates, and mocks without writing redundant code.

```typescript
interface CreateCustomerRequest {
  id: string;
  name: string;
  email: string;
  address: string;
  tier: "standard" | "premium";
}

// 1. Partial<T>: All fields become optional (Great for PATCH API tests)
const patchData: Partial<CreateCustomerRequest> = {
  email: "new_email@qa.com",
};

// 2. Omit<T, K>: Remove specific keys (Great for POST request payloads where ID is auto-generated)
const newCustomerPayload: Omit<CreateCustomerRequest, "id"> = {
  name: "Automation User",
  email: "auto@qa.com",
  address: "123 Test St",
  tier: "standard",
};

// 3. Pick<T, K>: Select only designated fields
const minimalUser: Pick<CreateCustomerRequest, "name" | "email"> = {
  name: "Minimal User",
  email: "minimal@qa.com",
};

// 4. Record<K, V>: Dictionary/Map of key-value pairs
const environmentUrls: Record<"dev" | "qa" | "prod", string> = {
  dev: "https://dev.app.com",
  qa: "https://qa.app.com",
  prod: "https://app.com",
};
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

- `Partial<T>` is best for negative tests (omitting mandatory fields to check validation errors).
- `Omit<T, K>` prevents passing read-only server-generated fields into creation payloads.
- `Record<K, V>` ensures that every defined environment or browser has a mapped value at compile-time.

</div>

---

## 13. Error Handling & Type-Safe Assertions in Automation

In modern TypeScript (with `useUnknownInCatchVariables` enabled), caught errors in `try/catch` are typed as `unknown` rather than `any`.

```typescript
async function executeStepWithRetry(
  action: () => Promise<void>,
): Promise<void> {
  try {
    await action();
  } catch (error: unknown) {
    if (error instanceof Error) {
      console.error(`Step failed with message: ${error.message}`);
    } else {
      console.error("An unknown error occurred:", error);
    }
    throw error;
  }
}
```

**Flowchart: Type-Safe Error Handling**

```mermaid
flowchart TD
    A[try block: execute test action] -->|Throws Exception| B[catch error: unknown]
    B --> C{error instanceof Error?}
    C -->|Yes| D[Safely extract error.message & stack]
    C -->|No| E[Handle primitive/unknown error payload]
    D & E --> F[Rethrow error to fail test runner]
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Never write `catch (error: any)`. Always narrow with `if (error instanceof Error)` so you safely access `.message` and `.stack` without encountering runtime exceptions during error reporting.

</div>

---

## 14. Modules, Imports & `tsconfig.json` Path Aliases

### 14.1 Exporting & Importing

```typescript
// Exporting from page/LoginPage.ts
export class LoginPage {
  // Page logic
}

// Importing with clean destructured syntax
import { LoginPage } from "./pages/LoginPage";
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Prefer **Named Exports** (`export class LoginPage {}`) over Default Exports (`export default class LoginPage {}`). Named exports provide consistent symbol refactoring across large test repositories.

</div>

### 14.2 Recommended `tsconfig.json` for Automation

Path aliases prevent brittle relative imports (`../../../../pages/LoginPage`).

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "CommonJS",
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "baseUrl": ".",
    "paths": {
      "@pages/*": ["src/pages/*"],
      "@data/*": ["src/test-data/*"],
      "@utils/*": ["src/utils/*"],
      "@fixtures/*": ["src/fixtures/*"]
    }
  },
  "include": ["src/**/*", "tests/**/*"]
}
```

With this configured, your imports become clean and maintainable:

```typescript
import { LoginPage } from "@pages/LoginPage";
import { testData } from "@data/users.json";
```

<div style="background-color: #FFF7ED;
            border-left: 4px solid #C56A18;
            padding: 12px 16px;
            margin: 15px 0;
            color: #7C4615;">

<strong>IMPORTANT:</strong>

Always ensure `"strict": true` is turned on in your automation repository's `tsconfig.json`. This activates `noImplicitAny`, `strictNullChecks`, and `useUnknownInCatchVariables` to catch flaky bugs and null-pointer references during compilation.

</div>

## 15 Shell/Terminal Commands

<table style="border-collapse: collapse; width: 100%; border: 1px solid #CBD5E1; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; font-size: 14px;">
  <thead style="background-color: #164E63; color: #F0FDFA;">
    <tr>
      <th style="border: 1px solid #0E3B4C; padding: 10px 12px; text-align: center; width: 28%;">Command Description</th>
      <th style="border: 1px solid #0E3B4C; padding: 10px 12px; text-align: center; width: 34%;">Syntax</th>
      <th style="border: 1px solid #0E3B4C; padding: 10px 12px; text-align: center; width: 38%;">Remarks</th>
    </tr>
  </thead>
  <tbody>
    <!-- SECTION 1: RUNTIME & NODE INSTALLATION -->
    <tr style="background-color: #E0F2FE;">
      <td colspan="3" style="border: 1px solid #CBD5E1; padding: 8px 12px; font-weight: 700; color: #0369A1;">
        1. Node.js & TypeScript Runtime Setup (macOS / Windows / Linux)
      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Install Node.js via Homebrew (<b>macOS</b>)</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>brew install node</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Installs latest LTS Node.js runtime and npm package manager on macOS.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Install Node.js via Winget (<b>Windows</b>)</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>winget install OpenJS.NodeJS.LTS</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Installs Node.js LTS directly in Windows Terminal/PowerShell.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Install Node.js via APT (<b>Ubuntu/Debian</b>)</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>sudo apt install nodejs npm -y</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Installs Node.js & npm packages on Linux distributions.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Verify Node & NPM Versions</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>node -v && npm -v</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Confirms successful installation and environment PATH recognition.</td>
    </tr>
    <!-- SECTION 2: PROJECT INIT & DEPENDENCIES -->
    <tr style="background-color: #E0F2FE;">
      <td colspan="3" style="border: 1px solid #CBD5E1; padding: 8px 12px; font-weight: 700; color: #0369A1;">
        2. Project Initialization & Dependencies
      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Initialize Node Project (Create package.json)</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npm init -y</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Generates default <code>package.json</code> file to manage scripts and dependencies.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Install TypeScript & Node Type Definitions</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npm i -D typescript ts-node @types/node</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Installs TypeScript compiler and direct execution engine as dev dependencies.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Generate tsconfig.json</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx tsc --init</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Creates compiler configuration file to specify target, module, and path mappings.</td>
    </tr>
    <!-- SECTION 3: PLAYWRIGHT INSTALLATION -->
    <tr style="background-color: #E0F2FE;">
      <td colspan="3" style="border: 1px solid #CBD5E1; padding: 8px 12px; font-weight: 700; color: #0369A1;">
        3. Playwright Framework Setup & Browser Installation
      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Interactive Playwright Scaffolding</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npm init playwright@latest</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Configures TypeScript, sets up test folders, config file, and GitHub Actions workflow.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Install All Browsers (Chromium, Firefox, WebKit)</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright install</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Downloads bundled browser binaries required for test execution.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Install Browsers with OS Dependencies (Linux/CI)</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright install --with-deps</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Mandatory for Linux & CI containers to resolve missing GUI/graphics libraries.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Install Single Specific Browser (e.g., Chromium)</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright install chromium</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Saves disk space and download time when running Chromium-only pipelines.</td>
    </tr>
    <!-- SECTION 4: TEST EXECUTION -->
    <tr style="background-color: #E0F2FE;">
      <td colspan="3" style="border: 1px solid #CBD5E1; padding: 8px 12px; font-weight: 700; color: #0369A1;">
        4. Test Execution Commands
      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Run All Tests Headless</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright test</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Executes all test files across all configured projects in <code>playwright.config.ts</code>.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Run Tests in Headed Mode</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright test --headed</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Launches visible browser windows during execution for real-time visual inspection.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Run Single Test File</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright test tests/login.spec.ts</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Limits execution strictly to the specified test suite file path.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Run on a Specific Browser Project</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright test --project=chromium</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Restricts run to one specific browser project defined in configuration.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Filter Tests by Title / Tag</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright test -g "@smoke"</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Runs only test cases whose titles or tags match the specified regex pattern.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Launch Interactive UI Mode</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright test --ui</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Opens interactive GUI test runner with time-travel debugger and watch mode.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Control Parallel Worker Count</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright test --workers=2</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Controls concurrency level; set to <code>--workers=1</code> for serial execution.</td>
    </tr>
    <!-- SECTION 5: DEBUGGING & CODE GENERATION -->
    <tr style="background-color: #E0F2FE;">
      <td colspan="3" style="border: 1px solid #CBD5E1; padding: 8px 12px; font-weight: 700; color: #0369A1;">
        5. Debugging & Code Generation (CodeGen)
      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Run Tests with Playwright Inspector</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright test --debug</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Pauses test execution step-by-step; allows locator picking and live debugging.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Generate Code / Record Interactions</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright codegen https://example.com</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Opens browser window and records user clicks/inputs into TypeScript code.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">CodeGen with Specific Viewport / Device</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright codegen --device="iPhone 14"</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Emulates specific mobile device screen dimension, user-agent, and touch events.</td>
    </tr>
    <!-- SECTION 6: REPORTING & TRACE VIEWER -->
    <tr style="background-color: #E0F2FE;">
      <td colspan="3" style="border: 1px solid #CBD5E1; padding: 8px 12px; font-weight: 700; color: #0369A1;">
        6. Test Reporting & Trace Viewer
      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Open HTML Test Report</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright show-report</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Starts local web server showing test results, screenshots, and error logs.</td>
    </tr>
    <tr style="background-color: #F8FAFC;">
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;">Open Trace File in Trace Viewer</td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px;"><code>npx playwright show-trace trace.zip</code></td>
      <td style="border: 1px solid #CBD5E1; padding: 8px 12px; color: #334155;">Opens visual trace showing DOM snapshots, network payloads, and console logs.</td>
    </tr>
  </tbody>
</table>


# Playwright Notes 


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

2. simple alerts
3. Confirmational alerts
4. Prompt alert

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
