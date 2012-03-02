If anyone ever says "add it to the list", add it to The List.

### Improving error pages, logging and monitoring
Does Symphony log every time it serves something other than a 200? 500s? 404s? What about 401s?

### Relationships
A contentious one.

* https://github.com/symphonycms/wg/wiki/Symphony-Relationships-Proposal

### Improved routing with in-URL parameters
Is there any way we can allow for in-URL parameters, such as

    /my-page/:param1/sub-page/:param2

### Showing System Date in entry XML
It has been suggested [many](http://symphony-cms.com/discuss/thread/24807/) [times](http://symphony-cms.com/discuss/thread/85118/), so seems sensible for there to be a `system-date` element, and perhaps even `system-author` element too, that can be included in the DS editor, much like `pagination`. Or add this to the `<entry>` along with its ID. Doesn't make sense having to use an extension to expose core concepts.

<http://symphony-cms.com/discuss/thread/24807/>

### "Modules" and storing Pages and Sections as XML

Giel has superbly documented his suggested approach. Deserves full consideration!

* (Modules)[https://github.com/kanduvisla/symphony-2/wiki/Modules]

### Providers

Making things more extensible. Don't like logging? Provide a new logger. Don't like caching? provide new cache logic

* [Providers](https://github.com/symphonycms/symphony-2/wiki/Providers-Spec)

### Password salting

* [Implement New Password Hashing](https://github.com/symphonycms/symphony-2/issues/796)

### Object caching

I have described this in some detail before. Not talking about page output caching, but internal caching in two ways. Firstly core objects (mostly the Managers) make lots of trips to the database to collect granular data. These should be optimised so that they can grab multiple rows (e.g. cache `tbl_fields` in an array rather than select rows individually). This decreases database queries, but increases memory. Secondly, we should be able to plug in different memory caches, which you can do in Wordpress, Drupal etc. This means these caches become available to multiple requests (across page loads).

For example the `tbl_pages` table could be cached in memory. Each request would therefore not need to hit the database to resolve a page URL. This could be held in memory either permanently (until the server is restarted), for a period of time (configurable TTL), or until the data in the table changes (a delegate call within the _managers_ which flushes any related caches).

If entire objects can be cached in this way, then perhaps full `Entry` objects can be cached, making data source XML very quick to create. (Notwithstanding the problem that some querying actually occurs within a field's `appendFormattedElement`, so entry XML can not be accurately created outside of the context of the data source itself.)

We already have a Cache class which stores things into the `tbl_cache` table. This class could be extended so that it provides an interface for other provides: Memory (array, not persisted?), MySQL (tbl_cache), File (/manifest/cache), Memcache, APC etc.

* [Caching, APC and memcache (among others)](http://symphony-cms.com/discuss/thread/76907/)
* [Slide #9, 15 Things To Make Symphony Better](http://nick-dunn.co.uk/assets/files/symphony/symposium-2011.15-things.pdf)

### Allow backend URL to be changed

* [Allow backend URL to be changed](https://github.com/symphonycms/symphony-2/issues/702)