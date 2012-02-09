** This is being worked on in the [providers branch](https://github.com/brendo/symphony-2/tree/providers) **

## Symphony Providers Spec

The Providers spec describes the concept of Symphony extensions extending core Symphony resources with new drivers. These resources include Datasources and Events initially, but the concept will apply to Database, Cacheable and Logging resources as well.

Symphony currently has core resource classes that are not easily extensible without modifying core classes. This limitation reduces the flexibility and interoperability with different server configuration or site requirements.

A more practical and immediate use case is extensions that provide different types of Datasources such Cacheable Datasource or Union Datasources. Presently this require a developer to modify a file or the extension to replicate core logic with neither approach being a sustainable solution. 

This level of abstraction, and continued work to abstract Symphony's functionality, is imperative to the future and growth of Symphony. Resources provided by extensions should function natively in Symphony with little or no configuration.

### What will change

Abstracting core Symphony resources to extensions will require some refactoring of the current codebase, mainly in terms of discovery and managing the providers. There is also the case where some providers are mutually exclusive, and Symphony will need a mechanism to allow a provider to be set as 'active' (ie. MySQL, Cacheable). Other providers are supplements, and just add more choice for a user (ie. Events, Datasources), which resembles the current behaviour of Fields provided by extensions.

Symphony's extension management will need to improve to ensure that configuring, activating and seeing what extensions are available is still intuitive with a large number of extensions. Core resource classes will also be moved to extensions, minimising the core footprint and allowing the possibility of custom Symphony builds. This will simplify the core logic for discovery as the bundled providers will be no different to extension providers.

### What we have to work with

Currently the Core Email API has a basic concept implemented, with a default `Email` class set in the site's configuration (`manifest/config.php`) which Symphony will use. Developer's can override the default programmatically if required by explicitly initialising the `Email` class with the driver required. This behaviour should be consistent with the providers implementation. All current resources, that is Fields, Datasources, Events, Logging etc, will be bundled with the Symphony and set as the defaults.

### Plan

The focus for this concept will first be on the Datasource resource as this is a common request from the community and there is already demand for this by extension developers who have created Datasource type extensions. Additional Symphony resources will be abstracted over time in accordance with a yet to be defined schedule.

This spec is being looked at for implementation in Symphony 2.3, but is considered low priority and maybe be dropped back for a later release.

### Scratchpad

- Interfaces for resources
- Discovery of resources (role that Managers will play, especially `ExtensionManager`)
- Configuring default resource types (`MySQL` is the default Database driver, Database is the default `Cacheable` driver)
- Managing providers (what's installed, what's available, what will work)