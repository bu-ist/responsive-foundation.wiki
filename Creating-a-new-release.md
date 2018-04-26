All development should occur in the `develop` branch. When you're ready to create a new release, follow these instructions starting from the `develop` branch.

#### 1. Create a release branch
From the `develop` branch, create a new release branch labeled `release/VERSIONNUMBERHERE`. An example would be `release/2.0.0`. Add the new version to `package.json`, run `grunt version`, and add a section in `CHANGELOG.md` describing changes introduced by this release.

The following files should show changes:
* CHANGELOG.md
* bower.json
* package.json

Stage all changes and commit using "Version bump to x.x.x" as the commit message.

#### 2. Merge your release branch into `master`
In the left panel under "Branches" checkout the `master` branch and then click and drag your release branch on top of `master` to merge. Make sure that "Always generate a merge commit" is checked.

#### 3. Tag the new release
In the left panel under "Branches" right-click on the `master` branch and select "Create new tag from "master"...". Enter the tag number and a simple message ("Release x.x.x.").

#### 4. Push to Github and edit the release page
Push the `master` branch to Github and curate the resulting entry in the releases page (https://github.com/bu-ist/responsive-foundation/releases/). When pushing, make sure that "Push All Tags" is checked under "Options".

#### 5. Merge `master` into `develop` and push
In the left panel under "Branches" checkout the `develop` branch and then click and drag `master` on top of `develop` to merge. Make sure that "Always generate a merge commit" is checked. Push these changes.

#### 6. Update the framework and child starter theme
The `master` branch of [Responsive Framework](https://github.com/bu-ist/responsive-framework) should always point to the latest stable tag of Foundation.

Follow the instructions in [the Framework wiki](https://github.com/bu-ist/responsive-framework/wiki/Creating-a-new-release) to create a new Framework release.

Also be sure to update the [Responsive Child Starter theme](https://github.com/bu-ist/responsive-child-starter) that new themes always start with the latest version of Foundation. (No special release workflow there; just update `bower.json` to reference the new tag, run `bower update`, commit and push).

#### 7. Communication
Paste the release link in Slack (#cms) using @channel (e.g. https://github.com/bu-ist/responsive-foundation/releases/tag/1.0.1).