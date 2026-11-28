---
mode: testing
max_steps: 35
url: https://kaneai-playground.lambdatest.io/
variables:
  tester_email:
    value: "demo@example.com"
  tester_password:
    secret: true
---

# Scenario 1: Dynamic values and mixed assertions

## Open the Playground
@import ./helpers/open_playground.md

## Complete the guided flow
Enable notifications, select Safari as the browser, select Mobile App as the platform, and fill the Email field with {{tester_email}} and the Password field with {{tester_password}}. Submit the form and wait for the success state.

## Capture the runtime confirmation
Store the exact visible success confirmation message beneath the green checkmark as `completion_message`. Do not hardcode the message.

## Reuse the captured value
Assert: the page contains the stored `completion_message` value. Assert: the green success confirmation remains visible.

## Assert the destination URL
Assert: the current URL contains "kaneai-playground.lambdatest.io".

## Assert the page title
Assert: the page title contains "KaneAI".

## Assert the visual result
Assert: the green success checkmark and the captured completion message are visible.
