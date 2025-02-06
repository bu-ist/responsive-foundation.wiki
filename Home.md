Responsive Foundation has several versions currently in use and requiring maintenance across various themes and Responsive Framework versions. In general new features are only being added to the most recent major release. Bug fixes may necessitate a new minor release of older branches.

See https://bu-ist.github.io/responsive-foundation/ for more on each version.

## 6
- In Development. For use with block-enabled themes.

## 5.0.1
This version of Foundation had structural changes and includes NPM packages that are imported instead of directly importing the git repo as in older releases. This version of Foundation is used in: 
- [Responsive Child Starter 3x](https://github.com/bu-ist/responsive-child-starter-3x/blob/develop/package.json#L26) used as a template for starting custom child themes of Responsive Framework 3x.
  - Add `"@bostonuniversity/burf-customizations": "^5.0.1",` to your package.json
- [Used by...](https://github.com/search?q=org%3Abu-ist+%40bostonuniversity%2Fburf-customizations&type=code)


## 4.0.2
This version of Foundation is used in: 
- [Responsive Child Starter (2x)](https://github.com/bu-ist/responsive-child-starter/blob/develop/package.json#L47) used as a template for starting custom child themes of Responsive Framework 2x.
  - Add `"responsive-foundation": "git+ssh://git@github.com:bu-ist/responsive-foundation#v4",` to your package.json
- [Used by...](https://github.com/search?q=org%3Abu-ist+bu-ist%2Fresponsive-foundation%234.&type=code)


## 3.2.5
This version of Foundation is used in:
- Responsive Framework 2x (parent theme) see: https://github.com/bu-ist/responsive-framework/blob/develop/package.json#L80
- Responsive Framework 3x (parent theme) see: https://github.com/bu-ist/responsive-framework-3x/blob/develop/package.json#L81
  - Add `"responsive-foundation": "git+ssh://git@github.com:bu-ist/responsive-foundation#v3",` to your package.json
- [Used by...](https://github.com/search?q=org%3Abu-ist+bu-ist%2Fresponsive-foundation%233.&type=code)

## 2.1.12
- Deprecated
- [Not in use](https://github.com/search?q=org%3Abu-ist+bu-ist%2Fresponsive-foundation%232.&type=code)

## 1.x
- Deprecated
- [Used by...](https://github.com/search?q=org%3Abu-ist+bu-ist%2Fresponsive-foundation%231.&type=code)

## 0.x
- Deprecated
- [Not in use](https://github.com/search?q=org%3Abu-ist+bu-ist%2Fresponsive-foundation%230.&type=code)

**Note:** remember that Responsive Foundation is pulled into each of these projects via a package, and then SASS imports are used to pull in partials to the theme stylesheet to compile the CSS. We intentionally do not rely on inheritance in the browser. In other words an update to Responsive Foundation does not automatically show up on all sites using the Responsive Framework. Those themes must be updated individually by updating their package.json file to specify a newer version of Foundation, following any upgrade notes/changes and recompiling that theme's SASS into CSS. 