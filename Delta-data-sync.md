During a delta data synchronization, the product properties get updated (stock, visibility, status, etc).
This will not add new products to the data index.

In order to integrate a ScheduledTask for a delta data sync, please follow the Shopware6 documentation or check the integration layer guidelines.

### Requirements
1. The delta data sync must not run while a full data sync is being processed. This means:
* depending on the store size, no delta must run up to 2h after a full data sync has been triggered
* configure the required wait-time in the **RTUX Exporter** configurations : **Delta-Full Schedule Time (min)** property
2. The deltas must run with a frequency of not much that once an hour or once every 30min
* configure the required wait-time in the **RTUX Exporter** configurations : **Delta-Delta frequency (min)** property to 30


## Shopware6 ScheduledTask integration

1. **Identify the delta logic for your setup**. 

The available default logic is described in the [_ProductStateRecognition_](https://github.com/boxalino/exporter-shopware6/blob/master/src/Service/Delta/ProductStateRecognition.php) and relies on the **updated_at** value of the product. 

If the products get updated otherwise (avoiding the Shopware6 Entity), create a custom _ProductStateRecognitionInterface_ dependency and **declare** it in your project configurations (as done [here](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml#L31) )

2. Create the [ExporterDelta](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/ScheduledTask/ExporterDelta.php) & [ExporterDeltaHandler](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/ScheduledTask/ExporterDeltaHandler.php) in **your project** integration layer. 

The [Boxalino\Exporter\ScheduledTask\ExporterDeltaHandlerAbstract](https://github.com/boxalino/exporter-shopware6/blob/master/src/ScheduledTask/ExporterDeltaHandlerAbstract.php) can be used as a parent if it fits your project requirements. 

3. Declare the scheduled tasks (Shopware 6 standard) in the [DI XML](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter/delta.xml)

4. Register the new tasks `` php bin/console scheduled-task:register ``
5. Let the task manager run `` php bin/console scheduled-task:run ``

## CLI run

Alternatively, the repository allows to trigger the exporter via a command line.
This is helpful when the project relies on server crons.

`` php bin/console boxalino-exporter:run delta ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/console boxalino-exporter:run delta <account> ``
