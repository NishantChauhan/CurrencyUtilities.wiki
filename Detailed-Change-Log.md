* 2020-06-08 - Improvements to CI

  * Improvements
    1) Archived Test and Coverage Results
    2) Added coverage to ci-test
    3) Support for New Microsoft Edge Chromium Browser
    4) Added quick sanity test script
  * Defects
    1) Cosmetic Spelling changes

* 2020-06-07 - Added new tests and setup new jobs in continuous deployment

  * Improvements
    1. Added new jobs for End to End Test of production post deployment
    2. Added test for cache response validation
    3. Added names to the Continuous Integration steps in GitHub Actions

* 2020-06-03 Resolves #16 - Issue with incorrect cache handling of back end API

* 2020-05-29 - Improvements to Continuous Integration
    
  * Improvements
    1. Added badge to Readme.md file
    2. Added Firefox Support for E2E Test
    3. Added Heroku Deployment to Git Actions
    
* 2020-05-29 - Documentation and Integration

  * Integrations
    1. Updated Git Workflow for test on develop
    2. Docker hub integration setup
    3. Added demo gif to documentation
    4. Moved Project Information to GitHub Wiki

* 2020-05-27 07:51:31 - Added New Currency Provider

  * Updates
    1. Moved from fixer.io to exchangeratesapi.io
  * Enhancement
    1. Added karma spec reporter to print summary on console
    2. Displayed currency provider URL and changed the result component
    3. Updated Angular Dependencies
  * Defects
    1. Fixed issue with screenshot reporter

* 2020-05-25 - Added support for standalone angular server deployment pointing directly to currency provider.

  * Updates
    1. Added mapping from currency provider objects to local objects.
    2. Added support for error handling structures from currency provider.
    3. Added meta tag "Content-Security-Policy" content="upgrade-insecure-requests"

* 2020-05-17 - Added cache handling to avoid duplicate requests to back end api

  * Updates
    1. Code will replay the last response is successful.
    2. The server request for currency conversion will not be made until cacheExpiryTimeout
  * Enhancement
    1. Enabled spell checker
    2. Upgraded Angular Dependencies
    3. Added Async Validator for supported Currencies
  * Defects
    1. Fixed alignment on Firefox for mat-card-actions
    2. Mocked Mat Icon Module to remove errors in UT

* 2020-05-09 - Upgraded Design with Angular Material

  * Design Changes
    1. Added custom theme
    2. Replaced currency icon
    3. Converted to widget form
    4. Autocomplete for currency selection with filter
    5. Removed the target amount input control and moved to view child
    6. Side Navigation Bar
    7. Updated About page
  * Bug Fixes
    1. Update test for mock response to use 1000 instead of 1
    2. More fixes for devalued currencies
    3. Trailing 0 after decimal removed
    4. Converted tests from sync to async for asynchronous code
    5. prettier end of line as 'auto' to avoid issues with CRLF.
  * Improvements
    1. Moved common testing modules to a file.
    2. Prettier and Eslint integration.
    3. Added lint staged plugin and pre-commit hook.
    4. Expected Conditions in protractor for waiting for page loads
    5. Added tests for converter card error page

* 2020-04-29 - Added Error handling support

  * Updates
    1. Added Converter Error Component for back end error response
    2. Implemented unit specs for success and error alerts for converter card.

* 2020-04-21 - Added Support for all currencies

  * Updates
    1. New endpoint exposed by back end API to get supported currencies.
    2. Displayed all supported currencies in the drop down

* 2020-04-19 - Separated E2E protractor config for ci and local environment

  * Updates
    1. Added nginx configuration
    2. Added ci-e2e configuration in package.json

* 2020-04-15 - Added Support for Docker

  * Updates
    1. Created docker file to include the test and build phases
    2. Removed Build and Test phases as it is controlled by Docker build

* 2020-04-03 - Created Jenkins Pipeline with following changes.

  * Updates
    1. Jenkinsfile to add pipeline with Build, Test and Deliver Stages
    2. Modified Karma to support ChromeHeadless No Sandbox test on alpine linux
    3. Formatting changes - removed editor config and prettier made default
    4. Added standardize to the build scripts

* 2020-03-29 - Integrated Angular FE with Spring boot BE

  * Updates
    1. Updated mock responses
    2. HttpClientModuleSupport, E2E test and UT modified
    3. Minor bug fixes - 0 INR (target currency.
    4. All E2E and UT tests successfully completed.

* 2019-06-16 - Fixed Code Coverage and E2E sanity

* 2019-06-12 - Update child component with changes in source and target Amount on type

* 2019-06-06 - Added Validators

  * Updates
    1. Added validators for source amount and target amount.
    2. Added 2 point precision for target amount.

* 2019-06-05 - Added Test Suite

  * Updates
    1. Completed E2E sanity flows
    2. Added Suite for basic sanity

* 2019-06-02 - Additional Test Setup

  * Updates
    1. Added Observable for get Latest Rates API
    2. Added Fake Currency Utility Service and time out
    3. Added Test for service using Fake Service
    4. Added timeout in unit test. UT passed for convert currency.

* 2019-06-01 - Basic Testing

  * Updates
    1. npm test and npm e2e passed
    2. Added Common Data Types to pass data between components
    3. basic validation and conversion working

* 2019-05-31 - Conversion Feature Changes

  * Currency Converter Card
    1. Source Currency and Source Amount, Target Currency and Target Amount, Convert button.
    2. Click of Convert button text calls conversion service.
    3. Conversion service returns converted Target amount based on source amount and currencies.
  * Add-ons
    1. Convert button shows the "Convert source currency to target currency"
    2. When source or target currency is changed the button text is also changed based on currency.
    3. While conversion is running the Target amount is disabled and button shows "Converting..." as text.
    4. Validation that source amount is mandatory. Border turn solid red.


* 2019-05-29 - New Branch for Currency Converter Created.
* 2019-05-28 - Enabled Debug for Unit Test, Local Server and E2E Tests.
