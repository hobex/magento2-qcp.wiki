You can test each payment method for free. This page provides you with the necessary test credentials.

## Cronjobs ##

The Extension polls the Wirecard Server in a 15-minute interval for updates on the transactions.
During testing you might want to speed this up. For this you have two options
1. decrease the cron interval - the cronjob including the interval is defined in `etc/crontab.xml` of this extension - and compare the [respective FAQ entry](FAQ#what-do-i-have-to-consider-if-i-expect-a-large-volume-of-transactions)
2. if you have access to the commandline on the server and have https://github.com/netz98/n98-magerun installed you can run `n98 sys:cron:run` which will then prompt you with available cronjobs. Select wirecard-update-payments.

## Authentication Test Credentials

The Wirecard Magento 2 Extension is preconfigured with test data for

* Wirecard Server Address (URL)
    * For testing: `https://api-test.wirecard.com`
    * _For going live, use a production endpoint, e.g. `https://api.wirecard.com`_
* Username
* Merchant Account ID (MAID)
* Secret Key

After the installation process has been completed, these test credentials are automatically available in the corresponding fields on the [payment-method-specific configuration page](Configuration).

## Further Test Credentials

These are the test credentials for the respective payment method environment:

### Testing Card Payments (3D Secure)

| Brand | Card Number | Expiry Date | CVC | ACS Password |
| --- | --- | --- | --- | --- |
| Visa | 4012000300001003 | 01/2023 | 003 | wirecard |

> For additional information and test credentials, see
> - [Card Payments Test Credentials](https://doc.wirecard.com/CC_Main.html#CreditCard_TestCredentials)
> - [Non 3D Secure Test Cards](https://doc.wirecard.com/CC_Main.html#API_CC_TestCards_Non3D_Process)
> - [3D Secure Test Cards](https://doc.wirecard.com/CC_Main.html#API_CC_TestCards_3D)
> - [3D Secure 2 Test Cards](https://doc.wirecard.com/CC_Main.html#CreditCard_3DS2_TestCards)

### Testing Alipay Cross-border Payments

| Account Name | Password | Payment Password |
| --- | --- | --- |
| alipaytest20091<span></span>@gmail.com | 111111 | 111111 |

> For additional information and test credentials, see [Alipay Cross-border Test Credentials](https://doc.wirecard.com/AlipayCrossBorder_Main.html#AlipayCrossBorder_TestCredentials).

### Testing giropay Payments

| BIC | Login data |
| --- | --- |
| GENODETT488 | Just click to continue. No further input required.|

> For additional information and test credentials, see [giropay Test Credentials](https://doc.wirecard.com/giropay_Main.html#giropay_TestCredentials).

### Testing Guaranteed Invoice by Wirecard Payments

Enter a date of birth (Minimum age: 18).

> For additional information and test credentials, see [Guaranteed Invoice by Wirecard Test Credentials](https://doc.wirecard.com/PaymentInvoice_Main.html#API_PaymentInvoice_TestCredentials).

### Testing iDEAL Payments

Choose a bank and confirm the transaction. 
If you are testing be sure to choose "ING" otherwise the transaction will fail.
No further input required.

> For additional information and test credentials, see [iDEAL Test Credentials](https://doc.wirecard.com/iDEAL_Main.html#iDEAL_TestCredentials).

### Testing Payment On Invoice / Payment In Advance Payments

No further input required.

> For additional information and test credentials, see [POI/PIA Test Credentials](https://doc.wirecard.com/POIPIA_Main.html#POIPIA_TestCredentials).

### Testing PayPal Payments

| Account Name | Username | Password |
| --- | --- | --- |
| WD PayPal TEST | paypal.buyer2<span></span>@wirecard.com | Wirecardbuyer |

> For additional information and test credentials, see [PayPal Test Credentials](https://doc.wirecard.com/PayPal_Main.html#PayPal_TestCredentials).

**Keep in mind** <br/>
PayPal has a feature that ensure that no merchant can send the same order number twice. If the order number has already been registered at PayPal side the following error message appears. This will be the case if you test with the pre-configured credentials using a fresh install of your Shop System.

![Error message in case of duplicate order id](img/PayPal_OrderNumber_Error_2.png)

Approaches to overcome this challenge:

1. If you have access to the database you can alter the upcoming order ids by executing the following code **with a new long random number** `ALTER TABLE sequence_order_1 AUTO_INCREMENT = 1234567;`. This will work only if you have a single store. If you have multiple stores check the next chapter. Alternatively you can execute the following SQL statement in your database. It will set the AUTO_INCREMENT to a long random number: `SET @sql = CONCAT("ALTER TABLE sequence_order_1 AUTO_INCREMENT = ", FLOOR(RAND()*1000000000)); PREPARE st FROM @sql; EXECUTE st;`

2. If you prefer not to change the order number you can also change the order prefix by executing the following SQL command in your database: `UPDATE sales_sequence_profile SET prefix = 'RANDOMSTRING-' WHERE meta_id = 5;` meta_id=5 only works if you have a single store, for multiple stores see below.
 
3. If you prefer to leave Magento 2 untouched and have access to the code you can search for the file `PayPalTransactionFactory.php` there you will find the following line
`$this->transaction->setOrderNumber($this->orderId);` this can be changed by adding a random string before the order id. E.g. `$this->transaction->setOrderNumber("randomStringButNotThisOne".$this->orderId);`

4. You can also make use of <i>third-party extension<i/> which will help you to change the order ids. Please note that this possible way is **not** supported by Wirecard.

**Testing PayPal with multiple stores** <br/>
If you have multiple stores use the following commands to get the meta IDs / sequence_table names `select * FROM sales_sequence_meta WHERE sequence_table LIKE '%order%';`.

With this information either set the prefix in this table `select * FROM sales_sequence_profile;` for the correct meta_id or update the AUTO_INCREMENT value for the correct sequence_table.

### Testing SEPA Direct Debit Payments

| Name | IBAN |
| --- | --- |
| Jane Doe | DE42512308000000060004 |

> For additional information and test credentials, see [SEPA Direct Debit Test Credentials](https://doc.wirecard.com/SEPADirectDebit_Rest.html#SEPADirectDebit_TestCredentials).

### Testing Sofort. Payments

| Country | Bank Name | User ID | Password | Account Number | TAN |
| --- | --- | --- | -- | -- | -- |
| Select any available option | Demo Bank | Any text (min. 4 characters) | Any text (min. 4 characters) | Select any available option | Any text (min. 4 characters) |

> For additional information and test credentials, see [Sofort. Test Credentials](https://doc.wirecard.com/Sofort_Main.html#Sofort_TestCredentials).
