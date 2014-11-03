The Symphony 2.4 release is coming, and being a major release there is going to be some changes that extension developers need to be aware of. This guide is designed to provide information to extension developers so that they can future proof their extensions **now**, or otherwise be aware of the coming changes.

## Preparing for 2.4

### PHP support

We've dropped support for PHP 5.2 in this release, so the minimum version is PHP 5.3. Keep this in mind, this should open up your extension to [some newer functionality](http://www.php.net/manual/en/migration53.new-features.php)! That said if possible test your extension on PHP5.4/5.5 to make sure you aren't using any of the [backward incompatible changes](http://www.php.net/manual/en/migration54.incompatible.php) as this is quickly becoming more and more standard on server setups.

### Security

Symphony 2.4 includes some changes regarding security. By default we now have XSRF added into the core and enabled by default for the backend and the frontend. Tokens will automatically be added to all forms on the frontend that use POST. You do not need to add this yourself.  Please note that if you are posting data to Symphony and are not using XSRF tokens, the request will fail with an exception (in the backend), or an error message attached to your event.

If you would like to disable XSRF support, set `enable_xsrf` in your configuration file to `no`.

In addition, if an `Access-Control-Allow-Origin` or `X-Frame-Options` header has not been set on the frontend or backend, Symphony will automatically set this for you.

### jQuery support

We're using jQuery 2.1.1. You might want to check the [jQuery 1.9 upgrade guide](http://jquery.com/upgrade-guide/1.9/) if your extension is making heavy use of jQuery.

### Check the deprecated functions

Are you using deprecated functions, classes or variables in your current extension? You can always check the [API](http://getsymphony.com/learn/api/2.3.6/deprecated/) to make sure you are not. Clicking on any of these deprecated features will bring you to Github, where you can read the full comment about why it is deprecated, when it is going to be removed and what the migration path is.

### The Admin URL can now be changed

No longer are users forced to have `/symphony` as the admin path. If you extension is relying on this being the path (say for loading assets via JS or something), then we recommend you migrate to using `SYMPHONY_URL` and `APPLICATION_URL`.

- `SYMPHONY_URL` returns the `URL` + /symphony. This should be used whenever the a developer wants to link to the Symphony root
- `APPLICATION_URL` returns the folder name for Symphony as an application (so the filesystem)

### Add your own Cache Driver

Symphony 2.4 allows developers to create their own caching interface, which can be used by extensions (and eventually the core) to cache information in their preferred way. By default, the caching option for Symphony is Database caching, but additional Cache interfaces can be created by extending the [`iCache`](https://github.com/symphonycms/symphony-2/blob/integration/symphony/lib/interface/interface.cache.php) interface.

Extensions can tap into these new cache drivers with a new delegate, `AddCachingOpportunity`, and a new function on the `ExtensionManager`, `Symphony::ExtensionManager->getCacheProvider($key)`. See [APC_Cache](https://github.com/symphonists/apc_cache) and [`Remote Datasource`](https://github.com/symphonycms/remote_datasource/tree/integration) for an example

### Event messages

By popular demand, events now include a unique ID for the message, allowing developers to accurately detect the errors that events return and respond accordingly:

```xml
<new-event result="error">
    <message message-id="102">Entry encountered errors when saving.</message>
    <title label="Title" type="missing" message-id="301" message="‘Title’ is a required field." />
    <post-values />
</new-event>
```

```php
Class EventMessages {

	const UNKNOWN_ERROR = 0;

	const ENTRY_CREATED_SUCCESS = 100;
	const ENTRY_EDITED_SUCCESS = 101;
	const ENTRY_ERRORS = 102;
	const ENTRY_MISSING = 103;

	const SECTION_MISSING = 200;

	const FIELD_MISSING = 301;
	const FIELD_INVALID = 302;

    const FILTER_INVALID = 400;

    const SECURITY_XSRF = 500;
}
```

### User Interface updates

There has been a number of updates how the UI is built and managed. These changes have been detailed in [[Symphony-2.4 User Interface Updates]].

## Removed
This is a list of functionality that has been removed and is no longer available in Symphony 2.4.

### Properties

- `Field->_fields` has been renamed to `Field->_settings` for clarity

### Constants

- `DS_FILTER_AND` and `DS_FILTER_OR` have been removed. Use `Datasource::FILTER_AND` and `Datasource::FILTER_OR` instead
- `LANGUAGE_ENABLED` and `LANGUAGE_DISABLED` have been removed, they were unused

### Functions

- `contentBlueprintsPages::typeUsed` has been removed, use `PageManager::hasPageTypeBeenUsed`
- `mysql_date_diff` has been removed as Symphony 2.4 supports PHP5.3+
- `Administration::instance()->saveConfig` has been removed, use `Symphony::Configuration()->write()`
- `AdministrationPage->__fetchAvailablePageTypes()` has been removed, use `PageManager::fetchAvailablePageTypes()`
- `Symphony->resolvePage()` has been removed, use `PageManager::resolvePage()`
- `Symphony->resolvePageTitle()` has been removed, use `PageManager::resolvePageTitle()`
- `Symphony->resolvePagePath()` has been removed, use `PageManager::resolvePagePath()`
- `EmailHelper->getMimeType` has been removed, use `General::getMimeType`
- `Extension->about()` has been removed. Extensions should provide an `extension.meta.xml` file instead. There is a dedicated [`meta.xml` schema](http://symphonyextensions.com/schemas/extension/1.0/), [generator](http://symphonyextensions.com/generate/) and [lint tool](http://symphonyextensions.com/lint/) available to help developers make the switch
- `Field->createSectionAssociation` has been removed, use `SectionManager::createSectionAssociation`
- `Field->removeSectionAssociation` has been removed, use `SectionManager::removeSectionAssociation`
- `FieldManager::fetchTypes` has been removed, use `FieldManager::listAll()`
- `FrontendPage::fetchPageTypes()` has been removed, use `PageManager::fetchPageTypes()`
- `FrontendPage::resolvePageFileLocation()` has been removed, use `PageManager::resolvePageFileLocation()`
- `General::sendEmail` has been removed, use the `Email` class instead
- `Section->fetchFilterableFields` has been removed, it was unused by Symphony
- `Widget::wrapFormElementWithError` has been removed, use `Widget::Error`
- `DateTimeObj::getTimeAgo()` has been removed, use `Widget::Time()->generate()`

### Delegates

- `ExtensionsAddToNavigation` has been removed. Extensions can provide navigation items through `Extension->fetchNavigation` instead
- The `FrontendOutputPreGenerate` delegate now passes the `$xml` parameter as a `XMLElement` object instead of a string. This is a breaking change for anyone who used this delegate in the past and did general string functions on `$xml`. You will now be able to interact with this via the `XMLElement` class.

## Deprecated
This functionality is all deprecated and due to be removed in Symphony 2.5.0.

### Functionality
- The Dynamic XML Datasource has been deprecated from Symphony in favour of the [Remote Datasource](http://symphonyextensions.com/extensions/remote_datasource/) extension. You will no longer be able to create Dynamic XML Datasources from the Symphony Data Source editor. Existing Dynamic XML Datasources can be edited and will continue to function until Symphony 2.7.0.

### Properties

- `Entry->creationDate` has been deprecated since Symphony 2.3.1, use `$entry->get('creation_date')` instead.

### Functions

- `Symphony->customError` has been deprecated since Symphony 2.3.2, use `Symphony->throwCustomError` instead.
- `Datasource->grab` has been deprecated since Symphony 2.3.1, use `Datasource->execute()` instead.

### Delegate

- `InitaliseAdminPageHead` will be removed. It was a typo, so the correct delegate `InitialiseAdminPageHead` is available