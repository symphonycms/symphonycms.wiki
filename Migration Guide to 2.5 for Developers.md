# Migration Guide to 2.5 for Developers

The Symphony 2.5 is the start of [semantic versioning](http://semver.org) and embracing PSR-2. We still have some way to go, but it's a foot in the right direction. This guide is designed to provide information to extension developers so that they can future proof their extensions for Symphony 2.5, or otherwise be aware of the coming changes.

## PHP

### Simplified launcher

The `index.php` file has been significantly reduced, and the actual Symphony launcher can be overridden, by a new delegate, `ModifySymphonyLauncher`. If an extension creates the constant, `SYMPHONY_LAUNCHER`, with a function, that will be called by Symphony instead of the default Symphony launcher.

This is also the first step in the right direction of being able to bootstrap Symphony simply.

### Associations

#### Text Representations

Symphony 2.5 brings better control to field developers with regards to associations and how the data is displayed outside the publish sections. Until now, the only thing a field developer could do was to implement `prepareTableValue` method in the field class. It was not meant that way, but this method got relyed upon in many place in order to display the "text" representation of the field's actual value.

So it has been decided that this part of the public interface of the field should be split in order clearly state responsibilities. Mainly, the goals was:

1. Better control over value formatting: field should be able to provide either a raw or formatted value
1. Better reuse of the code: since responsibilities are split up, developers change better choose what to override and what to keep.
1. Backwards compatibility

It was already possible to get some values out of fields in a nice way through the `Exportable` interface which was introduced in Symphony 2.3. Since it is an interface, it was still a opt-in basis and we felt that the core should at least offer some simple way to get a textual value.

Symphony 2.5 ships with two new methods that split the original `prepareTableValue` implementation into a waterfall.

- [`prepareTextValue`](https://github.com/symphonycms/symphony-2/blob/integration/symphony/lib/toolkit/class.field.php#L1036): Returns a string representation.
- [`prepareReadableValue`](https://github.com/symphonycms/symphony-2/blob/integration/symphony/lib/toolkit/class.field.php#L1005): Calls `prepareTextValue` and formats/truncate the its return value for better readability
- [`prepareTableValue`](https://github.com/symphonycms/symphony-2/blob/integration/symphony/lib/toolkit/class.field.php#L973) Calls `prepareReadableValue` by default

In most cases, the migration to be done is to remove the `prepareTableValue` implementation and use the API at a lower level. The Field class sub-classes should then override the `prepareTextValue` method. The only requirement for this method is to return a complete, valid string representation of the field value, so it is even easier to implement that having to deal with `prepareTableValue`'s `$link` parameter.

But if your field holds complex data, you should not be afraid to play with the waterfalls calls and it will make your field as seamless as possible. A common use case would be a custom `prepareReadableValue` implementation in order to be sure that if the field is the first visible field in the section, the title of the edit publish page will look great.

As for backward compatibility, if the `prepareReadableValue` value returns an empty string, some old calls to `prepareTableValue` are left in the code base. This is a way of easing the pain a bit, but is not 100% backward compatible since it could break in some different ways.

We will do our part to upgrade most of the existing extensions in order to comply with this new API, but feel free to fork and send a PR: it will boost your karma and help lots of people!

#### Visual representations

Symphony 2.5 also introduces the concept of association interface in order to help visualise relationships within the backend. There are two types of association UI:

- **interfaces** visualise and manage existing entries
- **editors** update existing and create new associated entries

Extension developers can provide multiple association interfaces using Symphony providers in their `extension.driver.php`:

```php
private static $provides = array();

public static function registerProviders()
{
    self::$provides = array(
        'association-ui' => array(
            'aui-handle1' => 'Name 1',
            'aui-handle2' => 'Name 2'
        ),
        'association-editor' => array(
            'aui-handle1' => 'Name 1'
        }
    );

    return true;
}

public static function providerOf($type = null)
{
    self::registerProviders();

    if (is_null($type)) {
        return self::$provides;
    }

    if (!isset(self::$provides[$type])) {
        return array();
    }

    return self::$provides[$type];
}
```

Associative fields (select boxes, tags lists, Association Field) will automatically display an option to select these interfaces in the field settings. If you are creating your own associative field, you can use a new helper function to add it to your field settings as well:

```php
 $fieldset = new XMLElement('fieldset');
 $this->appendAssociationInterfaceSelect($fieldset);
 $this->appendShowAssociationCheckbox($fieldset);
 $wrapper->appendChild($fieldset);
```

##### Association Context

To do. 
(Association data in Symphony environment + markup)

##### Naming conventions

To do.
(Association Field, Association UI …)


### Check the deprecated functions

Are you using deprecated functions, classes or variables in your current extension? You can always check the [API documentation](http://www.getsymphony.com/learn/api/2.4/deprecated/) to make sure you are not. Clicking on any of these deprecated features will bring you to Github, where you can read the full comment about why it is deprecated, when it is going to be removed and what the migration path is. Note that a grace has been given on most of the deprecations for 2.5 as the release has come about sooner than originally planned.

## User Interface

Some of the jQuery plugins shipped with 2.5 have been optimized for large sections (+100 fields) and also features and brand new jquery plugin: the affix plugin.

The optimization also brings new public events on the collapsible plugin:

- `updatesize.collapsible` which will invalidate the cached values for the height of the DOM elements.
- `setsize.collapsible` which will set the min and max height CSS properties based on the cached values.

If you develop a field that uses the `collapsible` plugin, feel free to trigger those events.

The new plugin, `affix` will make a element "sticky" on the page, in order to "follow" the scroll. This plugin is used in the section editor in order to make the Expand/Collapse button always visible.

A normal usage of the affix plugin is to call it on the element(s) you want to make sticky.

```js
$('#my-sticky-thing').symphonyAffix();
```

By default, the elements will be restricted by the size of its immediate parent element. You can change this to any other element on the page by passing a container option which can be a string or a jQuery object.

```js
$('#my-sticky-thing').symphonyAffix({
    container: 'body'
});
```

## Other changes

### Author & Textarea field
The Author and Textarea field used to be outputted in the XML even if it had no value. This has changed in Symphony 2.5 so these fields are consistent with other core fields. If they have no value, they will be omitted from the XML.

## Added
This functionality was added in Symphony 2.5 and is available for anyone to use

### Delegates
- `ModifyFieldPublishWidget` when an field is about to be added to the Publish page
- `ModifySymphonyLauncher` just before Symphony is launched

### Functions
- `XMLElement->validateChild` to validate `XMLElement` elements
- `SectionEvent::createError(Field $field, $type, $message = null)` to quickly add error messages to Event XML
- `General::substr` & `General::strlen`, which will use multibyte functions when available
- `General::createXMLDateObject` now adds a UNIX timestamp attribute to the resulting element, `timestamp`
- `Field->setAssociationContext(XMLElement &$wrapper)`
- `Field->findRelatedEntries($entry_id)`
- `Field->findParentRelatedEntries($field_id, $entry_id)`
- `Field->prepareTextValue($data, $entry_id = null)`
- `Field->prepareReadableValue($data, $entry_id)`

### Constants
- `iProvider::CACHE`, `iProvider::ASSOCIATION_UI`

## Removed
This is a list of functionality that has been removed and is no longer available in Symphony 2.5.

### Classes
- All the Symphony 2.2 backwards compatible Event and Datasource classes have been removed from the `/toolkit/events` and `/toolkit/data-sources` directories.

### Properties
- `Symphony::Engine()->Author` is now accessible via `Symphony::Author()`.
- `Symphony::Engine()->Cookie` is now accessible via `Symphony::Cookie()`.

Something like this snippet can help you maintain compatibility between Symphony 2.4 and Symphony 2.5:

```php
if (is_callable(array('Symphony', 'Author'))) {
	$author = Symphony::Author();
} else {
	$author = Administration::instance()->Author;
}
```

### Functions
- `Symphony::Engine()->customError` has been removed, use `Symphony::Engine()->throwCustomError` instead

## Deprecated
This functionality will be removed in a future release, it is recommended not to rely on it

- `Field->fetchAssociatedEntryIDs()` has been deprecated,  use `Field->findRelatedEntries()` and/or `Field->findParentRelatedEntries()` instead.