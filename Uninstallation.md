Uninstallation removes all extension software components. However, uninstalling does not affect transaction data and database entries.

This extension follows the standard Magento 2 rules. Create a full backup of your shop ecosystem as a fallback before you uninstall the extension.

## Requirements
Make sure that Composer is installed and available in your PATH.<br/>
This is important because `magento module:uninstall` calls `composer remove`.

## Uninstalling the Extension
If the Wirecard Magento 2 Extension was installed via Composer as recommended, you may uninstall the extension using the standard Magento command:

1. Navigate to the [root directory](http://devdocs.magento.com/guides/v2.0/install-gde/basics/basics_docroot.html) of the Magento 2 shop, e.g. `cd /var/www/html/`

<!-- Start exclusion -->
2. Run ```php bin/magento module:uninstall --backup-db Wirecard_ElasticEngine```
<!-- Stop exclusion -->

Get additional information on "Uninstalling modules" on the [Magento DevDocs](http://devdocs.magento.com/guides/v2.0/install-gde/install/cli/install-cli-uninstall-mods.html) page.

***
When the deletion process has been completed, the Wirecard Magento 2 Extension, i.e. the Wirecard payment methods, will no longer be displayed in your Magento 2 admin panel.

*Post-processing operations are no longer possible after deletion.*

However, since the uninstallation does not affect the transaction database, you may perform post-processing operations after reinstalling and reconfiguring the extension.
For each performed transaction, all post-processing operations are available, regardless of whether or not a payment method is enabled.
