## For Node versions greater than 16 and/or NPM 7+ and Responsive Foundation versions above 5.0

For Responsive Foundation 5.0 the process is a little different because Foundation has been split into multiple NPM packages AND because of changes made to NPM when it was rewritten in version 7 to behave differently. 

First, Responsive Child Starter 3x or a child theme using Foundation 5+ are needed as the parent theme frameworks of Responsi (both 2x and 3x) have not yet been updated to use Foundation 5+. For this example we'll assume you are using Responsive Child Starter 3x repo. 
You'll note in the package.json file that Foundation is imported in a different way than in older versions: 

### Foundation versions 1 to 4:
Responsive Framework 2x imported the entire responsive-foundation repo

![](https://github.com/bu-ist/responsive-foundation/assets/3139096/89569841-efa7-4f69-b5b0-f8795364f344)

___

### Foundation versions 5+:
Responsive Child Starter 3x only imports Foundation 5's `@bostonuniversity/burf-customizations` package.
![](https://github.com/bu-ist/responsive-foundation/assets/3139096/69ea6bfb-3d1b-4ac7-849c-613d0fa27f48)


[Package.json](https://github.com/bu-ist/responsive-child-starter-3x/blob/develop/package.json#L26) in Responsive Child Starter 3x. This package then has it's own dependencies to load the other parts of Foundation into your theme.

BURF Customizations is the package that contains Responsi's styles for plugins like BULP and Profiles, but also due to it's dependencies loads `burf-base` and `burf-theme` which contain the more foundational parts of Responsive Foundation. 


- Responsive Foundation 5+ & Responsive Child Starter 3x or higher were developed against node 12, and later node 16. As of early 2024 the NVMRC file in Responsive Child Starter 3x specifies [node 17](https://github.com/bu-ist/responsive-child-starter-3x/blob/develop/.nvmrc). 


## Yalc 
Yalc serves as a replacement for NPM Link. It creates a local package repository and you can publish packages (such as burf-theme) to it and then in another repo use `yalc link` to link that locally published version instead of the NPM version of that package. This lets you work locally on updates to the package without having to publish every change in order to see it compile into your theme. Linking a package with yalc should not make changes to your package.json file in this repo. 

#### Setup: 
- You will need two terminal windows and a local copy of Responsive Foundation repo with the 6.0 or greater version as well as a theme starter such as Responsive Child Starter 3x.
- In Responsive Foundation create a new branch from develop or off an existing tag @ version 6 or higher (you'll need to use `git` on the command line)
- In Responsive Child Starter 3x create a new branch from the develop branch to work in.
- In both repos use `nvm use` to set node to the version specified in the `.nvmrc` file.
- Run `npm install` in both Responsive Foundation and your theme to install all dependencies. That should install Yalc and other needed tools. 


#### In Responsive Foundation's terminal: 
Run `npx yalc publish` or better use the `npm run yalc:watch` script which will automate the process in Responsive Foundation. See the documentation in Responsive Foundation for more details on the script. What you need to do in Foundation is have yalc publish each npm package you want to work on to the local repository store. So if you are making changes to burf-theme you'll want to ensure that yalc is publishing @bostonuniversity/burf-theme package and doing so every time you make a code change to it. That is where the `watch` script comes in handy as that will watch for changes and automatically publish updates to the package from your local repo files to the yalc local package repository on your machine.


#### In Responsive Child Starter's terminal:
Run `npx yalc link <package-name>`. For example `npx yalc link @bostonuniversity/burf-theme` will link up the burf-tools package to this repo so your local changes in burf-tools within Responsive Foundation will show up here in this repo. The normal `npm start` and `npm run build` commands should see your local changes to burf-tools and use that code. This will let you test out those code changes in this repo. 

### Unlinking packages
1. Disconnect Yalc and unlink by running `npx yalc remove <package-name>` or `npx yalc remove --all` to remove everything. Make sure to do this before merging your code changes in as Yalc should only be used for local development. Once published this repo should use versioned dependencies published to NPM or Github.
2. Run `npm install` again as your linked package may need to be reinstalled.


