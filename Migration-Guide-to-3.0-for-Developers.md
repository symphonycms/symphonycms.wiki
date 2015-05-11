# Migration Guide to 3.0 for Developers

Symphony 3.0 is a major update

## PHP

### Cookies, Sessions and Flash

The Session and Cookie classes has been totally overhauled in Symphony 3.0 and may introduce a breaking change for your extension or application. Read more in the dedicated [[Cookie and Session]] docs (todo, push to Symphony website)

### PDO support

The underlying database abstraction now sits upon PDO instead of directly using the MySQL classes

## Added
This functionality was added in Symphony 3.0 and is available for anyone to use:

### Delegates


### Functions

### Properties

## Removed

### Classes

- `AjaxPage` has been removed, use `TextPage`, `XMlPage` or `JSONpage` instead.

### Constants

## Deprecated
This functionality is newly deprecated and new extensions should avoid