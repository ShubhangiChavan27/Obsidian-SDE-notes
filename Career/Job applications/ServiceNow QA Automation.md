# ServiceNow QA Automation — Interview Cheat Sheet

Quick-reference notes for Monday's interview. Focus is on being able to speak clearly about each concept, not deep mastery.

## 1. ServiceNow Platform Basics

|Term|What it means|
|---|---|
|Instance|A single copy of the ServiceNow platform (your company's environment). A Personal Developer Instance (PDI) is a free instance for learning/testing.|
|Module|A functional area inside ServiceNow, e.g. Incident Management, Change Management, Problem Management|
|Table|ServiceNow stores data in tables, similar to database tables (e.g. `incident`, `change_request`)|
|Record|A single row/entry in a table (e.g. one incident ticket)|
|Update Set|A package of configuration changes that can be moved between instances (like a deployment package)|

**Why this matters for QA:** Testing ServiceNow means validating that records are created/updated correctly, workflows trigger as expected, and integrations pass data correctly between the platform and other systems.

## 2. ServiceNow ATF (Automated Test Framework)

**What it is:** A built-in ServiceNow tool for creating automated tests without writing code — similar in spirit to Selenium, but native to the platform and using pre-built test steps.

**Core concepts:**

- **Test** — a single scenario built from a sequence of steps (e.g. "Create an Incident and verify it's assigned correctly")
- **Test Step** — an individual action, like "Open a form," "Set field values," "Impersonate a user," or "Server-side step" (checks backend data directly)
- **Test Suite** — a collection of related tests run together, useful for regression testing after an upgrade
- **Client Test Step vs Server Test Step** — client steps interact with the UI (like a browser test); server steps check data or logic directly on the backend

**How to talk about it in the interview:** "ATF lets QA validate ServiceNow-specific behavior — form submissions, workflow triggers, ACLs — without needing full coding scripts, which is different from a general tool like Selenium that interacts with any web page through the DOM."

## 3. Selenium Basics

|Term|What it means|
|---|---|
|WebDriver|The core Selenium component that controls a browser programmatically|
|Locator|How Selenium finds an element on a page — by ID, class name, XPath, or CSS selector|
|Test Script|Code that opens a browser, performs actions (click, type, submit), and checks results|
|Explicit Wait|Telling Selenium to wait for a specific condition (like an element becoming visible) before proceeding — important because web pages load asynchronously|

**Selenium vs ATF:** Selenium is a general-purpose browser automation tool used across any web application. ATF is ServiceNow-specific and built into the platform, so it understands ServiceNow's internal structure (forms, workflows) more natively.

## 4. API Testing & Postman

|Term|What it means|
|---|---|
|REST API|A way for systems to communicate over HTTP using standard methods|
|GET|Retrieve data (e.g. fetch an incident record)|
|POST|Create new data (e.g. create a new incident)|
|PUT/PATCH|Update existing data|
|DELETE|Remove data|
|Status Code|The server's response code — 200 (success), 201 (created), 400 (bad request), 401 (unauthorized), 404 (not found), 500 (server error)|
|Postman Collection|A saved group of API requests, useful for organizing and re-running tests|

**Why it matters for ServiceNow QA:** ServiceNow exposes REST APIs (Table API, Import Set API) that integrations use to create/update records. Testing these means sending requests and verifying the response data and status codes are correct.

## 5. Framing Your Background

Use this structure if asked "Do you have ServiceNow experience?":

> "I haven't worked on the ServiceNow platform directly yet, but I have [X years] of experience validating backend logic and integrations in telecom charging systems, which involved testing data flows, API behavior, and edge cases closely — similar principles to what ServiceNow QA requires. I've spent time this week getting hands-on with a ServiceNow developer instance and ATF to build a working foundation."

**Key principle:** Be honest about the gap, but pair it with a concrete, credible parallel from your real experience.