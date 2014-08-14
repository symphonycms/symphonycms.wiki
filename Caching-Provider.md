## Caching

Since Symphony 2.4, Symphony allows Caching to be extended through Providers. Extensions are able to provide new Cache drivers that implement the [`iCache` interface](https://github.com/symphonycms/symphony-2/blob/master/symphony/lib/interface/interface.cache.php).

### How it works

## For cache extension developers

Extension developers who want to provide a new caching provider, such as [APC Cache](https://github.com/symphonists/apc_cache), are required to create a new extension, extend the `iCache` interface and make it accessible to the `ExtensionManager`.

The following shows an example, where `APCCache` is the classname, and `APCCache::getName()` returns a human readable value.

```php
		public static function registerProviders() {
			self::$provides = array(
				'cache' => array(
					'APCCache' => APCCache::getName()
				)
			);

			return true;
		}
```

## For extension developers

A new delegate has been made available on the core, `AddCachingOpportunity` which extensions should hook into to  provide an interface on the preferences page. This delegate includes `available_caches`, which is an associative array of available cache drivers in the Symphony install. 

The preferences page allows developers to nominate what Cache driver they would like to use when using this extension. Here's an example implementation from the [Remote Datasource extension](https://github.com/symphonycms/remote_datasource):

```php
		public function addCachingOpportunity($context) {
			$current_cache = Symphony::Configuration()->get('remotedatasource', 'caching');
			$label = Widget::Label(__('Remote Datasource'));

			$options = array();
			foreach($context['available_caches'] as $handle => $cache_name) {
				$options[] = array($handle, ($current_cache == $handle || (!isset($current_cache) && $handle === 'database')), $cache_name);
			}

			$select = Widget::Select('settings[caching][remotedatasource]', $options, array('class' => 'picker'));
			$label->appendChild($select);

			$context['wrapper']->appendChild($label);
		}
```

This preference is saved into Symphony's configuration (into the `caching` group), and then is used by the extension to load the preferred cache driver when required. This is simple to do!

Previously, extensions would load a caching interface with:
```php
$cache = new Cacheable(Symphony::Database());
```

Now an extension should use the following, which will fallback to using the built-in Database cache that is currently utilised by Symphony if nothing is available. Note the key, `remotedatasource` in this case, is the same as what was saved into the configuration file via the `AddCachingOpportunity` delegate.

```php
$cache = Symphony::ExtensionManager()->getCacheProvider('remotedatasource');
```

Apart from that, the interface is exactly as per current state, with none of the methods or functions changing for the Cache driver.