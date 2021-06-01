## Configure a Payment Method

1. Select **Stores/Configuration:**<br/>
  ![Configure_1](img/Admin_Panel_Level1_full_config1_400_2.png)<br/>

2. Go to **Sales** and scroll down to **Payment Methods:**<br/>
  ![Configure_2](img/Admin_Panel_Level1_full_config2_400_2.png)<br/>

3. Select the payment method you want to configure (e.g. PayPal).


### Minimum Configuration Options
* **Enable/Disable** payment method.
* **Merchant Account ID (MAID):**  
Enter the **MAID** as provided in your Wirecard contract. You receive a unique **MAID** for each payment method.
* **Secret Key:**  
Enter the **Secret Key** as provided in your Wirecard contract. You receive a unique **Secret Key** for each payment method.
* **Title:**  
Name of payment method as displayed during checkout.
* **Sort order:**<br/>
Determines the order in which the payment methods are displayed to the consumer.
The higher the number, the further down the payment method will be displayed.
* **Credentials (Username, Password)** for Wirecard server connection (Wirecard Payment Gateway):  
  * For [going live](Going-Live), you will receive credentials after having concluded a Wirecard contract.  
  * Click [here](Testing) for test credentials.


### Authorization and Purchase
Two payment actions are generally available:

* **Authorization:** The amount will be authorized only. You need to capture it manually later. Capturing is done by creating an invoice in the backend.
* **Purchase:** The amount will be deposited immediately and automatically.

Depending on the payment method, you can execute either:

* **Authorization** and **Purchase,** or
* **Authorization** only, or
* **Purchase** only.

For further payment-method-specific configuration, go to the respective payment method configuration page.

 ### Payment Method Logos
 The Wirecard Magento 2 Extension is equipped with default images of payment method logos/icons. You can replace them with your own payment method images:

 1. **Requirement:** The Wirecard Magento 2 Extension must be [installed](Installation) on your server.
 2. On your server, go to your Magento 2 project root directory.
 3. Go to the ``vendor``/``wirecard``/``magento2-ee``/``view``/``frontend``/``web``/``images`` subfolder.
 4. Replace the logos/icons there with your own.
    - Use the same names as for the default images.  
    - Format of images must be ``.png``.  
    - You can find the default images in the [Wirecard Magento 2 Extension Repository](https://github.com/wirecard/magento2-ee/tree/master/view/frontend/web/images).
 5. Go back to the root directory and run:
    - `php bin/magento cache:clean`
    - `php bin/magento setup:static-content:deploy -f` (Manual static content deployment is not required in "default" and "developer" modes. In "default" and "developer" modes static contents are being deployed automatically on demand. )
  
    
If you face permission / ownership issues during SSH / SFTP session, please refer to magento official documentation 
[https://devdocs.magento.com/guides/v2.4/config-guide/cli/config-cli.html#config-install-cli-first]

> _A subsequent update of the Wirecard Magento 2 Extension overwrites all customized images with the latest standard version._  
> _After an update you have to change your payment method logos/icons again._

## Configuring Emails
### Order confirmation emails
The Wirecard Magento 2 Extension creates an order once the consumer clicks on "Place Order" - even if the payment might fail at a later step. This will lead Magento 2 to send an order confirmation email.

If you prefer to not have this email sent, you can disable it by going to `Stores > Settings > Configuration > Sales > Sales Emails` and setting `Enabled` to `No` within the `Order` section.

Further information can be found in the [official Magento Sales Email documentation](https://docs.magento.com/user-guide/configuration/sales/sales-emails.html).

[![order email sending configuration](img/Configuration_Email_Sending_1000.png)](img/Configuration_Email_Sending.png)

### Invoice Emails
If you configure the `Payment Action` of a payment method as `purchase` the Wirecard Magento 2 Extension will automatically create an invoice for the given order.

By default Magento 2 will send an invoice to the consumer. You can disable it by going to `Stores > Settings > Configuration > Sales > Sales Emails` and setting `Enabled` to `No` within the `Invoice` section.

[![invoice email sending configuration](img/Configuration_Email_Sending_Invoice_1000.png)](img/Configuration_Email_Sending_Invoice.png)

In case you configure the `Payment Action` to `Authorization` no invoice will be created automatically by the Extension. If you do it manually by opening the order and clicking on `Invoice` the same email will be sent if you tick the box for `Email Copy of Invoice`

![manual selection of "Email Copy of Invoice"](img/Configuration_Email_Sending_Invoice_Manual_Selection_500.png)

### Payment Refund Emails / Credit Memo
By default Magento 2 will send an invoice to the consumer in case you refund money (Credit Memo). You can disable it by going to `Stores > Settings > Configuration > Sales > Sales Emails` and setting `Enabled` to `No` within the `Credit Memo` section.

[![invoice email sending configuration](img/Configuration_Email_Sending_Credit_Memo_1000.png)](img/Configuration_Email_Sending_Credit_Memo.png)

If you do want to send it, be sure to set `Enabled` to `yes` and tick the box for `Email Copy of Credit Memo` when creating it manually.

![manual selection of "Email Copy of Credit Memo"](img/Configuration_Email_Sending_Credit_Memo_Manual_Selection_500.png)
