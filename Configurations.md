In the Shopware6 admin, the configurations are in the Settings >> System >> Plugins >> **Boxalino Exporter for Shopware v6** path
(or _admin#/sw/plugin/settings/BoxalinoExporter_)

#### The way it works
Every data element is being exported in a _<property-name>.csv_ file.

Every data element - product relation is being exported in a _products_<property-name>.csv_ file.

All the csv files are loaded in a bxdata.zip library and exported to Boxalino Data Intelligence endpoint.


#### General Configurations
   * _Active_ : must be activated on the Sales Channel; disabled for the _Headless_ ones.
   * _Account_ and _Password_ are provided by Boxalino on your account kick-off.
   * When **"_Use Development Data Index_"** is enabled, the exporter will update the [dev data index](https://github.com/boxalino/exporter-shopware6/wiki/SOLR-data-indexes). 

> Read more about [**the available Data Indexes**](https://github.com/boxalino/exporter-magento2/wiki/SOLR-data-indexes).

   * _Publish Configuration_ (enabled by default):  Any changes in product/customers/transaction properties will be automatically validated. 
   * _Export Products Image URL_, _Export Products URL_, _Export Vouchers_ : will export the content for these data elements
   * _Export Customers_, _Export Transactions_ : if enabled - the full data sync will be exporting the content for customers and transactions
   * _Products - Extra Tables_, _Customers - Extra Tables_, _Transactions - Extra Tables_: Optional: list of additional tables related to the products/customers/transactions entity, separated by ','; the tables are to be exported as they are.
   * _Last month transactions export_ : The 1st full data sync must export all transactions history so this options must be disabled; after the first full export - can be disabled.

   * **Timeout** :  It is used to stop your server from waiting a status from the processed archive
   * **Temporary Export Path** : Optional: temporary export path where the ZIP is created before being exported to Boxalino.
  
**Delta export options** 
* _Delta-Full Schedule Time (min)_ : Set the time in minutes for the delta export cron job to wait since the last full export cron job. This option needs to be set, if you use the delta export cron job regularly, otherwise the delta export will run while the full export is still processing. Usually 4 hours (240 minutes) should be good, but this depends on the size of your shop.
* _Delta-Delta frequency (min)_ : Set the time in minutes for the minimum time interval between 2 deltas to allow a run.
   
## Prerequisites
Please make sure the required setup [initilization steps](https://github.com/boxalino/exporter-shopware6/wiki#prerequisites) have been done.