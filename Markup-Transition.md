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

The most notable change here is to the signature of the [`appendSubheading`](https://github.com/symphonycms/symphony-2/blob/2.3/symphony/lib/toolkit/class.administrationpage.php#L197) method in `AdministrationPage`.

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

You can build your own breadcrumbs by using the [`insertBreadcrumbs`](https://github.com/symphonycms/symphony-2/blob/2.3/symphony/lib/toolkit/class.administrationpage.php#L257) method in `AdministrationPage`.

* It accepts an array of either strings or `XMLElement`s that compose the whole path.
* If the method has already been called before (and as such a path already exists), the new items are appended to the rightmost part of the breadcrumbs.

We've also introduced a new object in `AdministrationPage` called `Context` which contains the breadcrumbs, the contextual actions and possibly a `Drawer`.

### Footer

* We are no longer using a footer throughout the backend, which means both the `AddElementToFooter` delegate and the `Footer` object in `AdministrationPage` have been removed.
* As a matter of fact, we've also decided to get rid of the `AppendElementBelowView` delegate. You can achieve similar results by adding elements to `Content` (it is defined as usually in `AdministrationPage`).
* All the user links (e.g. "Log out") have been moved to the top right corner, while the version is now maintained in the Extensions page.

### Apply

In the past adding a With Selected select box to the bottom of your page was done by using the `Widget::Select` and `Widget::Input` functions. This is no longer required with the new `Widget::Apply` function that takes a single parameter, an array of options.

## CSS

- Symphony now utilises `@media-queries` to provide an optimised layout for content editors when the screen size dips below 700px.
- `.frame` (this class is now used through out the system to provide a consistent layout of boxes, login forms, Duplicators)
- `symphony.legacy.css` is a file gathering all style definitions that will be removed in a future Symphony version, if your selector is in this file, there's probably a newer way to do things

- *Something about the `.tabs` styling/structure expected*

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

## JS

- The [Duplicator plugin](https://github.com/symphonycms/symphony-2/wiki/Core-plugins)
- *Something about the new Drawer plugin*
- *Something about the new Notify plugin*


#### Comments {todo}

- Regarding the Drawer: Similar to the note about the "With selected …" we should also point out in the HTML section that Symphony takes care of creating the markup. I'm not familiar with the provided functions or widgets but it should not only be mentioned under JS.
- Regarding the navigation: We should point out how to correctly add items to the .content and the .structure areas. Maybe @nickdunn could write this up – I remember a post from him regarding appending or prepending new menu items.
- Regarding tabs: Symphony doesn't provide any functionality to add the needed markup to a backend page. This is up to the developer so we should also point that out in the HTML area. I think @nickdunn made the latest changes to the tabs styles and he is the only one who has already implemented the new styles in his extensions (as far as I know) – so I'd leave documenting to him.
- unified button styling, I guess writing this up will be my job (@nilshoerrmann)