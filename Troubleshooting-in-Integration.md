## Nothing is appearing in my list after import!

It is likely that the Sidekiq processing queues are stuck. You will need to restart them on two machines. Repeat this for `search-2`:

```
ssh search-1.backend.integration
sudo service rummager-procfile-worker restart`
```

Didn't this fix it? Check the queues by:

```
ssh search-1.backend.integration
sudo su deploy
cd /var/apps/rummager
govuk_setenv rummager bundle console
$LOAD_PATH.unshift Dir.pwd
require 'config/initializers/sidekiq'

s = Sidekiq::Stats.new
```

And look for what might be wrong...

