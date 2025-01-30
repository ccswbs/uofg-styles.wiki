## Building the Stylesheet

The `uofg-styles` stylesheet is built using [Gulp.js](https://gulpjs.com).

### Prerequisites

To build the stylesheet, you will need the Gulp CLI, which can be installed globally using npm:

```bash 
npm install --global gulp-cli
```

### Building

The final built version of the stylesheet will be output in the ```dist``` folder.

To make a production ready version of the stylesheet, run the following command:
```bash
npm run build
```

For development, run the following command:

```bash
npm run dev
```

This will cause changes in the main stylesheet file to cause rebuilds automatically.


---

## Publishing to npm

### Steps to Publish

1.  **Ensure npm Access**  
    Make sure you have an npm account with access to the organization hosting the package: [@uoguelph/uofg-styles](https://www.npmjs.com/package/@uoguelph/uofg-styles).
2.  **Update Version**  
    Increment the version number according to [semantic versioning](https://docs.npmjs.com/about-semantic-versioning). To do this, run the [npm version command](https://docs.npmjs.com/cli/v8/commands/npm-version):

    ```bash
    npm version NEW_VERSION_NUMBER_HERE
    ```

    You can also use predefined version increments like `major`, `minor`, `patch`, or pre-release versions such as `premajor`, `preminor`, `prepatch`, or `prerelease`. For pre-release versions, specify the `--preid` flag, for example:

    ```bash
    npm version preminor --preid=rc
    ```

3.  **Publish to npm**  
    After updating the version, publish the package:

    ```bash
    npm publish
    ```

    If you are publishing a pre-release version, then make sure to specify the `--tag` flag, for example:

    ```bash
    npm publish --tag rc
    ```

---

### Important Considerations

- **Test Before Production**  
  Always publish a beta version (using `premajor`, `preminor`, `prepatch`, or `prerelease`) before publishing a stable release. Test the beta version on [gus](https://github.com/ccswbs/gus) by creating a new branch and updating the `gatsby-ssr.js` file to point to your beta version. Alternatively, you can use tools like the [Requestly](https://www.requestly.in/) Chrome extension to test locally.

- **Don't Overwrite Production Version**  
  When publishing a pre-release version, ensure the `--preid` flag is used to avoid overwriting the current production version. For example, if the current version is `1.0.0` and you want to create a pre-release version of `1.1.0`, run:

  ```bash
  npm version preminor --preid=rc
  ```

  The preid doesn't nessessarily need to be `rc` but it must NOT be left blank. Other fitting preids are `alpha` or `beta`

- **Verify Version**  
  Double-check the `package.json` file to ensure the correct version number is set before publishing.

- **Make sure all changes are pushed**
  
  Double check that any changes you've made are committed in git, and those commits are pushed to GitHub.

- **Publishing a Test Version**

  When publishing, make sure to include `--tag YOUR_PREID`. This will ensure that your pre-release version doesn't get tagged as the latest release. For example, if I created my package version with `--preid=rc`, then I would publish using the command

  ```bash
  npm publish --tag rc
  ```
