During a full data synchronization, the whole data index is being rewritten.
This will allow for new products, new categories and new facet options to get synchronized in the SOLR index.

In order to integrate a ScheduledTask for a full data sync, please follow the Shopware6 documentation or check the integration layer guidelines.

**Check that the [**generic dependencies**](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml) are defined for exporter to run succesfully **

## Shopware6 ScheduledTask integration

1. Create the [ExporterFull](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/ScheduledTask/ExporterFull.php) & [ExporterFullHandler](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/ScheduledTask/ExporterFullHandler.php) in **your project** integration layer. The [Boxalino\Exporter\ScheduledTask\ExporterFullHandlerAbstract](https://github.com/boxalino/exporter-shopware6/blob/master/src/ScheduledTask/ExporterFullHandlerAbstract.php) can be used as a parent if it fits your project requirements. 

2. Declare the scheduled tasks (Shopware 6 standard) in the [DI XML](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter/full.xml)

3. Register the new tasks `` php bin/console scheduled-task:register ``
4. Let the task manager run `` php bin/console scheduled-task:run ``


## CLI / Cron integration

Alternatively, the repository allows to trigger the exporter via a command line.
This is helpful when the project relies on server crons.

`` php bin/console boxalino-exporter:run full ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/console boxalino-exporter:run full <account> ``