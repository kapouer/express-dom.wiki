Since the server timezone is not the client timezone (though it could match sometimes),
prerendering date formatting must be done either only on client, or on server and client,
provided the server wraps the date format in a `<time>` tag.