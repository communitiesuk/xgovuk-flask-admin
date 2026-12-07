## Developing this extension

### Run Locally - Quickstart
1. Install node dependencies
`npm install`
2. Build assets
`npm run build`
3. Install python dependencies
`uv sync`
4. Run the example app and note where it is running
`uv run flask --app example.app run --debug`
5. Navigate to the example site at eg. `http://127.0.0.1:5000/admin`

### Running tests

Tests can be run against multiple Python versions (eg 3.13 and 3.14) using tox. The test suite is split into
unit/integration tests and e2e tests to avoid async loop conflicts with playwright:

```bash
# Run all tests (unit, integration, and e2e) across all Python versions
uv run tox

# Run only unit and integration tests
uv run tox -e py313,py314

# Run only e2e tests
uv run tox -e py313-e2e,py314-e2e

# Run tests for a specific Python version
uv run tox -e py313           # unit + integration only
uv run tox -e py313-e2e       # e2e only
```

### Rebuilding GOV.UK Frontend assets

GOV.UK Flask Admin uses and extends the GOV.UK Frontend CSS and JS in order to add functionality required to display
information and action dense admin pages.

These assets are compiled using Vite; `npm run build`

#### One-off setup

1. Install Node LTS (currently v20)
2. Run `npm install`
3. Run `npm build` to compile GOV.UK Frontend assets and copy them into `xgovuk_flask_admin/static`
4. Commit the newly compiled assets.

### Doing a release

There is a publishing workflow set up through GitHub actions. To do a release:

1. Use `uv version <new version #>` to update the xgovuk-flask-admin's version
2. Create a changelog entry in CHANGELOG.md recording breaking changes, new features, bug fixes, etc
3. Commit and push this change on a branch `release/v<x.y.z>` to GitHub
4. Open a PR
5. Once CI tests are green, create a tag for that commit in git: `git tag v<x.y.z>`
6. Push the tag to GitHub with `git push origin v<x.y.z>`; the publishing workflow will build the distribution and prepare a GitHub release
7. Update the draft release's notes in GitHub with the changelog notes for this version
8. Pair up with another developer
9. Approve the publishing workflow to push the release to PyPi
10. Approve the release PR and merge it
11. Publish the GitHub release note
