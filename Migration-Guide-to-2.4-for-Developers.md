# Migration Guide to 2.4 for Developers

The Symphony 2.4 release is coming, and being a major release there is going to be some changes that extension developers need to be aware of. This guide is designed to provide information to extension developers so that they can future proof their extensions **now**, or otherwise be aware of the coming changes.

## Preparing for 2.4

### We're moving to XML

#### Sections

Sections are being pulled out of the database and will stored on the filesystem as XML. These means that any extensions that are directly querying the database to add new field settings, (`tbl_fields` or `tbl_fields_{field_handle}`) need to stop and start using the [`FieldManager::saveSettings`](http://getsymphony.com/learn/api/2.3.1/toolkit/fieldmanager/#saveSettings) method which abstracts this for you.

#### Pages

Pages are also going to be pulled from the database out into flat XML files. Any extensions that are directly querying `tbl_pages` or `tbl_page_types`. You should be using the [`PageManager`](http://getsymphony.com/learn/api/2.3.1/toolkit/pagemanager/), which abstracts this. If there is something that the `PageManager` cannot do, please raise it on the issue tracker.

#### Configuration

The `config.php` file will no longer be PHP, but instead be an XML file. No API changes are anticipated for this change, but it's just an FYI for developers who may be doing something funky with this file.


***


### Check the deprecated functions

Are you using deprecated functions, classes or variables in your current extension? You can always check the [API](http://getsymphony.com/learn/api/2.3.1/deprecated/) to make sure you are not. Clicking on any of these deprecated features will bring you to Github, where you can read the full comment about why it is deprecated, when it is going to be removed and what the migration path is.

### PHP support

We've dropped support for PHP 5.2 in this release, so the minimum version is PHP 5.3. Keep this in mind, this should open up your extension to [some newer functionality](http://www.php.net/manual/en/migration53.new-features.php)! That said if possible test your extension on PHP5.4 to make sure you aren't using any of the [backward incompatible changes](http://www.php.net/manual/en/migration54.incompatible.php) as this is quickly becoming more and more standard on server setups.

### jQuery support

We're using jQuery 2.0. You might want to check the [jQuery 1.9 upgrade guide](http://jquery.com/upgrade-guide/1.9/) if your extension is making heavy use of jQuery.

### The Admin URL can now be changed

No longer are users forced to have `/symphony` as the admin path. If you extension is relying on this being the path (say for loading assets via JS or something), then we recommend you migrate to using `SYMPHONY_URL` and `APPLICATION_URL`.

- `SYMPHONY_URL` returns the `URL` + /symphony. This should be used whenever the a developer wants to link to the Symphony root
- `APPLICATION_URL` returns the folder name for Symphony as an application (so the filesystem)

## Removed
This is a list of functionality that has been removed and is no longer available in Symphony 2.4.

### Javascript
- `Symphony.Message` has been removed, including it's methods `postMessage` and `clearMessage`. Use the `symphonyNotify` plugin instead.

### Properties

- `Field->_fields` has been renamed to `Field->_settings` for clarity

### Constants

- `DS_FILTER_AND` and `DS_FILTER_OR` have been removed. Use `Datasource::FILTER_AND` and `Datasource::FILTER_OR` instead
- `LANGUAGE_ENABLED` and `LANGUAGE_DISABLED` have been removed, they were unused

### Functions

- `contentBlueprintsPages::typeUsed` has been removed, use `PageManager::hasPageTypeBeenUsed`
- `mysql_date_diff` has been removed as Symphony 2.4 supports PHP5.4 only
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

### Delegates

- `ExtensionsAddToNavigation` has been removed. Extensions can provide navigation items through `Extension->fetchNavigation` instead

## Deprecated
This functionality is all deprecated and due to be removed in Symphony 2.5.

### Properties

- `Entry->creationDate` has been deprecated since Symphony 2.3.1, use `$entry->get('creation_date')` instead.

### Functions

- `Symphony->customError` has been deprecated since Symphony 2.3.2, use `Symphony->throwCustomError` instead.
- `Datasource->grab` has been deprecated since Symphony 2.3.1, use `Datasource->execute()` instead.


### Delegate

- `InitaliseAdminPageHead` will be removed. It was a typo, so the correct delegate `InitialiseAdminPageHead` is available