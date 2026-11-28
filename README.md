<div align="center">

# Kane CLI + TestMu AI Assignment

Professional browser automation scenarios built with Kane CLI and validated in TestMu AI.

[![GitHub last commit](https://img.shields.io/github/last-commit/ThatKunaal/testmuai-assignment?style=flat-square)](https://github.com/ThatKunaal/testmuai-assignment/commits/main)
[![Repository size](https://img.shields.io/github/repo-size/ThatKunaal/testmuai-assignment?style=flat-square)](https://github.com/ThatKunaal/testmuai-assignment)
[![KaneAI Playground](https://img.shields.io/badge/KaneAI-Playground-6c5ce7?style=flat-square)](https://kaneai-playground.lambdatest.io/)

</div>

## Overview

This repository demonstrates three practical Kane CLI testing patterns on the KaneAI Playground:

1. Capture and reuse values generated at runtime.
2. Protect sensitive variables and replay authored tests from cache.
3. Validate browser behavior that is not visible in the page UI through DevTools checks.

The suite is written as readable Markdown test cases so the intent is easy to review, maintain, and run again.

## Scenario coverage

| Scenario | What it demonstrates | Test case | Evidence |
| --- | --- | --- | --- |
| 1. Dynamic values | Runtime extraction, value reuse, URL/title/content/visual assertions | [scenario1_test.md](./scenario1_test.md) | [Test Manager screenshot](./screenshots/scenario1-test-manager.png) |
| 2. Secrets and replay | Reusable import, variables, masked password, submission validation, cached replay | [scenario2_test.md](./scenario2_test.md) | [Test Manager screenshot](./screenshots/scenario2-test-manager.png) |
| 3. DevTools validation | Console error detection and network response health | [scenario3_test.md](./scenario3_test.md) | [Test Manager screenshot](./screenshots/scenario3-test-manager.png) |

## Results at a glance

| Run | Result | Evidence |
| --- | --- | --- |
| Scenario 1 authoring run | Passed 6/6 steps | `71116b6a-2300-4cf6-8628-9570db751cc7` |
| Scenario 2 authoring run | Passed 4/4 steps | `97d2deed-0764-4ed7-aa24-9b617d62803f` |
| Scenario 2 replay run | Passed 4/4; 4 replay decisions; 0 authoring decisions | `4c58e8a7-a12c-476b-bc6a-76d5f113358f` |
| Scenario 3 corrected test run | Passed 3/3 steps | `5cf4eeb4-10ae-4d57-b4b9-79dd23c34e0f` |
| Scenario 3 full DevTools run | No console errors; no 5xx responses; document status 200 | `5178d931-0f5b-41d5-a4d6-604df9f37123` |

## How the suite is organized

```text
.
├── scenario1_test.md                  # Dynamic values and mixed assertions
├── scenario2_test.md                  # Secrets, imports, and replay
├── scenario3_test.md                  # Console and network checks
├── helpers/
│   └── open_playground.md              # Shared setup imported with @import
├── screenshots/                        # Test Manager dashboard captures
├── output-scenario1/                   # Scenario 1 execution evidence
├── output-scenario2/                   # Scenario 2 execution evidence
├── output-scenario3/                   # Scenario 3 execution evidence
└── .testmuai/variables/                # Local variables; excluded from Git
```

## Key implementation details

### Runtime value extraction

Scenario 1 stores the generated confirmation as `completion_message`, then validates that same runtime value later. This proves the test is data-driven instead of relying on a hardcoded confirmation string.

### Reusable setup and replay

Scenario 2 imports [helpers/open_playground.md](./helpers/open_playground.md), uses `tester_email` and `tester_password` variables, and marks the password as a secret. The first run authors the flow; subsequent runs can replay the recorded actions from cache.

### DevTools assertions

Scenario 3 checks for unhandled JavaScript console errors and 5xx network responses. The full DevTools command also verifies that the document request returns HTTP 200.

## Run locally

### Prerequisites

- Node.js and Kane CLI installed.
- Kane CLI authenticated with the TestMu AI account.
- A local secret variable file at `.testmuai/variables/scenario2.json`.

### Run the scenarios

```powershell
kane-cli testmd run .\scenario1_test.md --agent --headless --assertion-mode visual --timeout 240
kane-cli testmd run .\scenario2_test.md --agent --headless --timeout 240
kane-cli testmd run .\scenario3_test.md --agent --headless --timeout 180
```

### Run the complete DevTools check

```powershell
kane-cli run "Open https://kaneai-playground.lambdatest.io/ and wait until it loads. Assert there are no unhandled JavaScript console errors. Assert no network request returned a 5xx response and the document request returned HTTP 200." --agent --headless --network-ws --timeout 180 --url https://kaneai-playground.lambdatest.io/
```

## Secret handling

The local variable file contains the demo password required by Scenario 2. It is excluded by [.gitignore](./.gitignore) and must not be committed. Use an environment-specific secret when running the suite outside the workshop environment.

## Visual evidence

<table>
  <tr>
    <td><strong>Scenario 1</strong><br><a href="./screenshots/scenario1-test-manager.png"><img src="./screenshots/scenario1-test-manager.png" alt="Scenario 1 Test Manager result" width="320"></a></td>
    <td><strong>Scenario 2</strong><br><a href="./screenshots/scenario2-test-manager.png"><img src="./screenshots/scenario2-test-manager.png" alt="Scenario 2 Test Manager result" width="320"></a></td>
    <td><strong>Scenario 3</strong><br><a href="./screenshots/scenario3-test-manager.png"><img src="./screenshots/scenario3-test-manager.png" alt="Scenario 3 Test Manager result" width="320"></a></td>
  </tr>
</table>

## Links

- [GitHub repository](https://github.com/ThatKunaal/testmuai-assignment)
- [KaneAI Playground](https://kaneai-playground.lambdatest.io/)
- [TestMu AI](https://www.testmu.ai/)
