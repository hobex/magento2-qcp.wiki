## Why does each new order get the status **Suspected Fraud**?

Order status **Suspected Fraud** means that the received payment notification from Wirecard has potentially been manipulated.
If all your orders get this status, please check if your provided **Public Key** in **Stores/Configuration/Sales/Wirecard Payment Gateway/Settings** is the correct one.  
If you are unsure if your public key is correct, please remove the field content and save, as this disables certificate pinning.  

## Is there a way for order batch processing?

Magento 2 does not support batch processing, i.e. you cannot capture or refund more than one order at a time.  

For batch processing, consider WEP - **W**irecard **E**nterprise **P**ortal. WEP is a powerful tool for accessing and managing all kinds of transactions, business intelligence, and statistics.  
All post-processing operations performed in the Magento 2 admin panel appear in WEP, but not vice versa.

## What is an Offline Capture/Refund?

Magento 2 offers the options **Capture Offline** and **Refund Offline.** Both affect stock management but do not trigger cash flows. Amounts that have been captured/refunded offline cannot be captured/refunded online with the shop extension.  

*Note: We strongly recommend to avoid this option.*

## Which Magento 2 features are not supported by the Wirecard Magento 2 Extension?

Unfortunately, the extension does currently not support
- multistore and multishipping functionality,
- onepage checkout, and
- discount handling.

## Why is my order still in status **Pending Payment?**

- Cron jobs are not running.

  > _To verify if cron jobs are running, access the Magento 2 logs in your Magento 2 installation directory under `var/log/system.log`. If cron jobs are running, you find entries named "WirecardTransactionUpdater"._

  If cron jobs are not running, check if you followed the [installation instructions](Installation) correctly. Further information can also be found on the [Testing](Testing#cronjobs) page.

- The extension has not yet received a payment notification from the Wirecard Payment Gateway.

  > _The Wirecard Payment Gateway processes some payment requests asynchronously. Your order will not be updated to its final state until you receive a payment notification from the Wirecard Payment Gateway._

  Check the status again later.

## Why is my order still in status **Pending Payment** even though a transaction for this order is in status **Order?**

The status **Order** does not reflect the final transaction state. Transactions with status **Order** are used for polling to check whether a payment notification is already available.

Your order may still be in status **Pending Payment** as the extension has not yet received a payment notification from the Wirecard Payment Gateway.

> _The Wirecard Payment Gateway processes some payment requests asynchronously. Your order will not be updated to its final state until you receive a payment notification from the Wirecard Payment Gateway._

Check the status again later.

## Why can I not find an invoice for some of my orders?

- Processing of transactions failed.
- Transactions have not yet been captured.

  > _The invoice for an order is created upon [capture](Post‐Processing-Operations-Workflow)._

## Why am I unable to test PayPal with the test-credentials?
PayPal doesn't allow the same order id twice. This can be the case if you are using a fresh install. Please consider this [information](https://github.com/wirecard/magento2-ee/wiki/Testing#testing-paypal-payments).

## What do I have to consider if I expect a large volume of transactions?

If you expect a large volume of transactions that could exceed your infrastructure capacity, you should consider shortening the current polling interval.

By default, every 15th minute of an hour cron jobs are scheduled to check whether a payment notification is available. This means, a check is performed and the transaction status is updated accordingly on the hour, at quarter past, half past and quarter to.

You can shorten the polling interval in the following way:

- Go to `magento2-ee/etc/crontab.xml` and set a new value for `schedule`:

  ```
  <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Cron:etc/crontab.xsd">
  <group id="default">
  <job name="wirecard-update-payments" instance="Wirecard\ElasticEngine\Gateway\Model\TransactionUpdater" method="run">
  <schedule>*/15 * * * *</schedule>
  </job>
  </group>
  </config>
  ```

> _Further cron job intervals can be configured in the admin panel. Go to ``Stores``/``Settings``/``Configuration``/``Advanced``/``Cron``. For ``Cron configuration options for: wirecard-update-payments`` by default the suggested Magento 2 are used but they can be overwritten. Time interval is minutes. Please refer to the Magento 2 [documentation](https://www.mageplaza.com/kb/how-to-configure-cronjob-schedule-tasks-magento-2.html)._
