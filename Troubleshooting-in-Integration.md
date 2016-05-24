## Nothing is appearing in my list after import!

It is likely that the Sidekiq processing queues are stuck. Check this:

```
ssh search-1.backend.integration
sudo su deploy
cd /var/apps/rummager
govuk_setenv rummager bundle console
$LOAD_PATH.unshift Dir.pwd
require 'config/initializers/sidekiq'

s = Sidekiq::Stats.new
```

If that `s` has an `:enqueued => N` (where N is any number over 0, and may be in the hundreds or thousands if the queues have been stuck for some time), you will need to restart them on two machines. Repeat this for `search-2`:

```
ssh search-1.backend.integration
sudo service rummager-procfile-worker restart
```

Note that Rummager has a [`TimedCache`](https://github.com/alphagov/rummager/blob/master/lib/search/timed_cache.rb). You can re-run the import, but your documents won't show up until that cache expires, no matter how many `?cache-buster=for-gods-sake` you put on the URL.



