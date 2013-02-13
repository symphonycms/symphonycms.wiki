If anyone ever says "add it to the list", add it to The List.

### Improving error pages, logging and monitoring
Does Symphony log every time it serves something other than a 200? 500s? 404s? What about 401s?

### Relationships
A contentious one.

* https://github.com/symphonycms/wg/wiki/Symphony-Relationships-Proposal

### Improved routing with in-URL parameters
Is there any way we can allow for in-URL parameters, such as

    /my-page/:param1/sub-page/:param2

### "Modules" and storing Pages and Sections as XML
Giel has superbly documented his suggested approach. Deserves full consideration!

* [Modules](https://github.com/kanduvisla/symphony-2/wiki/Modules)

### Providers
Making things more extensible. Don't like logging? Provide a new logger. Don't like caching? provide new cache logic

* [Providers](https://github.com/symphonycms/symphony-2/wiki/Providers-Spec)

### Object caching

https://github.com/symphonycms/symphony-2/issues/1046

### Allow backend URL to be changed

* [Allow backend URL to be changed](https://github.com/symphonycms/symphony-2/issues/702)

### Multiple Sections Event
The ability for an event to save to multiple sections, might be a nice extension idea similar to Union Datasource

### Improving the Symphony API

The Symphony API works, but it's far from elegant and varies between Manager to Manager. Various extensions, like SymQuery and SymQL have sprung up to try and fill the void for the `EntryManager`, but realistically the whole core needs to be reviewed

### Documentation

- Create Symphony 2.3 visual style guide – see [#949](https://github.com/symphonycms/symphony-2/issues/949).
- Create code style guide, adopting PSR – see [#859](https://github.com/symphonycms/symphony-2/issues/859). 