This page serves a guide for extension developers who are updating their extensions for Symphony 2.3. It highlights functionality that has been removed, changed or is new to this release. Functionality that has been deprecated is also in this guide for awareness of future development.

See also:

* [Updating Extensions for Symphony 2.3](http://symphonyextensions.com/articles/updating-extensions-for-symphony-23/) on symphonyextensions.com
* [Markup Transition](https://github.com/symphonycms/symphony-2/wiki/Markup-Transition)

## New

- A new manager, `PageManager` provides an interface for the `tbl_pages` and `tbl_page_types`, it is recommended you use the manager instead of querying these tables (as they may not exist in the future)
- A new backend page,`/ajax/handle/?string=Your String`, allows handles to be created that are consistent with Symphony's handle logic remotely. This page is only accessible by logged in Symphony Authors.
- A new backend page, `/ajax/log/?error=An error occurred&url=path/to/your/javascript.js&line=22`, will create Log entries. This is currently being used in conjunction with `window.onerror`, which will write any Javascript errors that occur automatically to the log. Extensions are welcome to utilise this function as well. This page is only accessible by logged in Symphony Authors.
- A new class `JSON` is available. It currently has a single function, `convertToXML` that will convert a JSON string to XML.
- The `Datasource` class now provides a `parseParamURL` function that takes a URL and evaluates any parameters to return a string.
- The `Field` class provides a `buildRegexSQL` function that allows fields to quickly add `regexp:` support to filtering.
- The `FieldManager` class has a number of new functions that consolidate a lot of bespoke SQL queries throughout the system into clean functions, be sure to check them out!
- `FrontendPage` learned a two new functions, `setEnv` which is a setter for the `$_env` property and `Params`, which returns the `$_param` array.
- `AdministrationPage` learned a new function, `getContext`, which returns the `$_context` array.
- The `General` class now has a `deleteDirectory` function that will recursively remove a directory and all files inside these directories.
- The `XSLTProcess` class has a `validate()` function that allows validation of XML files against a given schema.
- Two new delegates, **PostQueryExecution** and **QueryExecutionError**, are fired when queries are run, and when they fail
- An old delegate, `Delete` has been renamed to `EntryPreDelete`. It now also has a matching `EntryPostDelete` delegate as well
- All `Widget` functions now use `General::ensureType` to ensure that all the arguments are of the correct type. You may get a number of exceptions along the lines of `Argument $type is not of type int, given string`. This should be trivial for you to update :)
- It is highly recommended and encourage that extension developers specify their table type and collation if they are creating new tables. Symphony uses `ENGINE=MyISAM DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;` and you should too unless you know what you are doing (RE: `ENGINE`).

## Changed

### _breaking_ `Manager` cleanup 

Symphony has a number of Managers that are used to retrieve information about various objects. In Symphony 2.3, we're happy to say that all Managers are now static, and no longer need to be initialised. 

Where you previously might of had:

    $entryManager = new EntryManager(Symphony::Engine());
    $entries = $entryManager->fetch(1);

This can now be done as:

    $entries = EntryManager::fetch(1);

The same goes for all functions of the `DatasourceManager`, `EntryManager`, `EmailGatewayManager`, `EventManager`, `FieldManager`, `PageManager`, `SectionManager` and `TextFormatterManager`. It is **highly recommended** that you use Managers to access objects as how these objects are stored and handled may change in the future.


### _breaking_ `Field->processRawFieldData()` parameter order change

A new parameter has been added that allows this function to return a meaningful error message. For consistency, at the expense of backwards compatibility, the signature for this function has changed.

Symphony 2.2:

    public function processRawFieldData($data, &$status, $simulate=false, $entry_id=null) {

Symphony 2.3:

    public function processRawFieldData($data, &$status, &$message=null, $simulate=false, $entry_id=null) {


### _breaking_  Translations transliterations

Any translations prior to Symphony 2.3 will need to be updated to comply with a new syntax for the transliterations variable. This variable is now an associative array of `straight` and `regexp` keys, `straight` contains simple one for one changes, where `regexp` allows for more complex patterns. The Localisation Manager will be help extension developers with a smooth transition. See the difference; [Symphony 2.2.5](https://github.com/symphonycms/symphony-2/blob/2.2.5/symphony/lib/lang/lang.en.php) and [Symphony 2.3](https://github.com/symphonycms/symphony-2/blob/2.3beta1/symphony/lib/lang/transliterations.php).


### New Installer

There are no longer dedicated `install.php` or `update.php` pages. All installer related logic, templates and updates are maintained within a single `/install` folder. Visiting `YOUR_SITE/install/` will automatically detect whether your site needs installing or updating.


### Other

- `AdministrationPage->Alert` will now return an `array` of `Alerts` instead of the `Alert` class (or `null`).
- `AdministrationPage->appendFooter` is now known as `AdministrationPage->appendUserLinks`. It no longer provides a delegate.
- `ExtensionManager->fetchStatus` now expects an array containing `handle` and `version` keys. This function now also returns an array of statuses.
- The sort order for Sections is now stored in the config file, not in the database. This means that `$section->get('entry_order')` will now return `null`. A example sorting block will look like:

	`'sorting' => array(
	    'section_alpha_sortby' => 'id',
	    'section_alpha_order' => 'desc',
	),`

## Removed

Some developers will be familiar with `$this->_Parent` and hopefully more are familiar with `Symphony::Engine()` because in Symphony 2.3 `$this->_Parent` no longer exists.

### Properties

- `Administration` and `Frontend` classes no longer have `$this->Database`, `$this->Configuration` or `$this->ExtensionManager` properties, these can all be accessed via `Symphony::Database()`, `Symphony::Configuration()` or `Symphony::ExtensionManager()`. 
- `Symphony`'s `$Configuration`, `$Database`, `$ExtensionManager`, `$Log` and `$Profiler` properties are now all private, two new accessors have been created, `Symphony::Log()` and `Symphony::Profiler()` to allow access to the latter two.
- The `AdministrationPage` and `FrontendPage` classes no longer require the `$parent` be passed and consequently no longer have the `$this->_Parent` property. Additionally the `FrontendPage` class no longer has `$this->ExtensionManager`, `$this->DatasourceManager` or `$this->EventManager` properties
- The `Cacheable` class `Database` property is now private.
- The `Datasource` and `Event` classes no longer have `$this->_Parent`. At the moment the first parameter passed when creating a new `Datasource` or `Event` is ignored.
- The `EntryManager` class no longer have `$this->_Parent`, `$this->FieldManager`, `$this->TextFormatterManager` or `$this->SectionManager` properties.
- The `Entry` class no longer have `$this->_engine` or `$this->_Parent`, use `Symphony::Engine()` instead, (it also no longer requires a parameter to initialise).
- The `Field` class no longer have `$this->_Parent`, `$this->_engine` or `$this->Database` properties.
- The `Manager` class has been removed. File based managers now inherit from a `FileResource` interface.
- The `Section` class no longer have `$this->_Parent`, or `$this->_fieldManager` properties.
- The `SectionManager` and `TextFormatter` classes no longer have `$this->_Parent`, nor require a parameter to initialise.
- The `$context` passed to any delegate callback no longer includes a `parent` key. Where you might of used `$page = $context['parent']->Page;` in the past, you now will use `$page = Administration::instance()->Page;`.
- Various classes used to provide a `CRLF` constant, this has now been removed in favour of using the PHP constant `PHP_EOL`.

### Functions

- The `AdministrationPage` class no longer has the `wrapFormElementWithError` function, use `Widget::wrapFormElementWithError` instead.
- The `Author` class no longer contains the `loadAuthorFromUsername`, `loadAuthor` and `verifyToken` functions.
- `General` class no longer contains `filemtimeSort`, `fileSort` or `fileSortR` functions. These were unused by Symphony and were ironically quite specific.
- The `fieldDate` class no longer contains the `buildSimpleFilterSQL` function.
- The `MySQL` class no longer has the `getLastError` function, this information is already available when an error occurs in the thrown `DatabaseException` via `getDatabaseErrorCode`, `getDatabaseErrorMessage` and `getQuery`.

### Delegates

- `AddElementToFooter` has been removed given there is no longer a Footer in the backend.
- `Delete` has been renamed to `EntryPreDelete`.

## Deprecated

- **`Extension->about()`** is deprecated in favour of `extension.meta.xml` files. For more information read the [related issue](https://github.com/symphonycms/symphony-2/issues/767). There is a dedicated [`meta.xml` schema](http://symphonyextensions.com/schemas/extension/1.0/), [generator](http://symphonyextensions.com/generate/) and [lint tool](http://symphonyextensions.com/lint/) available to help developers make the switch.
- `Administration::instance()->saveConfig()` will be removed in Symphony 2.4, use `Symphony::Configuration()->write()` instead.
- `AdministrationPage->__fetchAvailablePageTypes()` will be removed in Symphony 2.4, use `PageManager::fetchAvailablePageTypes()` instead.
- `contentBlueprintsPages::typeUsed()` will be removed in Symphony 2.4, use `PageManager::hasPageTypeBeenUsed()` instead.
- `FrontendPage::fetchPageTypes()` will be removed in Symphony 2.4, use `PageManager::fetchPageTypes()` instead.
- `FrontendPage::resolvePageFileLocation()` will be removed in Symphony 2.4, use `PageManager::resolvePageFileLocation()` instead.
- `Symphony->resolvePage()` will be removed in Symphony 2.4, use `PageManager::resolvePage()` instead.
- `Symphony->resolvePageTitle()` will be removed in Symphony 2.4, use `PageManager::resolvePageTitle()` instead.
- `Symphony->resolvePagePath()` will be removed in Symphony 2.4, use `PageManager::resolvePagePath()` instead.