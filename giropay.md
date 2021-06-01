giropay is a popular e-commerce payment method in Germany. Consumers can make online purchases using direct transfers from their bank accounts. giropay works together with most German banks, using the banks' online banking systems to carry out payment transactions.

# giropay Configuration
1. Select **Stores/Configuration.**

2. Go to **Sales** and scroll down to **Payment Methods.**

3. Select **giropay** to open the configuration page:

  [![giropay Configuration ](img/thumbs/Wirecard_giropay_ed_scal.png)](img/Wirecard_giropay_ed.png) <br/>

## Send Additional Information
If this field is set to **Yes,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

## Payment Action
giropay transactions allow only payment action **Purchase,** which triggers the transaction type **debit** for giropay.  
Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.

# Supported Post-processing Operations

Post-processing operations are currently not available for giropay.


***

Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard extension but only in Magento 2 order management.
