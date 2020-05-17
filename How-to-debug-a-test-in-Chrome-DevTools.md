Assumes test-runner is installed and you are in the project folder.

1. Place a `debugger` statement in your test:

    ```js
    tom.test('Example', async () => {
      debugger
    })
    ```
1. Run `test-runner` using Node.js directly with the [`--inspect-brk`](https://nodejs.org/en/docs/guides/debugging-getting-started/) flag set:

    ```
    $ node --inspect-brk node_modules/.bin/test-runner
    ```

1. Open Google Chrome and navigate to [chrome://inspect/](chrome://inspect/).
1. In the "Remote Target" section, click "Inspect" on the test-runner target.
1. In DevTools, click "run" to start test-runner. Execution will pause at the `debugger` statement.