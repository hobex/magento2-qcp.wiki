
This extension is constantly being updated and improved to remain compatible with the current Magento 2 version, and to offer you all payment methods which are available in Wirecard solutions. Therefore, we recommend updating it to the latest extension version.

During the update, transaction data and database entries will not be modified.

This extension follows the standard Magento rules. Before updating, we recommend creating a full backup of your shop ecosystem as a fallback.

## Updating the Extension

1. Navigate to the [root directory](http://devdocs.magento.com/guides/v2.0/install-gde/basics/basics_docroot.html) of the Magento 2 shop, e.g. `cd /var/www/html/`

2. Update the module via Composer:  
   `composer update`

3. Update the database:  
   `php bin/magento setup:upgrade`

4. Run the Magento [compiler:](http://devdocs.magento.com/guides/v2.0/config-guide/cli/config-cli-subcommands-compiler.html)<br/>
   `php bin/magento setup:di:compile`

   `php bin/magento cron:install`

   `php bin/magento indexer:reindex`

   `php bin/magento cache:flush` <br/>(if you execute this command as root, make sure to have access rights to the folders)

   > _Make sure that cronjobs are running. Depending on your operating system, this can be done with_ `service cron reload` _and_ `service cron start`
