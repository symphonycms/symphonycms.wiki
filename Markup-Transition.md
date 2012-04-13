# Markup and You

Symphony 2.3 features a significantly improved UI over it's predecessors due to the hard work of the UX Working Group and contributions by other dedicated members of the Symphony community. In making these changes, there's been a number of minor updates to the HTML, CSS and JS throughout the backend. The purpose of this guide is to help document some of these new features, and outline differences that extension developers can implement while updating their extension for 2.3. Eventually a [dedicated style guide](https://github.com/symphonycms/symphony-2/issues/949) for Symphony will be available, but this will fill the void for the meantime.

## HTML

- The full HTML a typical Symphony page (excluding the content) is [here](https://gist.github.com/2377576)
- *Something about Navigation*
- *Something about Breadcrumbs*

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