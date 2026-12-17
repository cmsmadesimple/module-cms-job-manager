# CmsJobManager

Process background jobs queued by CMS Made Simple and its modules. Site requests trigger processing, so an idle site can have queued work even after a job is due.

## Inspect the queue

Open the job report and refresh it to see which jobs remain. A job that disappears between refreshes may already have run. If a job repeatedly fails, record its name and error details for the developer of the module that created it. The manager removes jobs after repeated failures, but the originating module can create them again.

## Set the processing interval

To allow processing every five minutes, add this setting to the site's `config.php`.

```php
$config['cmsjobmgr_asyncfreq'] = 5;
```

The manager limits the interval to 3 through 60 minutes. A value of zero does not disable processing. Core features depend on background jobs.

## Keep a quiet site running

For a site with little traffic, schedule a request to a lightweight CMSMS page every three to five minutes. Choose a page that reaches CMSMS so the request can trigger the queue.
