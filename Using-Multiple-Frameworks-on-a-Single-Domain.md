Typically, if multiple frameworks are used on a single site they may be assigned a subdomain, as they are distinct from each other in function, at the code level, and in the database setup. However, this may not be desirable from the end users point of view, as it may be more convenient for them to interact with the site using the root domain, not a sub domain. Finally, in terms of look and feel, it may be more difficult to maintain a consistent look if using different subdomains. The tendency over time would be for these to drift apart, as they would be calling different stylesheets in the default setup.

As considerable work has been done to define a directory structure that can be viewed as a solid physical structure is used (that is, not likely to change), it is then possible to work off of this to determine which framework to use. That is, if the user is accessing the store, the hard coded abbreviation, `/sto` will be in the URL, directly after the domain name, by design. If this is the case, then the request can be routed through the "store" engine, rather than the minimal framework that is being used to deliver simple requests for static pages.

In the same way, a request that contains the abbreviation, `/wki` (for wiki), can be used to route the request to a wiki engine (such as MediaWiki) and deliver the response accordingly. The same could be said for `/pro` (for project) or `/dis` (for discuss).  However, it is important to note that using this approach means that there is a commitment that needs to be made, in the same way as there is a commitment for a building design to follow the framework that is constructed for that building. Once the steel girders are up, it is expected that the steel cladding will follow. It would be very infrequent indeed for the steel girder framework to be constructed for a building and then be taken down again because as mistake has been made in the design. We don't want that.

Thus, the directory structure looks like this:

```
/a
  /minimal

/e
  /core (WordPress)
  /forum (i.e. Discourse)
  /project (i.e. Feng Office)
  /wiki (i.e. MediaWiki)
```
and the URL would map to the directories like this:

```
/who, /wha, /how, /whe, /whn, /why

all map to: 

=> /a/ec01-html

/sto => /e/store (not exactly, as plugins are used with the WordPress core to make this happen)

/wki => /e/wiki (i.e. MediaWiki)

/dis => /e/forum (i.e. Discourse)

/how/proj => /e/project (i.e. Feng Office).
```