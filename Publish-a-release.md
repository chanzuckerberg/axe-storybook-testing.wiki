1. Make sure everything is green [on CI](https://github.com/chanzuckerberg/axe-storybook-testing/actions)
2. Update the [version number in the package.json](https://github.com/chanzuckerberg/axe-storybook-testing/blob/main/package.json#L3), following [semver](https://semver.org/)
3. Create a commit (with the updated version number) directly on the main branch, with the version number as the commit message. This should be preceded by `v`. For example, for version 6.6.6, the commit message should be `v6.6.6`
4. Push this commit
5. Go to the [releases page](https://github.com/chanzuckerberg/axe-storybook-testing/releases) and draft a new release (or go to an existing draft, if present)
6. Enter the version (i.e. v6.6.6) into the "tag version" and "release title" fields
7. Enter sections for Breaking, Features, Bugfixes, and Maintenance into "describe this release", with descriptions of relevant changes. For example

   ```markdown
   ### Breaking
   - Breaking feature 1
   - Breaking feature 2

   ### Features
   - A new feature

   ### Bugfixes
   - Some bug fix

   ### Maintenance
   - Updated some dependencies
   - Updated some config
   ```
8. Click "publish release". This will create a tag for the version
9. From your terminal, run `git pull` to pull down the tag
10. Run `npm publish --dry-run` to see what files will be published
11. If everything looks good, run `npm publish` (you may have to do some npm setup for this to work)