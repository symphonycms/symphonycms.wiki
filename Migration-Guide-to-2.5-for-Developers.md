# Migration Guide to 2.5 for Developers

The Symphony 2.5 is the start of [semantic versioning](http://semver.org), so these documents should become easier to consume and make the process of updating extensions or sites more transparent. This guide is designed to provide information to extension developers so that they can future proof their extensions for Symphony 2.5, or otherwise be aware of the coming changes.

### Check the deprecated functions

Are you using deprecated functions, classes or variables in your current extension? You can always check the [API documentation](http://www.getsymphony.com/learn/api/2.4/deprecated/) to make sure you are not. Clicking on any of these deprecated features will bring you to Github, where you can read the full comment about why it is deprecated, when it is going to be removed and what the migration path is. Note that a grace has been given on most of the deprecations for 2.5 as the release has come about sooner than originally planned.

## Removed
This is a list of functionality that has been removed and is no longer available in Symphony 2.5

### Properties

- `Symphony::Engine()->Author` is now accessible via `Symphony::Author()`.
- `Symphony::Engine()->Cookie` is now accessible via `Symphony::Cookie()`.

### Functions

- `Symphony::Engine()->customError` has been removed, use `Symphony::Engine()->throwCustomError` instead