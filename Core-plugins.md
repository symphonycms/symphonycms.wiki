# Duplicator

Duplicators are advanced lists used throughout the backend, e. g. to manage fields in the section editor or to define filters in the Data Source editor. 

Duplicators allow creating new items (`on` by default), deleting existing items (`on` by default), sorting items (`off` by default) and collapsing items (`off` by default). It is possible to define a minimum (defaults to `0`) and maximum of items (defaults to `1000`). 

# Usage

The Duplicator functionality is provided as jQuery plugin bundled with the core and is available on all backend pages by default. Duplicators are based on ordered or unordered lists wrapped with a frame element:

	<div class="frame">
		<ol>
			<li class="template" data-name="My template name" data-type="my-template-name">
				<header>Title</header>
				<div class="content">
					Content
				</div>
		</ol>
	</div>

	$('.frame').symphonyDuplicator();

**Please note:** To maintain backwards compatibility the Duplicator offers two APIs:

1. New style: `$('.frame').symphonyDuplicator();`
2. Old style: `$('ol').symphonyDuplicator();`

If you are using the old API and don't wrap your list with `.frame` Symphony will add that element on the fly. It's recommended to use the new API. 

Symphony does not offer helper functions to create that frame or list. It's up to the developer to build the markup based on their needs.

## Creating items

If the Duplicator is set to `contructable: true` (default), it allows the creation of new items. There are two kinds of list items, the Duplicator is aware of:

- visible items and
- templates

All `li` elements with the class `template` are removed from the DOM and treated as – you guessed it – templates offered to the user to create new items. All other `li` elments are visible existing item.

Based on the number of available templates the Duplicator offers two different interfaces:

- If multiple templates are available, the system creates a select box and button combination the user can choose a template from. For the names used in the selection list, the plugin first searches for a `data-name` attribute on the list item. If none is found it defaults to the value of `li header :first-child`. It is recommended to also define a unique identifier in the `data-type` attribute of the list item. If no type is found the given names is used as fallback.
- If only a single template is available, the system simply adds a `Add item` button.

If the maximum number of items is reached, the plugin does not allow the creation of new items anymore.

If you'd like to adjust the button label you can add a `data-add` attribute to your list element (`ol`/`ul`) with your custom text.

If you'd like to preselect a template in the select box, you can pass its unique identifier in the plugin call:

	$('.frame').symphonyDuplicator({
		preselect: 'my-data-type'
	});

## Removing items

If the Duplicator is set to `destructable: true` (default), it allows the removal of extisting items. The plugin will automatically add a remove button to all existing and new item. 

If the minimum number of items is reached, the plugin does not allow the deletion of items anymore.

If you'd like to adjust the button label you can add a `data-remove` attribute to your list element (`ol`/`ul`) with your custom text.

## Collapsing items

The plugin allow items to be collapsed by setting `collapsible: true`. It expects a `header` element which is used to toggle the item's state (opened or closed) and a `.content` area. 

If no `header` exists, the plugin uses `:first child` as header. 

If no content area is defined the plugin wraps all elements outside of the header with a `div.content` automatically.

This is how collapsing works:

- clicking the header of an opened item will close it,
- clicking the header of a closed item will open it,
- double-clicking the header of an opened item will close _all_ items and
- double-clicking the header of a closed item will open _all_ items.

## Sorting items

The plugin allows items to be sorted by setting `orderable: true`. Items can be sorted by dragging the headers. The plugin automatically searches for index numbers in the `name` attributes and updates them accordingly. 

# Colour schemes

Duplicators offers two different colour schemes: a light (default) and a dark one. The header will always be displayed with light colours, the content area will either be displayed light or dark. The dark scheme is initialised by adding the class `dark` to the wrapping `.frame` element. 