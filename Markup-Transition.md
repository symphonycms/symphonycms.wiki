# Markup and You

Symphony 2.3 features a significantly improved UI over it's predecessors due to the hard work of the UX Working Group and contributions by other dedicated members of the Symphony community. In making these changes, there's been a number of minor updates to the HTML, CSS and JS throughout the backend. The purpose of this guide is to help document some of these new features, and outline differences that extension developers can implement while updating their extension for 2.3. Eventually a [dedicated style guide](https://github.com/symphonycms/symphony-2/issues/949) for Symphony will be available, but this will fill the void for the meantime.

## HTML

- The full HTML a typical Symphony page (excluding the content) is [here](https://gist.github.com/2377576)

### Navigation

Developers can decide which part (i.e. left or right) of the main navigation they can append items to. For each array element returned by `fetchNavigation()` you can set a `type` field to either `content` or `structure`.

* `content` append the items to the _leftmost_ part of the navigation
* `structure` append the items to the _rightmost_ part of the navigation

**Example:**

```
public function fetchNavigation(){
	$navigation = array(
		'name' => __('Views'),
		'children' => array(),
		'type' => 'structure' // == right
	);

	// ...

	return array($navigation);
}
```

### Contextual actions

We call "contextual actions" those that are triggered by the buttons sitting below the header (e.g. "Create new" or "Edit template").

The most notable change here is to the signature of the [`AdministrationPage::appendSubheading`](http://getsymphony.com/learn/api/2.3/toolkit/administrationpage/#appendSubheading) method.

* The old `$html` variable is now called `$actions` and is supposed to be an array of either `XMLElement`s or strings.
* In order to maintain the backward compatibility, it is still possible to pass a single `XMLElement` object, although this feature is likely to be removed in Symphony 2.4.

**Example:**

```
$this->appendSubheading($section->get('name'), array(
	Widget::Anchor(__('Create New'), ... ),
	Widget::Anchor(__('Edit Section'), ...)
));
```

### Breadcrumbs

We are now supporting breadcrumbs, a navigation element that shows the user's current position in a hierarchy of pages.

You can build your own breadcrumbs by using [`AdministrationPage::insertBreadcrumbs`](http://getsymphony.com/learn/api/2.3/toolkit/administrationpage/#insertBreadcrumbs) method.

* It accepts an array of either strings or `XMLElement`s that compose the whole path.
* If the method has already been called before (and as such a path already exists), the new items are appended to the rightmost part of the breadcrumbs.

We've also introduced a new object in `AdministrationPage` called `Context` which contains the breadcrumbs, the contextual actions and possibly a `Drawer`.

### Footer

* We are no longer using a footer throughout the backend, which means both the `AddElementToFooter` delegate and the `Footer` object in `AdministrationPage` have been removed.
* As a matter of fact, we've also decided to get rid of the `AppendElementBelowView` delegate. You can achieve similar results by adding elements to `Content` (it is defined as usually in `AdministrationPage`).
* All the user links (e.g. "Log out") have been moved to the top right corner, while the version is now maintained in the Extensions page.

### Apply

In the past adding a With Selected select box to the bottom of your page was done by using the `Widget::Select` and `Widget::Input` functions. This is no longer required with the new [`Widget::Apply`](http://getsymphony.com/learn/api/2.3/toolkit/widget/#Apply) function that takes a single parameter, an array of options.

## CSS

- Symphony now utilises `@media-queries` to provide an optimised layout for content editors when the screen size dips below 700px.
- `.frame` (this class is now used through out the system to provide a consistent layout of boxes, login forms, Duplicators)
- `symphony.legacy.css` is a file gathering all style definitions that will be removed in a future Symphony version, if your selector is in this file, there's probably a newer way to do things

### Tabs

Symphony provides some basic CSS for generated tabbed content areas in the `symphony.tabs.css` file. While Symphony doesn't provide any JavaScript functionality for swapping between tabs and hiding/showing content, the following markup will help you style a consistent tabbed area for Symphony.

**Example:**

	<ul class="tabs">
		<li class="selected">Tab One</li>
		<li>Tab Two</li>
		<li>Tab Three</li>
	</ul>

### Columns 

Columns need a wrapping element (`.columns`) and multiple columns (`.column`). Additionally, the wrapper has to declare how many columns it should display per row. Symphony knows the following classes:

- `.two`
- `.three`
- `.four`

**Example:**

    <fieldset class="two columns">
        <label class="column">…</label>
        <label class="column">…</label>
    </fieldset>

The two column mode knows a special setup known from the publish area: a primary and a secondary column.

**Example:**

    <fieldset class="two columns">
        <label class="primary column">…</label>
        <label class="secondary column">…</label>
    </fieldset>

The old classes `.group` and `.compact` have been deprecated, see [`symphony.legacy.css`](https://github.com/symphonycms/symphony-2/blob/integration/symphony/assets/css/symphony.legacy.css).

### Drawer

The Drawer is a new UI concept that allows content to be hidden horizontally, or vertically in a Symphony backend page. A drawer is opened (or closed) by clicking on a button which is situated on the right hand side, under the navigation. There is two parts to a Drawer, one is the markup and the other is the corresponding JavaScript. To create a Drawer, use the new [`Widget::Drawer`](http://getsymphony.com/learn/api/2.3.1/toolkit/widget/#Drawer) method.

### Button styling

Button styling was refined and cleaned up for Symphony 2.3. A button is simply an `<a>` element with the `.button` class added. You can use the [`Widget::Anchor`](http://getsymphony.com/learn/api/2.3/toolkit/widget/#Anchor) method to generate links quickly.

- `.button` standard grey button
- `.button.create` create button, usually found in the bottom left of the backend
- `.button.delete` delete button, usually found in the bottom left of the backend

## JS

- The [Duplicator plugin](https://github.com/symphonycms/symphony-2/wiki/Core-plugins)
- All Drawers are automatically initialised by Symphony by the [Drawer plugin](http://getsymphony.com/learn/api/2.3/assets/$symphonydrawer/)
- Symphony 2.3 allows multiple backend Alerts to appear for a user to cycle through. Alerts can be added via the usual [`Administration::instance()->Page->pageAlert()`](http://getsymphony.com/learn/api/2.3/toolkit/administrationpage/#pageAlert) function in PHP, or via the [Notify plugin](http://getsymphony.com/learn/api/2.3/assets/$symphonynotify/) for JavaScript