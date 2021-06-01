## Requirements
Install/activate on your web server:

* Web Server (Apache suggested)
* PHP 5.6+
* Database (MySQL suggested)
* Magento 2
* Git
* Composer

Install the following PHP libraries/modules:

* simplexml
* cURL
* ZIP
* zlib
* GD Library
* mcrypt
* mbstrings
* XML
* Intl
* DOM
* Hash
* OpenSSL
* soap
* spl
* json
* iconv

We also recommend to add Composer to your PATH, e.g. <br/> `apt-get install -y git`  
`curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer`

## Browser compatibility
<b>Supported desktop browsers</b>
* Chrome
* Safari (MacOS)
* Firefox
* Edge
* Internet Explorer 11

<b>Supported mobile browsers</b>
* Chrome
* Safari

## Installing the Extension
1. Navigate to the [root directory](http://devdocs.magento.com/guides/v2.0/install-gde/basics/basics_docroot.html) of the Magento 2 shop, e.g. `cd /var/www/html/`

<!-- Start exclusion -->
2. Add the dependency via Composer: <br/>
   `composer require wirecard/magento2-ee` <br/>

   Composer has now added the extension files to the *vendor* folder. The Wirecard Magento 2 Extension is installed, but disabled.
<!-- Stop exclusion -->
3. Enable the extension and update the database schema:  
   `php bin/magento setup:upgrade`

4. Run the Magento 2 [compiler:](http://devdocs.magento.com/guides/v2.0/config-guide/cli/config-cli-subcommands-compiler.html)  
   `php bin/magento setup:di:compile`

   `php bin/magento cron:install`

   `php bin/magento indexer:reindex`

   `php bin/magento cache:flush` <br/>(if you execute this command as root, make sure to have access rights to the folders)

   > _Make sure that cron jobs are running. Depending on your operating system, this can be done with_ `service cron reload` _and_ `service cron start`

5. To verify the successful installation, invoke the command `php bin/magento module:status`  

   The command should list *Wirecard_ElasticEngine* among the enabled extensions.

   * You may also view the file `app/etc/config.php` to see which extensions are enabled.<br/> If the Wirecard Magento 2 Extension is enabled, the file contains an entry like <br/> *Wirecard_ElasticEngine => 1*

  <!--You may also find a list of all enabled extensions via the admin panel of your shop: **Stores/Configuration/Advanced/Advanced.**-->

6. The extension is preconfigured with default test data, so you are ready to initiate your first test payment. However, we recommend to adapt the configuration to your needs.

7. [Configure](Configuration) the extension separately for each payment method.

> _If you encounter any problems, you might consider a composer update._
