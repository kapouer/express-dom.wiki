Turning a url into an html model and merging data into it is traditionally done by server route handlers.
This is wrong as soon as there is a client script: at some point it will need to know something about
the application routes, thus splitting knowledge about the application in two (distant) places.

The solution is to move all knowledge to client script, leaving the application with only
having to expose three kinds of routes:

1. /api routes
2. /public static files routes
3. /* dynamically generated pages

and having our server-hosted document location tell us if the page needs a redirection is enough
to manage non-existent pages, temporary or permanent redirections.


building a page
---------------

### Initial common "blank" state

A "blank" web page serves as the "common empty template" that will be the start of any other page
built by the application.

That common page is a standard html page, so it's up to the developer to add scripts or markup.

One of those scripts need to check `document.location`, possibly request the API, then
decide to load and insert html templates in several places, or redirect (using document.location)
to another location.

Then more data can be merged into the page by doing more API calls...

### Merged page

Once all remote data (html, json, ...) is fetched and processed, the page is considered to be in a merged state.
Client-side code has not yet setup listeners, nor initialized ui in general.

At that point it is ready to be distributed as if it was a static page to web browsers.

In particular, browsers supporting web components can receive that page immediately.

### Rendering page

When loaded on a browser with a viewport (not a server-hosted browser like jsdom or express-dom),
client-side code can start initializing the UI portion of its code.

In particular, browsers not supporting web components could receive that page as a static page.


events
------

* when the url of the document changes (popstate)
    - if document has not been built, build it
    - if it has already been built, update it
    - merge data into it (if any)
* when the document DOM is ready on a real browser (DOMContentLoaded)
    - if (document.visibilityState != 'prerender') initialize UI

Notes:
* web components initialization is considered to be a UI thing
* `if (document.hidden == false) initUI();` is a more compatible but less optimal test

Problems:

1. DOMContentLoaded, popstate events are not consistent across browsers
2. UI initialization cannot be triggered (if only for debugging) once the listener has decided not to continue

Solution:
Specialized events ?
- one event for page creation (out of nothing but the application skeleton)  
  called unless the page was serialized once before
- one event for page update (when location has changed, but not pathname)
- one event for page render (when page is shown to someone)  
  called after page creation, unless the page has no viewport.

Meaning we can have in debug mode (no server-side rendering):
- create
- render

And usually 'create' happens in the server-hosted document, and 'render' in the client document.

Problem:

It's not guaranteed 'render' event happens after all listeners of 'create' are done.
This is problematic when all the page is created and rendered on client.

Solution:

Use Promise-based listeners ?


 

