# Development

## Bowler
~~On a fresh build with a data sync we found that `specialist-publisher-rebuild` would immediately error out in development with:~~

```
GDS-SSO running in mock mode and no test user found. Normally we'd load the first user in the database. Create a user in the database
```

~~To help with this we [added](https://github.com/alphagov/specialist-publisher-rebuild/pull/715) automation into the seed file to make this easier but this also fails.~~

~~Bowler appears to start `specialist-publisher-rebuild` with a connection to the production Mongo database instead of development, which is curious because they are both present and appear to be identical in size? Regardless, SPR looks to be querying against the development database for a Test user but every attempt we make puts our user in production.~~

~~The workaround we found was to take advantage of the browser prompt given to us by `better_errors`. Pasting the contents of the seed file in puts our user into the correct Mongo development database and the error goes away.~~

Database connection issue addressed in https://github.com/alphagov/specialist-publisher-rebuild/pull/744

The problem remains that due to the production sync happening first and putting lots of users into our development User database, when we run seed it places our test user on top.

The GDS-SSO gem will try to be helpful by [getting the first user](https://github.com/alphagov/gds-sso/blob/233b0811b5db7c8574b1b3edec02b6f03b31f9a0/README.md#use-in-development-mode) from our database to log in with, which doesn't have the correct permissions. We need to go in manually and add the correct `gds_editor` to the permissions. 

## Indexing

When modifying or adding new facets to our finder we need to reindex often and with confidence. The process for indexing `mainstream` takes ~20 minutes and for `all` takes ~1 hour and we've had to do it an awful lot, if not least to ensure that problems we were seeing were not simply caused by not reindexing a change.

The [notes](https://github.com/alphagov/rummager/blob/532af2c128ef2471592db2b50d5fdcd6b62f2e51/config/schema/README.md#indexes) don't go into how we might customise any behaviour.

What would be great is the ability to selectively index or perhaps 'reindex' just our Finder's documents. We did look at attempting this by removing all other lines from the `mainstream.json` file in `rummager` but there were errors for failed reference to HMRC documents. 

It appears that the replication puts 'all documents' into elastic search and with the [current behaviour](https://github.com/alphagov/rummager/blob/532af2c128ef2471592db2b50d5fdcd6b62f2e51/lib/indexer/bulk_loader.rb#L26) there's no easy way to just index a subset of those documents.

## Rummager

When adding new field we have seen that it doesn't always automatically automatically in `finder-frontend`. The exact workaround is not obvious to us yet but these are the states and actions we took to resolve it:

* Start the whole stack using Bowler `vagrant@development:/var/govuk/development$ killall ruby -9; bowl specialist-frontend finder-frontend specialist-publisher-rebuild`
* Patch the DFID schemas in both `specialist-publisher-rebuild`  and `rummager` to add country fields and values
* Index Rummager with `RUMMAGER_INDEX=mainstream`
* `finder-frontend` did not show the updated countries http://finder-frontend.dev.gov.uk/dfid-research-outputs
* Index Rummager with `RUMMAGER_INDEX=all` to rule out any disparity
* I [republished] (https://github.com/alphagov/dfid-transition/wiki/Creating-a-New-Finder#publish-this-finder-upstream) my finder using `specialist-publisher-rebuild` rake tasks
* `finder-frontend` still did not have the new countries
* I took `finder-frontend` out of Bowler (ensuring its dependencies were added to the Bowler command)
* I got an application error at http://finder-frontend.dev.gov.uk/dfid-research-outputs saying that search was unable to work on other facets that were in the `specialist-publisher-rebuild` schema but not in Rummager
* Added these facets to `rummager` by adding them to `fields` in `config/schema/document_types/dfid_research_output.json` and as standalone field types in `config/schema/field_definitions.json`
* Reconfigured the stack to start everything with Bowler once again (maybe the restart was key)
* Voila, countries is accurately populated

## Routing
~~For development and testing purposes we found it difficult to use the stack as there seems to be a lack of routing between the applications.~~

~~Visiting the finder to browse documents:
http://finder-frontend.dev.gov.uk/dfid-research-outputs~~

~~Clicking a link to a specialist document doesn't reroute to
http://specialist-frontend.dev.gov.uk/dfid-research-outputs~~

~~Instead the finder attempt to render but is obviously unable to
http://finder-frontend.dev.gov.uk/dfid-research-outputs~~

~~Workaround is to manually change the host in the URL.~~

Eventually solved by learning to bowl with `www`.

## Dependency management

Developing a new finder has required us to branch away from master on both `specialist-publisher-rebuild` and `rummager`, and with other local changes to debug apps like `finder-frontend` across the stack. The need to do this caused us to blindly break our local environments on several occasions due to our dependencies changing without us knowing.

It seems the answer to this is the update all command `vagrant@development:/var/govuk/development$ ./update-all.sh` and we eventually discovered its vital role by unpicking its output. It will *only* pull the latest version of each application *if* you're on master and without local changes, both of which we had unintentionally prevented. Manually pulling and rebasing on top of master regularly we believed would be sufficient as however it timeliness is vital deployments of different applications happen all the time.

Being able to lock the stack to a stable version to develop against or an introduction to how dependencies are managed would have made this easier.

---

# Creating a Finder

This process requires [several changes](https://github.com/alphagov/dfid-transition/wiki/Creating-a-New-Finder) both inside SPR and in other applications namely `rummager` and `govuk-content-schemas`.

Changes also occasionally require another manual action to take place on different application for changes to come into effect. We've seen rake tasks from SPR, a sync or a reindex of Rummager, all of which are easily forgotten.

What would be awesome is to work on creating more formal documentation out of these notes.

---

# More

* https://github.com/alphagov/dfid-transition/wiki/Development-Setup#oddities