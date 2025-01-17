## Building
The uofg-styles stylesheet is built using Gulp.js https://gulpjs.com.

To build you will need the gulp-cli tools which can be installed using npm:
```bash 
npm install --global gulp-cli
```

## Publishing to npm

The uofg-styles stylesheet is hosted as a npm package. As a result when changes are made, the package must be republished to npm.

To publish you must do the following:

1. Ensure you have a npm account with organization access to [https://www.npmjs.com/package/@uoguelph/uofg-styles](https://www.npmjs.com/package/@uoguelph/uofg-styles).
2. Update the package version using the command `npm version NEW_VERSION_NUMBER_HERE`. Note the version number must follow the semantic version guidelines outlined [here](https://docs.npmjs.com/about-semantic-versioning) or instead of specifying the version your self use one of the following `major | minor | patch | premajor | preminor | prepatch` (NOTE: `premajor | preminor | prepatch` must be followed with `--preid rc` )
3. Finally, publish the package using the command `npm publish `.

Before publishing a new production version of the package, it is important to publish a beta version of the package first (e.g. `npm version {premajor | preminor | prepatch}`) and test it on [gus](https://github.com/ccswbs/gus) by creating a branch with the url in the following [file](https://github.com/ccswbs/gus/blob/main/gatsby-ssr.js) updated to point to your new version.  Another way is using the Requestly chrome extension (or any request redirect tool) to test locally on any page.
