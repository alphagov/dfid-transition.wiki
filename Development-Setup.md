# Development setup for Specialist Publisher, Specialist Front end and Finder front end

In order to add a new finder and add documents to it we had to configure the following:


## Integration

In order to connect to the intergration server and access Jenkins: `https://ci.dev.publishing.service.gov.uk/`

```
# edit your hosts ssh config
Host *
 UseRoaming no

Host *.ci-govuk
 ProxyCommand ssh -e none %r@ci-master.ci-govuk -W $(echo %h | sed 's/\.ci-govuk$//'):%p

Host jumpbox.integration.publishing.service.gov.uk
 ProxyCommand none
Host *.integration.publishing.service.gov.uk
 ProxyCommand ssh -e none %r@jumpbox.integration.publishing.service.gov.uk -W %h:%p
```

Then you should be able to get onto the Integration server:
```
ssh backend-1.backend.integration.publishing.service.gov.uk
```

## Start the VM

On your host machine navigate to the `development-vm` folder within the puppet directory:
```
 $ cd /Users/tomhipkin/Sites/alphagov/govuk-puppet/development-vm
```

and start the VM

```
 $ vagrant up
```

## Setup stack

Clone all of the dependencies to your host machine:
```bash
git clone git@github.com:alphagov/asset-manager.git /
git clone git@github.com:alphagov/content-store.git /
git clone git@github.com:alphagov/development.git /
git clone git@github.com:alphagov/email-alert-api.git /
git clone git@github.com:alphagov/finder-frontend.git /
git clone git@github.com:alphagov/govuk-content-schemas.git /
git clone git@github.com:alphagov/govuk-puppet.git /
git clone git@github.com:alphagov/govuk_content_api.git /
git clone git@github.com:alphagov/imminence.git /
git clone git@github.com:alphagov/publishing-api.git /
git clone git@github.com:alphagov/router-api.git /
git clone git@github.com:alphagov/rummager.git /
git clone git@github.com:alphagov/specialist-frontend.git /
git clone git@github.com:alphagov/specialist-publisher-rebuild.git /
git clone git@github.com:alphagov/static.git
```

Bundle all of the gems for each application using this script from
the development directory on the VM

```
$ vagrant@development:/var/govuk/development$ ./update-bundler.sh
```

Set up Special Publishers database so you can log in and make stuff:
* Make sure you're up to date master on your local specialist-publisher-rebuild
```
$ vagrant@development:/var/govuk/development$ govuk_setenv /
  specialist-publisher-rebuild bundle exec rake db:seed
```

Install Bowl binaries

```
$ vagrant@development:/var/govuk/development$ bundle
```

You should then be able to run:
```
$ vagrant@development:/var/govuk/development$ killall ruby; /
  bowl specialist-publisher-rebuild specialist-frontend finder-frontend
```

The [full list](https://github.gds/gds/development/blame/master/Pinfile) of other processes you can start and their dependencies that are loaded.

NB. Sometimes the VM processes don't terminate and it leaves zombie processes.
It seems a good to always prepend this.

NBB. We have found we needed to include `search-admin` in order to make simple get requests to the Finder front end: `http://finder-frontend.dev.gov.uk/cma-cases` as there were 502 errors.

You should now have these urls available to you:
* http://specialist-publisher-rebuild.dev.gov.uk
* http://finder-frontend.dev.gov.uk/cma-cases
* http://specialist-frontend.dev.gov.uk
* http://content-store.dev.gov.uk/content/dfid-research-outputs/foobar
* http://draft-content-store.dev.gov.uk/content/dfid-research-outputs/foobar
* http://rummager.dev.gov.uk/unified_search.json?q=taxes

## Data sync from production
You should only have to run this once but it takes a very long time (~2 hours), this will give you data to play with locally.
```
./replicate-data-local.sh -F ../ssh_config -u $USERNAME
```

## Finder Frontend dependencies 

In order to render content at the public boundary of the stack (the finder frontend) we need to do a few things to be able to visist http://finder-frontend.dev.gov.uk/cma-cases.

NB. You cannot just visit the route of this, `Rails` will render of the default welcome page however `Slimmer` then raises an exception upon it.

### Prepare Rummager for searching 

After a successful [database sync](https://github.gds/gds/development/blob/master/replication/replicate-data-local.sh) the following migrations are required in order for search to work:

```
$ vagrant@development:/var/govuk/rummager$ RUMMAGER_INDEX=all bundle exec rake rummager:migrate_index
```

You should then be able to visit this URL in the browser:
```
GET search.dev.gov.uk/unified_search.json
```

## Oddities

Sometimes Mongo becomes unhappy, perhaps due to restarts, not sure.

Removing `mongo.lock` file is advised fix:
```
$ vagrant@development:/$ sudo rm /var/lib/mongodb/mongod.lock && /
  sudo service mongodb start  /
  sudo service mongodb status
```