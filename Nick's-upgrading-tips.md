### I use `fetchNavigation()` but my navigation group is not appearing
Ensure the group supplies a `type` of `content` (left) or `structure` (right)

	array(
		'name'		=> __('Dashboard'),
		'type'		=> 'content',
		'children'	=> array(...)


### Extensions page errors, missing namespace
Make sure your extension.meta.xml file has a namespace on the `<extension>` element:

	<extension id="dashboard" status="released" xmlns="http://symphony-cms.com/schemas/extension/1.0">


### Remove the `about()` function!
You can now remove the `about()` function entirely, and keep meta data in the extension.meta.xml file.


### My CSS/JS aren't appended to backend pages
The context for the `initaliseAdminPageHead` delegate no longer includes a `parent`. You can now access the current `Page` object using:

	Administration::instance()->Page;

And instead of accessing context via `...->Page->_context`, you should use `...->Page->getContext()`.


### EntryManager/FieldManager/SectionManager are now static
This look familiar?

	$sm = new SectionManager(Administration::instance());
	$section = $sm->fetch(1);

The managers are now static. The old syntax still works, but you are strongly encouraged to use:

	$section = SectionManager::fetch(1);


### How do I access the Database and Configuration classes?
There have traditionally been many ways. By far the best way now is to use:

	Symphony::Database()
	Symphony::Configuration()


### Missing argument 1 for contentExtensionYourPage::__construct()
AdministrationPage's no longer need a `$parent` passed in their constructor. Remove them.

	public function __construct(&$parent) {
		...
		parent::__construct($parent);
	}

Becomes:

	public function __construct() {
		parent::__construct();
	}


### Symphony Fatal Error: Argument `$value` is not of type `string`, given `integer`.
When trying to set the value of an `<input>` XMLElement such as:

	Widget::Input('cache', (int)$config['cache']);

The second parameter (value) is expected to be a string:

	Widget::Input('cache', (string)(int)$config['cache']);

Meh.

## Make sure you're using correct collation when creating field tables!

    ENGINE=MyISAM DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

### How do I fix a bug in Symphony integration?
Check out the integration branch. Then create your own new branch, give it a sensible name like `new-buttons` if you're changing button styles. Make your changes, commit, and push. Then send a pull request, from your `new-buttons` branch into Symphony's `integration` branch. You can then create as many new branches as you wish and the pull requests will remain separate. If you do not create new branches and you submit a pull request, that pull request will include all subsequent commits! Not useful. So one branch per feature, each as a "sandboxed" pull.