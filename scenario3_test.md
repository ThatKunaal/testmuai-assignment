---
mode: testing
max_steps: 20
url: https://kaneai-playground.lambdatest.io/
---

# Scenario 3: Verify what you cannot see

## Open the Playground
Open https://kaneai-playground.lambdatest.io/ and wait until the page is fully loaded.

## Check browser console health
Assert: there are no unhandled JavaScript console errors on the page.

## Check network response health
Assert: no network request returned a 5xx response.
