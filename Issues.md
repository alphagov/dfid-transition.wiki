# Development

## Bowler
On a fresh build with a data sync we found that `specialist-publisher-rebuild` would immediately error out in development with:

```
GDS-SSO running in mock mode and no test user found. Normally we'd load the first user in the database. Create a user in the database
```

To help with this we [added](https://github.com/alphagov/specialist-publisher-rebuild/pull/715) automation into the seed file to make this easier but this also fails.

Bowler appears to start `specialist-publisher-rebuild` with a connection to the production Mongo database instead of development, which is curious because they are both present and appear to be identical in size? Regardless, SPR looks to be querying against the development database for a Test user but every attempt we make puts our user in production.

The workaround we found was to take advantage of the browser prompt given to us by `better_errors`. Pasting the contents of the seed file in puts our user into the correct Mongo development database and the error goes away.

## Indexing

When adding new facets to a finder we need to reindex often and with confidence. This process for indexing `mainstream` takes ~20 minutes and for `all` takes ~1 hour. 

What would be awesome is the ability to selectively index just our Finder. We did briefly look at attempting this by removing all other lines from the `mainstream.json` file in `rummager` but we started to see errors for failed reference to HMRC documents.

---

# Creating a Finder

This process requires [several changes](https://github.com/alphagov/dfid-transition/wiki/Creating-a-New-Finder) both inside SPR and in other applications namely `rummager` and `govuk-content-schemas`.

Changes also occasionally require another manual action to take place on different application for changes to come into effect. We've seen rake tasks from SPR, a sync or a reindex of Rummager, all of which are easily forgotten.

What would be awesome is to work on creating more formal documentation out of these notes.

---

# More

* https://github.com/alphagov/dfid-transition/wiki/Development-Setup#oddities
* https://github.com/alphagov/dfid-transition/wiki/AddingRummagerFieldTypes#oddities