# Kane CLI + TestMu AI assignment

This project contains a professionalized implementation of the three Kane CLI scenarios from the assignment.

## Test suite

| Test | Assignment coverage | File |
| --- | --- | --- |
| Scenario 1 | Runtime value extraction, reuse, and mixed assertions | [scenario1_test.md](./scenario1_test.md) |
| Scenario 2 | Reusable setup, variables, masked secret, submission validation, and replay | [scenario2_test.md](./scenario2_test.md) |
| Scenario 3 | Console errors and network response health | [scenario3_test.md](./scenario3_test.md) |

## Design notes

- The shared Playground navigation is maintained once in [helpers/open_playground.md](./helpers/open_playground.md) and imported with `@import`.
- Scenario 1 captures the generated confirmation at runtime as `completion_message`; it is never hardcoded and is reused in later assertions.
- Scenario 1 deliberately combines content, URL, title, and visual assertions.
- Scenario 2 uses `tester_email` and `tester_password` variables. The password is marked `secret: true` and is kept in the local project variable store instead of the test body.
- Scenario 2 is structured so the first run authors the flow and later runs can replay it from cache without re-authoring.
- Scenario 3 is executed with `--network-ws` for DevTools-backed checks. The saved `testmd` flow validates console health and absence of 5xx responses; the DevTools run additionally verified document HTTP status 200.

## Run commands

```powershell
kane-cli testmd run .\scenario1_test.md --agent --headless --assertion-mode visual --timeout 240
kane-cli testmd run .\scenario2_test.md --agent --headless --timeout 240
kane-cli testmd run .\scenario3_test.md --agent --headless --timeout 180
```

For the full DevTools network check, including document status:

```powershell
kane-cli run "Open https://kaneai-playground.lambdatest.io/ and wait until it loads. Assert there are no unhandled JavaScript console errors. Assert no network request returned a 5xx response and the document request returned HTTP 200." --agent --headless --network-ws --timeout 180 --url https://kaneai-playground.lambdatest.io/
```

## Evidence

- Scenario 1: passed 6/6; Test Manager case `01M8GS9MB77HGPZ46235JN2SGB`; evidence `71116b6a-2300-4cf6-8628-9570db751cc7`.
- Scenario 2 authoring run: passed 4/4; Test Manager case `01M8GRVX3ZHM4TWQF60Y9ZB7G7`; evidence `97d2deed-0764-4ed7-aa24-9b617d62803f`.
- Scenario 2 replay run: passed 4/4 with `replay_decisions: 4` and `author_decisions: 0`; evidence `4c58e8a7-a12c-476b-bc6a-76d5f113358f`.
- Scenario 3 corrected `testmd` run: passed 3/3; evidence `5cf4eeb4-10ae-4d57-b4b9-79dd23c34e0f`.
- Scenario 3 full DevTools run: console errors `false`, network 5xx responses `false`, document HTTP status `200`; evidence `5178d931-0f5b-41d5-a4d6-604df9f37123`.

## Result screenshots

- [Scenario 1 Test Manager result](./screenshots/scenario1-test-manager.png)
- [Scenario 2 Test Manager result](./screenshots/scenario2-test-manager.png)
- [Scenario 3 Test Manager result](./screenshots/scenario3-test-manager.png)

## Secret handling

The local variable file [scenario2.json](./.testmuai/variables/scenario2.json) contains the demo password used for the exercise. It is intentionally excluded from Git by [.gitignore](./.gitignore). Replace it with an environment-specific secret before sharing or committing the project.
