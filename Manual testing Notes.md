# Manual Testing Notes

### 1. What is SDLC?
> SDLC stands for **Software Development Life Cycle**. It is a structured set of phases followed to build high-quality software.
>1. **Requirements Analysis** : Gathering and analyzing business requirements from the client or Product Owner, and documenting them in an SRS (Software Requirement Specification).
>2. **System Design** : Designing the system architecture, database, and UI based on the requirements before development starts.
>3. **Coding** : Writing the actual source code according to the design specifications.
>4. **Testing** : Testing the developed software to verify that it meets all requirements and is free of **critical** defects.
>5. **Deployment** : Releasing the tested product into the production environment so customers can use it.
>6. **Maintenance** : Monitoring the live application and providing support to fix any **post-production** issues or add updates.

---
### 2. What are the SDLC models?
1. Waterfall
2. V-Model
3. Agile
4. Iterative
5. Spiral
#### 1. Waterfall Model
The Waterfall model is the oldest and most straightforward SDLC approach. It follows a strict **top-to-bottom linear sequence**—just like water flowing down a waterfall, it cannot flow backward. Every phase must be **100% completed, reviewed, and signed off** before the next phase can begin. Customers do not see any working software until the very end of the lifecycle.

**QA Role in Waterfall**
- QA is **not involved** during Requirements, Design, or Coding.
- Testing starts only after developers finish writing all the code.
- If a requirement bug is found during testing, fixing it is expensive and delays the entire schedule.
**Pros & Cons**
* ***Pros:** Simple to understand and manage; clear milestones and documentation; works well for small teams.
- **Cons:** No working software until late in the project; high risk if requirements change; late defect detection.
**When to Use**
- Small projects with **fixed, crystal-clear requirements** that will not change (e.g., government portals or legacy maintenance projects).
##### Flowchart:
```mermaid
flowchart LR
    A[Requirements] --> B[Design] --> C[Coding] --> D[Testing] --> E[Deployment] --> F[Maintenance]
```
#### 2. V-Model (Verification & Validation Model)
The V-Model is an extension of the Waterfall model shaped like the letter **"V"**. Instead of waiting until coding finishes to think about testing, **every development phase on the left side has a corresponding testing phase on the right side**.

- **Left Side (Verification):** Static activities—reviewing documents, designing architecture, and preparing test plans/test cases early.
- **Bottom (Coding):** Writing the actual source code.
- **Right Side (Validation):** Dynamic activities—executing the tests that were planned on the left side.

**QA Role in V-Model**
- QA joins right from the **Requirement Analysis** phase to review SRS documents and spot missing/ambiguous requirements early (**Shift-Left**).
- Test plans and test cases are written in parallel with development phases, saving time during execution.

**Pros & Cons**
- **Pros:** Defects are caught early before code is written; higher software quality than Waterfall; structured and disciplined.
- **Cons:** Just like Waterfall, it is rigid—handling mid-project requirement changes is difficult and expensive; no early prototypes.

**When to Use**
- Medium-to-large projects with **fixed requirements** where **high reliability and zero critical failures** are mandatory (e.g., medical devices, banking core systems, aviation software).

```mermaid
flowchart TD
    subgraph Verification [Left Side: Verification / Dev & Test Planning]
        R[1. Requirement Analysis] --> SD[2. System Design]
        SD --> AD[3. Architectural Design]
        AD --> MD[4. Module Design]
    end

    MD --> CODE[5. Coding / Implementation]

    subgraph Validation [Right Side: Validation / Test Execution]
        UT[6. Unit Testing] --> IT[7. Integration Testing]
        IT --> ST[8. System Testing]
        ST --> UAT[9. Acceptance Testing - UAT]
    end

    CODE --> UT
    R -.->|Plans UAT| UAT
    SD -.->|Plans System Tests| ST
    AD -.->|Plans Integration Tests| IT
    MD -.->|Plans Unit Tests| UT
    
```
---
#### 3. Agile Model (Iterative & Incremental — Most Popular)
* Agile breaks a large project into small, manageable, time-boxed cycles called **Sprints** (typically **1 to 4 weeks** long). 
* Instead of delivering the whole product after 6 months, the team delivers a **small, working, tested piece of software at the end of every sprint**. 
* Requirements are stored in a **Product Backlog** as **User Stories** and can be reprioritised anytime based on customer feedback. (Scrum and Kanban are the most widely used Agile frameworks.)

```mermaid
flowchart LR
    PB[Product Backlog] --> SP[Sprint Planning]
    SP --> DEV[Design & Coding]
    DEV --> QA[In-Sprint Testing & Bug Fixes]
    QA --> REV[Sprint Review / Demo]
    REV --> RETRO[Sprint Retrospective]
    RETRO -->|Next 2-Week Sprint| SP
    REV --> REL[Working Product Increment]
```
**QA Role in Agile**
- QA is an active member of the cross-functional Scrum team from **Day 1**.
- Participates in **Backlog Grooming** and **Sprint Planning** to clarify acceptance criteria and estimate story points.
- Writes test cases, executes functional/API/automation tests inside the same sprint, and collaborates daily with developers during **Daily Stand-ups**.

**Pros & Cons**
- **Pros:** Welcomes requirement changes even late in development; fast, continuous delivery of working software; immediate customer feedback; early bug fixes.
- **Cons:** Requires constant communication and collaboration; less upfront documentation; regression testing effort grows with every sprint (making automation important).

**When to Use**
- Modern web, mobile, and SaaS applications where **requirements evolve frequently** and fast time-to-market is important.
---
#### 4. Iterative Model
In the Iterative model, you do **not** start with a full specification of every single feature. Instead, you start by building a basic working version with core features, test it, show it to stakeholders, gather feedback, and then **repeat the cycle (iterations)**—adding new features and refining existing ones in each version (`v1.0 → v2.0 → v3.0`) until the complete system is built.

```mermaid
flowchart LR
    R[Initial Core Requirements] --> C1

    subgraph C1 [Iteration 1 - v1.0]
        D1[Design & Coding] --> T1[Testing] --> F1[Stakeholder Feedback]
    end

    F1 --> C2

    subgraph C2 [Iteration 2 - v2.0]
        D2[Design & Coding] --> T2[Testing] --> F2[Stakeholder Feedback]
    end

    F2 --> C3

    subgraph C3 [Iteration 3 - Final]
        D3[Design & Coding] --> T3[Testing] --> REL[Full Production Release]
    end
```

**QA Role in Iterative Model**
* QA tests each working version at the end of every iteration.
- Heavy focus on **Regression Testing** in Iteration 2, 3, etc., to make sure newly added features do not break earlier versions.
**Pros & Cons**
- **Pros:** Working software is produced early in the lifecycle; easier to test and debug smaller chunks; lessons learned in early cycles improve later ones.
- **Cons:** Architecture or database design issues may appear later if all requirements weren't foreseen upfront; requires more management oversight.
**When to Use**
- Large applications where **core functionality needs to go live quickly** while secondary features are built and rolled out over time.
---
#### 5. Spiral Model (Risk-Driven Model)
The Spiral model combines the **Iterative approach** with **systematic Risk Analysis**. The project progresses through outward loops (spirals), and every loop is divided into **4 quadrants**:
1. **Objective Setting & Planning:** Define goals, alternatives, and constraints for that cycle    
2. **Risk Analysis & Prototyping:** Identify technical/business risks and build a prototype to solve or test them.
3. **Engineering (Development & Testing):** Write code, run tests, and verify the build.
4. **Customer Evaluation:** Review the output with the client and plan the next spiral loop.


```mermaid
flowchart TD
    Q1[1. Planning & Objective Setting] --> Q2[2. Risk Analysis & Prototyping]
    Q2 --> Q3[3. Engineering: Coding & Testing]
    Q3 --> Q4[4. Customer Evaluation & Sign-off]
    Q4 -->|Next Outward Spiral Loop| Q1
```
**QA Role in Spiral Model**
- QA performs **Risk-Based Testing**—focusing first on high-risk modules identified in Quadrant 2.
- Testing is performed repeatedly inside Quadrant 3 of every spiral loop, alongside prototype validation.
**Pros & Cons**
- **Pros:** Best model for identifying and reducing high technical/financial risks early; welcomes changes via prototypes; strong customer involvement.
- **Cons:** Expensive and complex to manage; requires skilled risk-assessment experts; not practical for small or low-budget projects.
**When to Use**
- Large, mission-critical, high-budget, or high-risk enterprise systems (e.g., defense systems, large ERP platforms, or complex AI/financial engines).
---

|**Feature**|**Waterfall**|**V-Model**|**Agile**|**Iterative**|**Spiral**|
|---|---|---|---|---|---|
|**Workflow Style**|Linear / Sequential|Sequential (V-shaped)|Iterative + Incremental (Sprints)|Cyclic Versions|Risk-Driven Loops|
|**Requirement Flexibility**|Rigid (fixed upfront)|Rigid (fixed upfront)|Very High (changes anytime)|Moderate|High|
|**When Testing Starts**|After all coding ends|Early (test planning) + after coding|Continuously in every sprint|At the end of each iteration|Inside every spiral loop|
|**Customer Involvement**|Only at start & end|Only at start & UAT|Continuous (every sprint)|After every iteration|After every spiral loop|
|**Risk Management**|Low|Moderate|High (short feedback loops)|Moderate|Very High (core focus)|
|**Best Project Size**|Small & simple|Medium to Large (strict quality)|Small, Medium, or Large|Medium to Large|Large & High-Risk|

---
### 3. What is difference between product and project?
> **Product** is built for a broad market of end-users and evolves continuously over time based on customer feedback
> **Project** is built to meet a specific client's requirements with a fixed start date, end date, and budget.

---
### 4. What is STLC?
> STLC stands for **Software Testing Life Cycle**. It is a sequence of phases followed by the QA team to ensure the software meets quality standards.
>
> 1. **Requirement Analysis**: Reviewing the requirements (SRS / User Stories) to understand What needs to be tested.
> 2. **Test Planning**: Defining the testing scope, strategy, schedule, tools, and team responsibilities in a Test Plan.
> 3. **Test Case Development**: Writing detailed test cases, preparing test data, and creating automation scripts.
> 4. **Test Environment Setup**: Configuring the hardware, software, and test servers required to run the tests.
> 5. **Test Execution**: Running the test cases, logging bugs if actual results don't match expected results, and retesting fixes.
> 6. **Test Closure**: Evaluating test coverage, sharing the Test Closure Report, and signing off once exit criteria are met.
---
### 5. What is the entry and exit criterial of Testing
>**Entry Criteria** are the minimum conditions that must be met before starting a testing phase, 
>**Exit Criteria** are the conditions that must be fulfilled before completing or signing off on testing."
---
### 6. What is mean by severity of bug?
>**Severity** measures **how seriously a bug impacts the functionality or stability of the application**. It is decided by the **QA Engineer** based on technical impact:
>1. **Critical (Blocker):** Complete system crash, data loss, or core feature blocked with no workaround.
>2. **High (Major):** Major functionality is broken, affecting key user workflows.
>3. **Medium (Moderate):** Minor feature malfunction with a clear workaround.
>4. **Low (Minor):** Cosmetic or UI typo issues with no impact on functionality.
### 7. What is mean by Priority of a bug ⭐
>**Priority** defines **how urgently a bug needs to be fixed** based on business impact and release timelines. It is decided by the **Product Owner / Project Manager**:
>1. **High (P1):** Must be fixed immediately; blocks release, revenue, or harms brand reputation.    
>2. **Medium (P2):** Fixed during the regular sprint or before the scheduled release.    
>3. **Low (P3):** Minimal business impact; can be deferred to a future release.
### 8. Difference between Severity and priority of bug with example
> * ***Severity** defines the **technical impact** of a bug on the application's functionality (decided by **QA**).
> * ***Priority** defines the **business urgency** and order in which the bug should be fixed (decided by the **Product Owner / Project Manager**).
> **Examples:**
> - **High Severity, High Priority:** Login or Payment button crashes the app.
> - **High Severity, Low Priority:** Crash on a rarely used legacy page or an annual report feature needed months later.
> - **Low Severity, High Priority:** Misspelled company logo or wrong price shown on the homepage banner.
> - **Low Severity, Low Priority:** Minor spelling typo in the footer or "Terms & Conditions" page.

### 9. What is bug life cycle with live Example
The **Bug Life Cycle** (or Defect Life Cycle) is the complete journey a bug goes through from the moment a QA Engineer finds and logs it until it is officially fixed, verified, and closed.

**Bug Life Cycle Flowchart (Mermaid Code for Notes)**

```mermaid
flowchart TD
    NEW[1. New] --> ASS[2. Assigned]
    ASS --> OPEN[3. Open]
    
    OPEN -->|Valid Bug| FIX[4. Fixed]
    OPEN -->|Invalid / Out of Scope| REJ[Rejected / Duplicate / Deferred]
    
    FIX --> RET[5. Pending Retest]
    RET --> VER[6. Retest]
    
    VER -->|Pass| CLO[7. Closed]
    VER -->|Fail| REO[Reopened]
    REO --> ASS
```

1. **New:** QA finds a defect and logs it in a tracking tool (like Jira) with steps to reproduce, screenshots/logs, and severity.
2. **Assigned:** The Test Lead or Project Manager reviews the bug and assigns it to the responsible developer.
3. **Open:** The developer starts analyzing and working on the fix.
4. **Fixed:** The developer fixes the code issue, pushes the changes to the QA build, and updates the status to _Fixed_.
5. **Pending Retest:** The bug is waiting in the QA queue for the new build to be deployed so QA can test it.
6. **Retest:** QA re-executes the exact failed test steps on the new build to verify the fix.
7. **Closed:** If the bug is resolved and doesn't break anything else, QA marks it **Closed**.

#### Alternative / Exception Statuses (Important for Interviews)

- **Reopened:** If the bug still occurs during Retest, QA changes the status to _Reopened_ and sends it back to the developer.
- **Rejected:** Developer/PO rejects the bug because it is not a valid defect (e.g., working as per requirements or user error).
- **Duplicate:** The exact same bug was already logged by someone else.
- **Deferred:** The bug is valid, but has low priority and is postponed to a future release.
- **Cannot Reproduce (Not Reproducible):** The developer cannot reproduce the issue in their environment (QA must attach logs/video or verify environment differences).

### 10. What is verification?
>**Verification** is a static process of checking documents, designs, and code (without executing the software) to ensure we are **building the product right** according to requirements.
>- **Methods:** Reviews, Walkthroughs, Inspections, Static Analysis.
>- **Example:** Reviewing the SRS and UI wireframes before development begins.
>- **Core Question:** _"Are we building the product right?"_
### 11. What is Validation?
>**Validation** is a dynamic process of executing the actual software to ensure we **built the right product** that satisfies end-user requirements.
>- **Methods:** Unit Testing, Integration Testing, System Testing, UAT.
>- **Example:** Running test cases on the live Login screen with valid and invalid credentials to verify actual behavior.
>- **Core Question:** _"Did we build the right product?"_

### 12. Verification vs Validation
| **Feature**          | **Verification**                          | **Validation**                             |
| -------------------- | ----------------------------------------- | ------------------------------------------ |
| **Core Question**    | _"Are we building the product right?"_    | _"Did we build the right product?"_        |
| **Execution**        | **Static** (no code execution)            | **Dynamic** (executes the actual software) |
| **What is Checked?** | Documents, SRS, designs, test cases, code | Live working software / application builds |
| **When?**            | Early in SDLC (before/during coding)      | Later in SDLC (after coding/deployment)    |
### 13.  What are Testing principles
1. **Testing Shows the Presence of Defects, Not Their Absence**
	- **What it means:** Testing can prove that bugs exist in the software, but it can **never prove** that the software is 100% bug-free. Even if all test cases pass, hidden defects may still exist.
	- **Example:** Passing 500 login and checkout tests reduces risk, but doesn't guarantee zero bugs on a rare browser/network combination.
 2. **Exhaustive Testing is Impossible**
	 - **What it means:** Testing every single combination of inputs, preconditions, and paths is practically impossible due to time and budget limits. Instead, we use **Risk-Based Testing** and **Test Design Techniques** (like BVA and Equivalence Partitioning) to test smartly.
	- **Example:** A password field accepting 8–16 alphanumeric characters has trillions of combinations—we test boundaries (`7, 8, 16, 17`) instead of every combination.
3. **Early Testing Saves Time and Money (Shift-Left)**
	- **What it means:** Testing activities should start as early as possible in the SDLC (during Requirement Analysis and Design). Fixing a requirement bug before coding is 10x–100x cheaper than fixing it after production release.
	- **Example:** Catching a missing tax calculation rule while reviewing the SRS takes 5 minutes to fix, whereas fixing it after deployment requires code changes, retesting, and a hotfix release.
4. **Defects Cluster Together (Pareto Principle / 80–20 Rule)**
	- **What it means:** A small number of modules usually contain the majority of defects (roughly **80% of bugs come from 20% of modules**) due to code complexity, frequent changes, or tight deadlines.
	- **Example:** If the Payment Gateway or Search Filter module has historically had many bugs, QA should focus heavier regression testing there.
5. **Beware of the Pesticide Paradox**
	- **What it means:** Just like insects develop resistance if you spray the same pesticide repeatedly, **running the exact same test cases over and over will eventually stop finding new bugs**. Test cases must be regularly reviewed, updated, and expanded.
	- **Example:** Adding new negative test cases and exploratory scenarios every sprint instead of only running old regression scripts.
6. **Testing is Context-Dependent**
	- **What it means:** Testing approaches vary depending on the type of application, industry, and risk level. You do not test every application the same way.
	- **Example:** An **e-commerce website** focuses heavily on load/performance and UI responsiveness during sales, whereas **banking or medical software** requires strict security, data accuracy, and regulatory compliance testing.
7. **Absence-of-Errors is a Fallacy**
	- **What it means:** Finding and fixing 99% of bugs is useless if the system is unusable or **does not fulfil the customer's actual business needs**.
	- **Example:** Building a completely bug-free food delivery app that takes 12 clicks just to add an item to the cart will still fail with users.
_**Interview Ready Checkpoint**_
- **Testing shows the presence of defects, not their absence:** Proves bugs exist, never proves 100% bug-free software.
- **Exhaustive testing is impossible:** Cannot test all combinations; use BVA, Equivalence Partitioning, and Risk-Based Testing.
- **Early testing saves time and money:** Start QA from the requirement phase (Shift-Left) to reduce fix costs.
- **Defects cluster together:** `~80%` of bugs are concentrated in `~20%` of complex modules.
- **Pesticide paradox:** Repeating the same test cases stops finding new bugs; regularly update and add new tests.
- **Testing is context-dependent:** Testing strategy depends on domain (e.g., Banking vs. E-Commerce).
- **Absence-of-errors is a fallacy:** A bug-free system is useless if it doesn't meet user and business needs.
### 14. What are the Testing Types
```mermaid
flowchart TD
    ST[Software Testing Types] --> M[1. By Execution Method]
    ST --> F[2. Functional Testing]
    ST --> NF[3. Non-Functional Testing]
    ST --> L[4. Levels of Testing]

    M --> M1[Manual Testing]
    M --> M2[Automation Testing]

    F --> F1[Smoke & Sanity]
    F --> F2[Regression & Retesting]
    F --> F3[Exploratory & Ad-Hoc]
    F --> F4[End-to-End / UAT]

    NF --> NF1[Performance / Load / Stress]
    NF --> NF2[Security Testing]
    NF --> NF3[Usability & Accessibility]
    NF --> NF4[Compatibility Testing]

    L --> L1[Unit -> Integration -> System -> Acceptance]
```
Software testing types are broadly divided into **Functional** (checks _What_ the system does) and **Non-Functional** (checks _how well_ the system performs):

- **Functional Testing:** Smoke, Sanity, Retesting, Regression, End-to-End (E2E), Exploratory, Ad-Hoc, and UAT (Alpha/Beta).
- **Non-Functional Testing:** Performance (Load/Stress), Security, Compatibility (Cross-browser/device), Usability, and Accessibility.
- **By Code Access:** Black-Box (no code visibility), White-Box (full code visibility), and Grey-Box (partial code/DB/API knowledge).
### 15. What is the functional Testing
**Functional Testing** is a black-box testing process that verifies **What the system does** by testing each feature against business requirements (SRS / User Stories). We provide inputs, observe the behavior, and compare actual results with expected results.
1. Smoke Test
2. Sanity Test
3. Regression Test
4. ReTest
5. End-To-End Test
6. Exploratory Test
7. Ad-Hoc Test
8. UAT Test
9. Alpha Test
10. Beta Test
11. unit Test
12. Integration test
### 16. What is Non-Functional Test
**Non-Functional Testing** verifies **how well the system performs** rather than What specific features it has. It validates quality attributes like speed, stability, security, usability, and compatibility.

- **Includes:** Performance (Load, Stress, Spike, Soak), Security, Compatibility, Usability, and Accessibility testing.
- **Example:** Ensuring the login page loads within 2 seconds and supports 5,000 concurrent users without crashing.

1. Performance test
2. Security Test
3. Compatibility Test
4. Accessibility Test
5. Usability Test
### 17. What is smoke Test?
**Smoke Testing** (also called **Build Verification Testing**) is a quick, high-level check performed on a new build to verify that **critical core functionalities work properly** and the build is stable enough for detailed testing.

- **Approach:** Broad and shallow testing of critical workflows.
- **Outcome:** If it fails, QA immediately rejects the build; if it passes, detailed testing begins.
- **Example:** Verifying app launch, login, product search, add to cart, and logout on a new e-commerce build.
## 18. What is sanity test
**Sanity Testing** is a narrow and deep subset of regression testing performed after minor code changes or bug fixes to verify that the **specific updated functionality works properly** and nearby logic isn't broken.

- **Approach:** Narrow and deep focus on the modified module.
- **Example:** After a bug fix on the promo code field, testing valid/invalid promo codes, discount calculations, and cart totals without re-testing the entire app.
### 19. Smoke Test VS Sanity testing
|**Feature**|**Smoke Testing**|**Sanity Testing**|
|---|---|---|
|**Goal**|Verify **overall build stability** before detailed testing.|Verify **specific bug fixes or minor changes** work properly.|
|**Scope**|**Broad & shallow** (covers all core end-to-end flows).|**Narrow & deep** (focuses only on the changed module).|
|**When Used**|On initial/major new builds.|On stable builds after minor patches/bug fixes.|
|**Execution**|Usually scripted and often automated in CI/CD.|Usually unscripted and executed manually.|
### 20. What is Regression Testing
**Regression Testing** is the process of re-executing previously passed test cases after code changes (new features, bug fixes, or configuration updates) to confirm that **existing functionalities continue to work without new bugs**.

- **Types:** Corrective, Retest-All, and Selective (Partial) Regression.
- **Example:** After adding a new "Pay with UPI" option, re-testing Credit Card payments, Promo Codes, and Cart totals to ensure nothing broke.
### 21. What is Retesting
**Retesting** (Confirmation Testing) is the process of re-running the **exact failed test cases** with the same test data after a developer fixes a bug, to verify that the specific issue is resolved.
- **Priority:** Always executed **before** Regression Testing.
- **Example:** Re-testing promo code `SAVE20` on a `$49.99` cart after the developer fixes the crash bug.

### 22. Difference between Sanity and Regression testing
- **Sanity Testing** is a **narrow and deep** check performed after a minor bug fix or small change to confirm that the **specific updated area works properly** (usually unscripted and manual).
- **Regression Testing** is a **broad** check of previously passed test cases across impacted modules to confirm that **recent changes did not break existing functionality** (scripted and heavily automated).
**Example:** After a bug fix on the promo code field, testing valid/invalid promo codes and cart totals is **Sanity Testing**, while re-testing payment methods, shipping options, and order emails is **Regression Testing**.
### 23. What are the test design techniques
```mermaid
flowchart TD
    TDT[Test Design Techniques] --> BB[1. Black-Box Techniques<br/>Specification-Based]
    TDT --> WB[2. White-Box Techniques<br/>Structure-Based]
    TDT --> EB[3. Experience-Based Techniques]

    BB --> BB1[Equivalence Partitioning - ECP]
    BB --> BB2[Boundary Value Analysis - BVA]
    BB --> BB3[Decision Table Testing]
    BB --> BB4[State Transition Testing]
    BB --> BB5[Use Case Testing]

    WB --> WB1[Statement Coverage]
    WB --> WB2[Branch / Decision Coverage]
    WB --> WB3[Path Coverage]

    EB --> EB1[Error Guessing]
    EB --> EB2[Exploratory Testing]
    EB --> EB3[Checklist-Based Testing]
```

### 24. what is black box testing
**Black-Box Testing** is a testing technique where the tester validates the application's functionality based purely on **inputs and expected outputs**, without looking at the internal source code or logic.
- **Who does it?** QA Engineers and End Users (System Testing & UAT).
- **Techniques:** Equivalence Partitioning (ECP), Boundary Value Analysis (BVA), Decision Tables, State Transition, and Use Case Testing.
- **Example:** Testing a login screen with valid and invalid credentials to check UI behavior without inspecting backend code.
```mermaid
flowchart LR
    IN[Inputs<br/>Valid & Invalid Data] --> BB[Software Application<br/>Internal Code Hidden]
    BB --> OUT[Actual Outputs]
    OUT --> CMP{Matches Expected Output?}
    CMP -->|Yes| PASS[Test Passed]
    CMP -->|No| FAIL[Bug Logged]
```
### 25. what is Beta testing
### 26. What is Apha testing

### 27. What is End-To-End testing
### 28. what is UAT
**User Acceptance Testing (UAT)** is the final phase of testing before production go-live where **real end users or clients** validate end-to-end business workflows in a production-like environment to confirm the software is ready for real-world use.
- **Types:** Alpha Testing (internal site), Beta Testing (external end users), Contract Acceptance, and Regulatory Acceptance.
- **Outcome:** Formal **UAT Sign-Off** from the client/Product Owner to deploy to production.
```mermaid
flowchart LR
    UT[1. Unit Testing<br/>Developers] --> IT[2. Integration Testing<br/>Dev / QA]
    IT --> ST[3. System Testing<br/>QA Team]
    ST --> UAT[4. UAT<br/>Client / End Users]
    UAT --> PROD[5. Production Go-Live]
```

### 29. what are the testing techniques
```mermaid
flowchart TD
    TT[Software Testing Techniques] --> ST[1. Static Testing<br/>Without Code Execution]
    TT --> DT[2. Dynamic Testing<br/>With Code Execution]

    ST --> ST1[Informal Review]
    ST --> ST2[Walkthrough]
    ST --> ST3[Technical Review]
    ST --> ST4[Inspection]
    ST --> ST5[Static Code Analysis]

    DT --> BB[Black-Box<br/>Specification-Based]
    DT --> WB[White-Box<br/>Structure-Based]
    DT --> GB[Grey-Box<br/>Hybrid]
    DT --> EB[Experience-Based]

    BB --> BB1[ECP, BVA, Decision Table,<br/>State Transition, Use Case]
    WB --> WB1[Statement, Branch,<br/>Path Coverage]
    EB --> EB1[Error Guessing,<br/>Exploratory, Checklist]
    
```
**Black Box Testing Techniques**
1. Boundary value analysis(BVA)
2. Equivalence Class Partitioning (ECP)
3. Decision Table Testing
4. State Transition Testing
5. Use Case Testing
6. Error Guessing
Testing techniques fall into two major categories:
 - **Static Testing Techniques (No Code Execution):** Informal Reviews, Walkthroughs, Technical Reviews, Inspections, and Static Code Analysis.
- **Dynamic Testing Techniques (With Code Execution):**
	- **Black-Box:** Equivalence Partitioning (ECP), Boundary Value Analysis (BVA), Decision Tables, State Transition, and Use Case Testing.
	- **White-Box:** Statement Coverage, Branch Coverage, and Path Coverage.
	- **Grey-Box:** Hybrid testing using UI + API/Database/Log verification.
	- **Experience-Based:** Error Guessing, Exploratory Testing, and Checklist-Based Testing.
### 30. What is boundary value analysis
**Boundary Value Analysis (BVA)** is a black-box test design technique that tests values at the **edges (boundaries)** of valid and invalid input ranges (`min-1, min, min+1` and `max-1, max, max+1`), because developers frequently make `<` vs `<=` mistakes at boundaries.

- **Example (Age `18 to 60`):** Test **`17, 18, 19`** (lower edge) and **`59, 60, 61`** (upper edge) instead of testing every number from 1 to 100.
```mermaid
flowchart LR
    INV1["min - 1<br/>(Invalid)"] --- MIN["min<br/>(Valid)"]
    MIN --- MIN1["min + 1<br/>(Valid)"]
    MIN1 -. "Valid Range" .- MAX1["max - 1<br/>(Valid)"]
    MAX1 --- MAX["max<br/>(Valid)"]
    MAX --- INV2["max + 1<br/>(Invalid)"]
```

### 31. What is the Equivalent Class Partition
**Equivalence Class Partitioning (ECP)** is a black-box test design technique that divides input data into valid and invalid groups (partitions) where all values in a group are expected to behave identically. Testing **one representative value** from each partition covers the entire group.
- **Example (Age `18 to 60`):** Divide into three partitions—`< 18` (test `12`), `18–60` (test `35`), and `> 60` (test `75`).
```mermaid
flowchart LR
    INV1["Invalid Partition 1<br/>Age: less than 18<br/>(Test: 12)"] --- VAL["Valid Partition<br/>Age: 18 to 60<br/>(Test: 35)"]
    VAL --- INV2["Invalid Partition 2<br/>Age: greater than 60<br/>(Test: 75)"]
```

### 32. What is quality assurance and quality control
- **Quality Assurance (QA):** A **proactive, process-oriented** approach focused on **preventing defects** across the SDLC through standards, requirement reviews, and process audits (**Verification**).
    
- **Quality Control (QC):** A **reactive, product-oriented** approach focused on **detecting defects** in the actual software by executing test cases and logging bugs (**Validation**).
    
- **Simple Rule:** QA improves the **process** to prevent bugs; QC tests the **product** to catch bugs.
### 33. What is the difference between a Defect, an Error, and a Failure?
```mermaid
flowchart LR
    E["1. Error (Mistake)<br/>Human makes a coding mistake"] --> D["2. Defect (Fault / Bug)<br/>Flaw exists in code or software"]
    D --> F["3. Failure<br/>Software crashes or gives wrong output when run"]
```
- **Error:** A **human mistake** made by a developer while writing code or logic (e.g., writing `>` instead of `>=`).
- **Defect:** The **flaw in the code/software** caused by an error that deviates from business requirements.
- **Bug:** The **informal name for a Defect** found by QA during testing and logged in a tracking tool (e.g., Jira).
- **Failure:** When the software **actually breaks or produces wrong output** at runtime for the user because of a defect.

|**Term**|**Core Definition**|**Who Causes / Finds It?**|**When Does It Happen?**|
|---|---|---|---|
|**Error (Mistake)**|A **human mistake** made by a developer, designer, or analyst while writing code or requirements (e.g., wrong formula, typo, misunderstood requirement).|**Human** (Developer / BA)|During coding, design, or requirement gathering.|
|**Defect (Fault)**|The **actual flaw or imperfection** inside the code or software caused by an Error, making the software deviate from requirements.|**QA Engineer** (during testing)|When reviewing code or executing tests before release.|
|**Bug**|The **informal/industry name for a Defect** once QA finds it during testing and logs it in a bug-tracking tool (like Jira). _(Note: Many teams use "Defect" and "Bug" interchangeably.)_|**QA Engineer**|During QA test execution (System, Integration, Regression).|
|**Failure**|The **visible inability** of the software to perform its required function when executed by an end user or tester (the runtime symptom of a defect).|**End User / Customer** (or QA at runtime)|When the software is executed (especially in production).|
## What are the four level of Testing

## What is unit testing
## What is integration testing
## What is system testing
## What is positive testing and negative testing

## What is grey box testing

## What is gamma testing

> [!IMPORTANT]
> dhgs
## What is UAT testing and who will perform
## What is the difference between testcase and Test Scenario
## []how do yoy test the feature with no interface
## ❗ how to handle production issues
## how to prioritize the testign when have limited time
## What is requirement tracibility matrix
**midlevel**
## What is risk based testing adn ho to implement
## how to handle the bug if developer marked as NAB even itsis vaklid
## What are th emetric do you track during test execution
## What is stbs abd drivers in integration testing 
## What is the role of QA in Agile/scrum ceremonies 
## Differentiate Definition of Ready (DoR) vs. Definition of Done (DoD).
## What is QA metrics


### A critical bug is found one day before the production release. How do you handle it?
[!IMPORTANT]

- ==What is the CAP theorem?==



# Playwright Automation
---

### Missing Manual Testing Questions (Added from Master List)

#### Fundamentals & Processes
- What is Shift-Left Testing, and how does it benefit a project?
- What is the difference between Static Testing and Dynamic Testing?

#### Testing Types & Approaches
- What are the different Integration Testing approaches? (Top-Down, Bottom-Up, Big Bang, Sandwich/Hybrid)
- How do you decide which test cases should be included in a Regression Suite?
- What is Exploratory Testing, and how is it different from Ad-Hoc Testing?
- What are Monkey Testing and Gorilla Testing?
- What is Compatibility Testing (Cross-Browser & Cross-Device) and Usability Testing?
- What is Globalization (I18n) vs. Localization (L10n) testing?

#### Test Design & Artifacts
- What is the difference between a Test Strategy and a Test Plan?
- What are the key components of a Test Plan document?
- What are all the fields in a standard Test Case template?
- What is Decision Table Testing, and when do you use it?
- What is State Transition Testing? (Explain with an example like Login/ATM)
- What is Error Guessing?
- What is Test Coverage, and can we ever achieve 100% testing?
- What is Test Data Management, and how do you create realistic test data?

#### Defect Management & Metrics
- Give real-world examples for all 4 Severity/Priority combinations (High/High, High/Low, Low/High, Low/Low).
- What essential details must be included in a good Bug Report?
- What is Defect Leakage vs. Defect Density vs. Defect Age?
- What is Root Cause Analysis (RCA), and when does QA perform it?
- What is a Bug Triage meeting, and who attends it?

#### Agile / Scrum Practices
- How do you estimate testing effort in Agile (e.g., Story Points, Planning Poker)?
- What is In-Sprint Automation, and how do you manage testing when development finishes late in the sprint?
- What is a Burn-down Chart vs. a Burn-up Chart?

#### Web, API & Database Basics (Expected for Manual Testers)
- What happens behind the scenes when you enter a URL in a browser?
- What is the difference between Cookies, Session Storage, and Local Storage?
- What are the most common HTTP Methods (GET, POST, PUT, PATCH, DELETE) and Status Codes (200, 201, 400, 401, 403, 404, 500)?
- How do you manually test a REST API using Postman when the UI isn't ready yet?
- How do you perform Database Testing manually using SQL? (Verifying UI data against DB tables, joins, constraints)

#### Scenario-Based & Practical Questions
- **Incomplete Requirements:** You are asked to test a new feature, but there is no SRS or documentation—how do you proceed?
- **Test Scenarios Exercise:** Write positive, negative, security, and UI test scenarios for:
  - A Login Page (with 2FA / Forgot Password)
  - An E-Commerce Checkout & Payment Gateway
  - A File Upload feature
- **Role-Based Access Control (RBAC):** How do you test an application with Admin, Manager, and Guest roles?
- **Slow Application:** Users report that a page feels slow—how do you investigate and report it as a manual tester?
- **Third-Party Dependency:** How do you test a feature (like a payment gateway or SMS OTP) when the third-party service is down in QA?
- **Automation Candidacy:** How do you decide which manual test cases are good candidates for automation vs. keeping manual?