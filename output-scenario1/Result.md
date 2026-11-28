---
test: ../scenario1_test.md
status: passed
started: 2026-11-28T09:53:30.598Z
duration_s: 182
session_id: 4e99ee88-2147-4097-8d74-84e9bdce4c5c
---

# Scenario 1: Dynamic values and mixed assertions — Result

## Open the Playground ✓ passed (21s)
md5: 3eb3ce3e8963426f94c9d7e8ffa052dd
Open https://kaneai-playground.lambdatest.io/ and wait until the guided walkthrough is visible.

## Complete the walkthrough ✓ passed (52.5s)
md5: a1cd86901e3f3a9efc81c8a7ef4071b6
Enable notification, choose Safari, switch to Mobile App, fill Email with {{tester_email}} and Password with {{tester_password}}, then submit the form.

## Capture the runtime confirmation ✓ passed (29.2s)
md5: b0cccd48b32335daf737896c00e92432
Store the visible success confirmation message as 'completion_message'.

## Reuse the captured value ✓ passed (27.9s)
md5: 0f06ae1a85bc7cd48b16cdfa6bfb1d37
Verify that the page contains the stored completion_message value and that the success confirmation is still visible.

## Assert URL and title ✓ passed (16.4s)
md5: 41fef8ab8f345be201a570386b81188e
Assert: URL contains "kaneai-playground.lambdatest.io". Assert: the page title contains "KaneAI".

## Assert the visual result ✓ passed (28.8s)
md5: 3848a9c0ea80dd3d5f45b992d15ef086
Assert: the green success checkmark and the confirmation message are visible.
