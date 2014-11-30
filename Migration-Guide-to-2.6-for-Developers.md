# Migration Guide to 2.6 for Developers

Symphony 2.6 offers improved publish filtering in the backend, given fields and developers more control and flexibility to show off how their fields can be filtered by Authors, and Developers. Under the hood, classes are now autoloaded, so there is no need for littering `require` statements throughout your code any longer. We're now installable via [Composer](https://getcomposer.org/) as well, if that's your jam.

## PHP

### Autoloading

A simple classmap autoloader is now in use for pulling in core dependencies. If Symphony is installed with Composer, the Composer autoloader will be used in place of the default autoloader. For developers, nothing should change, but please ensure you are referencing classes in a case sensitive manner.

### Publish Filtering

Publish Filtering has been enhanced to allow multiple filters and to expose more complex filters than just `is` or `contains`. For Field Extension developers there are a few new functions that are available to you:

- `Field::canPublishFilter`
- `Field::fetchSuggestionTypes`
- `Field::fetchFilterableOperators`
- `Field::displayFilteringOptions`

#### `Field::canPublishFilter`

This function is a simple boolean return that specifies if your Field should be able to filtered by Authors in the Publish index. It defaults to the value of `Field::canFilter()`, which is `false`.

#### `Field::fetchSuggestionTypes`

This function enables the Publish Filtering interface to know what values can be used as 'suggestions' for Authors. There are five possible values, and you may specify none or all of them:

- `entry` for searching entries in the current section
- `association` for searching entries in associated sections
- `static` for searching static values
- `parameters` for searching in parameters
- `date` for searching in a calendar (note if this is used all other's will be ignored)

#### `Field::fetchFilterableOperators`

This function defines how your field can be filtered, and by default it will inherit `is`, `contains` and `does not contain` filters from the Field base class. It should return an associative array of filters, where each filter contains:

```php
    array(
        'title' => 'contains',
        'filter' => 'regexp: ',
        'help' => __('Find values that match the given <a href="%s">MySQL regular expressions</a>.', array(
            'http://dev.mysql.com/doc/mysql/en/Regexp.html'
        ))
    )
```

Be nice to fellow developers! The information you add in here will appear on the Datasource Editor as some in situ documentation. Each filter will be exposed by the `title`, and as it is selected, the `filter` will be inserted into the input field and the accompanying `help` shown below.

#### `Field::displayFilteringOptions`

If you want to override the above functionality in the Datasource Editor, you can use this function. The core uses this for the Checkbox field to just expose `Yes` and `No` options.

### Date Field

The date field has two new settings, allowing you to ignore times, or to show a calendar by default. Authors will love this!

### Caching

A new interface is available, `iNamespacedCache` which is available for Cache providers to extend. The core's default Database cache provider now uses this interface, which allows you to give common data a `$namespace` so that you can retrieve or delete multiple items at once.

### semver

All previous deprecations have been updated from their previous removal version to Symphony 3.0.0. This has been done to ensure we stick to semantic versioning, which states things won't break between minor or patch releases. It is highly recommended that as developers, you review deprecations regularly to ensure your code is compliant.

## The Future

The next version of Symphony is likely to be 3.0.0. While it's details are still being fleshed out, it is likely that PHP 5.3 support will dropped to enable the use of Traits and updated Session functionality. At present we are suppressing `E_DEPRECATED` and `E_STRICT` errors. This will also be removed.

We have also bumped our recommendation for MySQL to use 5.5+. Presently we are not using any newer features, but this gives us flexibility moving forward.

## Added
This functionality was added in Symphony 2.6 and is available for anyone to use:

### Delegates

- `AdminPagePreBuild` added just before the Administration Page is built.

### Functions

- `Field::canPublishFilter`
- `Field::fetchSuggestionTypes`
- `Field::fetchFilterableOperators`
- `Field::displayFilteringOptions`
- `Widget::Calendar`

### Properties

- `AdministrationPage->Breadcrumbs` is now available to match all other `XMLElement` wrappers.

## Removed
No functionality has been removed in Symphony 2.6.0

## Deprecated
This functionality is newly deprecated and new extensions should avoid:

### Classes

- `AjaxPage` is deprecated and due for removal in Symphony 3.0. Use `TextPage`, `XMlPage` or `JSONpage` instead.

### Constants
Many globals have been duplicated rightly as class constants. All previous globals have been deprecated in favour of the class constants.

- `ResourceManager::RESOURCE_TYPE_DS` and `ResourceManager::RESOURCE_TYPE_EVENT`
- `Profiler:: PROFILE_RUNNING_TOTAL` and `Profiler::PROFILE_LAP`
- `General::CDATA_BEGIN` and `General::CDATA_END`
- `Entry::__ENTRY_FIELD_ERROR__`, `Entry::__ENTRY_OK__` and `Entry::__ENTRY_FIELD_ERROR__`
- `Extension::EXTENSION_NOT_INSTALLED`, `Extension::EXTENSION_REQUIRES_UPDATE`, `Extension::EXTENSION_DISABLED`, `Extension::EXTENSION_NOT_COMPATIBLE` and `Extension::EXTENSION_ENABLED`
