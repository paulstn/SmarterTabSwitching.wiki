Simply clone or fork the repo to get a copy. If developing with intent to push changes, please develop on a non-main branch.

See [Installing as an Extension](https://github.com/paulstn/SmarterTabSwitching/wiki/Installing-as-an-Extension) for live tests. For running the automated test suite, do the following:

1. Install Node.js (can be installed from their website here: https://nodejs.org/en/download/)
> When trying `node --version`, make sure you're on `v18.14.2`.
2. Install Dependencies: run the following in a terminal prompt:
> `npm install`
3. Run the tests: run the following in a terminal prompt in the root directory of the repository:
- If you want to run every test:
> `npm test`
- If you want to run a specific test (test.js for example):
> `node test/test.js`


To add tests, use the Node.js testing suite and Puppeteer API to write tests (See [Resources](https://github.com/paulstn/SmarterTabSwitching/wiki/Various-Resources) section for API links). We generally have one "test" per file, with subtests inheriting the same before and after action to install the extension. Some example code is laid out below:
```
test("Top level extension test", async (t) => {
    // declare a browser and service worker to be reused each test
    var browser;
    var service_worker;
    t.beforeEach(async (t) => {
        // initializes a new browser instance with the extension and grabs the extension service worker
        [browser, service_worker] = await initializeExtension();
    });
    t.afterEach(async (t) => {
        // closes browser
        await browser.close();
    });

    // each individual test looks like the following
    await t.test("Test 1 name", async (t) => {
        // insert test code here, using browser and service_worker
        // to run code on the background script, use the service_worker.execute() function
    });
});
```

