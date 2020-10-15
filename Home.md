This package is used for the **data integration layer** on a Shopware6 setup.

For a full Real Time User Experience (RTUX) project, the following dependencies apply:
1. [framework layer](https://github.com/boxalino/rtux-shopware)
2. [exporter layer](https://github.com/boxalino/exporter-shopware6)
3. [integration layer](https://github.com/boxalino/rtux-integration-shopware)

In order to have a Shopware6 Boxalino deployment, a full data synchronization is required in order to create the data index for the configured account.

## Prerequisites 

Before you are able to run the exporter commands, the following dependencies must be declared in your integration layer:
1. ProductComponentInterface (handles products data export logic)
2. OrderComponentInterface (handles customer data export logic)
3. CustomerComponentInterface (handles transactions data export logic)
4. ProductStateRecognitionInterface (handles delta product export logic)

As part of the package, there are defaults available which can be [integrated and declared as dependencies](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml).

