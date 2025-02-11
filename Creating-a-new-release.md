This repo contains multiple active versions. All development should occur in working branches before being merged into the specific version branch. `develop` is reserved for the latest version (as of Feb. 2025, this is v5).

When you're ready to create a new release, follow these instructions. In this example we are using version 5:

#### 1. Create a release branch

- From the `v5` branch, create a new release branch following the pattern `v5/task-description`. An example would be `v5/bugfix-marquee`.
- Do whatever work it is that you do.
- Update the new version in `package.json`. **IN v5 ONLY** you also need to update the version in the package.json files inside each of the package folders:
  - ./package.json: 5 instances
  - ./burf-base/package.json: 1 instance
  - ./burf-customizations/package.json: 2 instances
  - ./burf-theme/package.json: 2 instances
  - ./burf-tools/package.json: 2 instances
- Run `grunt build`
- Add a section in `CHANGELOG.md` describing changes introduced by this release.
- Stage all changes and commit as normal.
- _NOTE: If you are introducing breaking changes, you should create a new version branch from the previous version. IE: Say 5.1.0 removes support for the letter E. Make a new branch named `v5.0` that can be used on existing sites and `v5` will continue to be the latest in the `v5` lineage._

#### 2. Push your release branch and open a pull request to `v5` to merge

- You'll need to do a code review before closing the pull request and finalizing the release. Once you do, merge and delete your working branch.
- If you are working on the latest version, you must do a second PR into `develop`. IE: `develop` and `v<latest>` should always be identical.

#### 3. Create the tag

- In tower, make sure your local `v5` branch is up to date.
- Then right click it and select _create new tag from v5_.
- Set the name to the current version.
- Push to remote.

#### 4. Create the release

- Head to the releases page (https://github.com/bu-ist/responsive-foundation/releases/).
- Draft a new release, and select your release number.
- Describe the release and add items from CHANGELOG.md in the description.

#### 5. Publish npm Package (v5+ ONLY)

- As soon as you create a new release, the [`Publish all packages to npmjs`](https://github.com/bu-ist/responsive-foundation/actions/workflows/publish.yml) action will run. It will use the code from that release.

#### 6. Update the framework and child starter themes

- v3
  - [Responsive Framework 2](https://github.com/bu-ist/responsive-framework)
- v4
  - [Responsive Child Starter 2x](https://github.com/bu-ist/responsive-child-starter)
  - [Static Starter](https://github.com/bu-ist/r-static-starter)
- v5
  - [Responsive Framework 3](https://github.com/bu-ist/responsive-framework-3x)
  - [Responsive Child Starter 3x](https://github.com/bu-ist/responsive-child-starter-3x)
- v6
  - [Responsive Child Starter 3x block-editor](https://github.com/bu-ist/responsive-child-starter-3x-block-editor)

#### 7. Communication

- Paste the release link in Slack (#id-product-updates) with a summary of notes (e.g. https://github.com/bu-ist/responsive-foundation/releases/tag/1.0.1).