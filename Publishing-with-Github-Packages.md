- In the package.json file of the project you wish to be released as package on GitHub add the following
  "publishConfig": {
    "registry": "https://npm.pkg.github.com/"
  }
- In the pacakge.json file make sure to set name of package in a standard way i.e vendor/package-name, be sure 
  example "name": "@vendor/responsive-foundation",
- Add workflow file to ( .github/workflows/publish-workflow.yml ) your package repository to publish packages to GitHub repository when a release is created, you may refer to https://gist.github.com/thrijith/973421732b1d1cdb303c7729ed3be548 for example
- Some gotchas in publishing, make sure to avoid any private packages in build, as it will fail due to permissions, if a private package is needed we will need to create private SSH key which has access to the private repo and include it in the action ( let me know if this is needed )

## To use

- Add .npmrc file to your repo with following line 
  registry=https://npm.pkg.github.com/vendor ( replace vendor with repo author or org name )
- Add package to dependencies list e.g "@vendor/responsive-foundation": "^4.0.1", run `npm install` and use as required in the repo
  @import "~@vendor/responsive-foundation/css-dev/burf-base";
  @import "~@vendor/responsive-foundation/css-dev/burf-theme";