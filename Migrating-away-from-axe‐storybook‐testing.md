Since [Storybook v8.5.0][storybook-docs], it has been possible to use the tooling in the project to run accessibility tests in CI. This document explains how to migrate off of `axe-storybook-testing` and use the built-in (and optional) storybook tooling to achieve the same test coverage without this extra dependency. See the [storybook accessibility testing documentation][storybook-a11y] for more information.

**This will be the recommended path forward**. In 2026, this project will be archived and messaging will be added to the project, signaling its deprecation.


----

### Changes to Project (package.json)

* remove `@chanzuckerberg/axe-storybook-testing`
* install `@storybook/addon-a11y`
* install `@storybook/test-runner`

### Changes to Storybook Configuration

* remove any disabling of the a11y addon in main.(ts|js)

```diff
-build: {
-  test: {
-    disabledAddons: ['@storybook/addon-a11y'],
-  },
-},
```

* mark any test failures as an error in parameters in preview.(tsx|jsx)

```diff
+a11y: {
+  test: 'error',
+},
```

### Changes to Github Workflow

* Add in playwright to the job for running the a11y tests

```diff
+ - name: Install Playwright
+   npx playwright install --with-deps
```

* After this, add a job to run tests after building storybook

```diff
+ - name: Serve storybook and run tests
+   run: |
+   npx concurrently -k -s first -n "SB,TEST" -c "magenta,blue" \
+   "npx http-server storybook-static --port 6006 --silent" \
+   "npx wait-on tcp:127.0.0.1:6006 && yarn test-storybook"
```

### Changes to Story Files

* Swap out `axe` config for `a11y` [config][storybook-a11y-config] where possible (example):

```diff
-axe: {
-   skip: true
-}
+a11y: {
+   test: 'off'
+}
````
```diff
-axe: {
-    disabledRules: ['color-contrast']
-}
+a11y: {
+  config: {
+    rules: [
+      {
+        id: 'color-contrast',
+        enabled: false,
+      },
+    ],
+  },
+}
```
----

After these changes, you should be up and running with storybook's a11y tooling!

[storybook-docs]: https://github.com/storybookjs/storybook/releases/tag/v8.5.0
[storybook-a11y]: https://storybook.js.org/docs/writing-tests/accessibility-testing
[storybook-a11y-config]: https://storybook.js.org/docs/writing-tests/accessibility-testing/#configure