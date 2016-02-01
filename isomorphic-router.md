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

### Initial "blank" state

### Merging data into page

### Rendering page

