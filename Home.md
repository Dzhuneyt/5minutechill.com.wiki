Use the following command while writing or debugging tests:

`npm run test`

It opens a Chrome instance, allowing you to visually navigate the tests, put breakpoints, console.log-s and everything else that's needed during development.

In CI environments, use the CLI version of the command:

`npm run test:cli`

This one doesn't start a Chrome instance. Instead, all tests are run in-memory. The test output is displayed directly inside the terminal.