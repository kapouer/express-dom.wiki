The problem
------------

I assume here the website uses heavily client script to control form submissions and
give a smoother user experience.
I assume also the website must be somewhat usable even without client script available.

Doing so is somewhat easy in the particular case... one just uses two routes (one for xhr api,
one for html) and the html route knows enough about the application to be able to
redirect where appropriate.
If the client script code do more than just one xhr call (side effects), then the html route
just do that call on behalf of the user without client side doing the submission.

PROBLEM: now you have split the same knowledge about the application in two
places: client script and server code. This is bad because it's difficult to maintain.

SOLUTION: replay the form submission on server-hosted dom.
here's a detailled description, it will scare some of you :)

Client script mode
------------------

Where application-bound code is defined

    <form action="/api/auth">
      <input name="login" />
      <input name="password" />
    </form>

    $(document).on('submit', function(e) {
      e.preventDefault();
      var form = e.target;
      fetch(form.action, {
        method: 'post',
        body: new FormData(form)
      }).then(function(res) {
        // handle stuff and do other things
        // like another request, hide/show html, change location state (using history or direct assign)
      });
    });


Client noscript mode
--------------------

Here everything is automatic - no application-code added once proper modules are installed.
Server receives from html form submission:
POST /api/auth + formData

1. form handling server middleware catch the fact it came from a real form submission, not from XHR
2. referer page is opened with express-dom or jsdom hosting a "server document" with "server code" doing the following
3. the <form> that has the action /api/auth is filled with formData and submitted,
  triggering the "client script mode" handler described above (a.k.a. the application code)
4. end of submission: plugin waits for either of these to happen: all xhr requests are done or sdocument location state changes
5. server code acquires new cookies that were set between opening of page and end of submission,
   or if possible only those cookies that were obtained by in xhr responses.
6. finally the server sends a 301 Location: the url of the current sdocument location state with Set-Cookies: acquired cookies
