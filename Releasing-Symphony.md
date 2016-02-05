# How to create a new Symphony release

These steps outline creating a new Symphony release for the public to consume. This process assumes the release should be on it's own branch, eg `2.6.x` and no further issues are to be added before releasing the code.

## Tagging a new release

1. Create a new migration for the new version, eg. `2.6.x` which should implement `getVersion` and `getReleaseNotes` methods
2. Update the version constant in the project:
  - `package.json`
  - `composer.json`
  - `.htaccess` (optional)
  - `install/index.php`
  - `install/includes/htaccess.txt` (minor only)
  - `LICENCE` (minor only)
  - `symphony/assets/js/src/symphony.js` (minor only)
3. Update the `README.md` file, replacing the version constant and updating any metadata as required
4. [Run grunt to build the assets](https://github.com/symphonycms/symphony-2/wiki/Building-Symphony%27s-Assets)
5. Create a commit, usually `Release 2.6.x` and push to the corresponding branch. Testing at this point is recommended!
6. Checkout the `master` branch and merge in the `2.6.x`
7. Create an associated tag for the release, eg. `2.6.x`

### The `bundle`

The `bundle` branch holds the latest Symphony release with the default extension set. It's packaged into a zip and made available to download via the official website.

1. Checkout the `bundle` branch, and merge in `master`, ensure the extensions are not removed!
2. Check that all extensions are updated to their latest version

## Create the package

The package can be built following this [article](https://github.com/symphonycms/symphony-2/wiki/Building-Symphony). Test the package after this step, you should be able to get a full ensemble up and running :)

## Create the documentation

This [wiki article](https://github.com/symphonycms/symphony-2/wiki/Creating-API-Documentation) describes how to create the documentation that can be uploaded to the Symphony server via FTP.

## Finalise the release

1. Create the release on [Symphony](http://getsymphony.com) via the backend
2. Upload the newly created package
3. Peruse the backload and update the 'New Features', 'Bug Fixes', 'Other' and 'Contributors' fields appropriately. This is important as it forms the [Release Notes](http://www.getsymphony.com/download/releases/version/2.6.3/)

## Housekeeping

- Create a Release on Github, copy across any highlights and attach the package.
- Close any relevant issues and milestones on Github
- Rebase `integration` onto `master` and _force push_ back to `integration` (this step might need refining, but it keeps history clean..)
