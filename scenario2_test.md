---
mode: testing
max_steps: 30
url: https://kaneai-playground.lambdatest.io/
variables:
  tester_email:
    value: "demo@example.com"
  tester_password:
    secret: true
---

# Scenario 2: Secrets and replayable tests

## Reusable Playground setup
@import ./helpers/open_playground.md

## Fill the form with test data
Enable notifications, select Safari as the browser, select Mobile App as the platform, and fill the Email field with {{tester_email}} and the Password field with {{tester_password}}. Keep the password masked in logs and screenshots.

## Submit the form
Submit the form and wait until the success state is visible.

## Validate the success confirmation
Assert: the success confirmation is visible. Assert: it confirms that the Playground form submission completed successfully.
