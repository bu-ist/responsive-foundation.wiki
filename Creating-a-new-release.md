This repo contains multiple active versions. All development should occur in working branches before being merged into the specific version branch. `develop` is reserved for the latest version (as of Feb. 2025, this is v5).

When you're ready to create a new release, follow these instructions. In this example we are using version 5:

#### 1. Create a release branch

- From the `v5` branch, create a new release branch following the pattern `v5/task-description`. An example would be `v5/bugfix-marquee`. Do whatever work it is that you do and when finished, update the new version in `package.json`, run `grunt build`, and add a section in `CHANGELOG.md` describing changes introduced by this release.
- Stage all changes and commit as normal. Remember to update the version in package.json
  - **IN v5 ONLY** - You also need to update the version in the package.json files. Inside each of these folders, run `npm i --package-lock-only` to rebuild the `package-lock.json` files without downloading all the modules.
  - ./package.json: 5 instances
  - ./burf-base/package.json: 1 instance
  - ./burf-customizations/package.json: 2 instances
  - ./burf-theme/package.json: 2 instances
  - ./burf-tools/package.json: 2 instances
- If you are introducing breaking changes, you should create a new version branch from the previous version. IE: Say 5.1.0 removes support for the letter E. Make a new branch named `v5.0` that can be used on existing sites and `v5` will continue to be the latest in the `v5` lineage.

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

#### 5. Create the npm Package (v5+ ONLY)

- Make a new package(s) by doing ???
- Publish the new package(s) Go to [Actions > Publish all packages to npmjs](https://github.com/bu-ist/responsive-foundation/actions/workflows/publish.yml) and run the workflow.
<img width="914" alt="packages" src="https://github.com/user-attachments/assets/0d247b03-b70a-4cf0-a68a-bf7344024e47" />

#### ??
~LATEST VERSION ONLY! Merge `main` into `develop` and push/Pull to update `main` now in Tower. Then, in the left panel under "Branches" checkout the `develop` branch and then click and drag `main` on top of `develop` to merge. Make sure that "Always generate a merge commit" is checked. Push these changes.~ maybe these branches are going away...

#### 6. Update the framework and child starter theme

- The `main` branch of [Responsive Framework](https://github.com/bu-ist/responsive-framework) should always point to the latest stable tag of Foundation.
- Follow the instructions in [the Framework wiki](https://github.com/bu-ist/responsive-framework/wiki/Creating-a-new-release) to create a new Framework release.
- Also be sure to update the [Responsive Child Starter theme](https://github.com/bu-ist/responsive-child-starter) that new themes always start with the latest version of Foundation. (No special release workflow there; just update `package.json` to reference the new tag, run `npm install`, commit and push).

#### 7. Communication

- Paste the release link in Slack (#id-product-updates) with a summary of notes (e.g. https://github.com/bu-ist/responsive-foundation/releases/tag/1.0.1).