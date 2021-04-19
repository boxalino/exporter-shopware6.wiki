This repository is due to be replaced by the new Data Integration (DI) Layer.
https://github.com/boxalino/data-integration-shopware6/wiki

> If you intend to migrate to the Data Integration structure, BigQuery driven, **please communicate to Boxalino the account name**. This is required in order to validate that the BigQuery deployment is available for your service account.

The migration is done in the integration layer (managed by the integration team):
1. Remove the configured services from the integration layer
 * the exporter.xml https://github.com/boxalino/rtux-integration-shopware/blob/2.5.0/src/Resources/config/services/exporter.xml
 * the configured ScheduledTasks https://github.com/boxalino/rtux-integration-shopware/tree/2.5.0/src/ScheduledTask
2. Deactive the BoxalinoExporter plugin
`php bin/console plugin:deactivate BoxalinoExporter`
3. (optional) Remove the boxalino/exporter-shopware6 dependency from your project`s composer.json
4. Setup the [Data Integration Layer](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/349601793/Shopware+6#Setup-for-the-Data-Integration-Layer-%5BinlineCard%5D)
5. Trigger a full data sync in order to replace/update the data index (also part of step#4)
6. Update your Integration Layer by:
 * removing any "products_" from your created Request Contexts (https://github.com/boxalino/rtux-integration-shopware/tree/3.0.0/src/Framework/Request/Context)
 * remove any "products_" from the Integration Layer templates and scripts
7. (optional) Review the autocomplete integration ("seo_url" is replaced by "link", the return fields in the search WPO must be updated as well, etc)


