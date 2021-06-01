PayPal is a global e-commerce business, processing internet payments and money transfers. It is a wallet payment method that allows consumers to make and receive payments without having to share their financial information.


# PayPal Configuration
> For testing PayPal please read through the [testing information](https://github.com/wirecard/magento2-ee/wiki/Testing#testing-paypal-payments). 
1. Select **Stores/Configuration.**

2. Go to **Sales** and scroll down to **Payment Methods.**

3. Select **PayPal** to open the configuration page:</br>

  [![PayPal Configuration](img/thumbs/Wirecard_PayPal_ed_scal.png)](img/Wirecard_PayPal_ed.png)


## Payment Action
PayPal payment can be performed with two different payment actions:

**1. Authorization:** Payments for orders are not captured/invoiced but only authorized by the consumer, and therefore only reserved. For debit, you have to confirm/capture the amount manually.
  * This payment action triggers the transaction type **authorization** for payment method PayPal.
  * The order created in Magento 2 order management will be labeled as **Authorized.**

**2. Purchase:** Payments for orders are captured/invoiced automatically.
  * This payment action triggers the transaction type **purchase** for payment method PayPal.
  * The order created in Magento 2 order management will be labeled as **Processing.**

## Shopping Basket
As a service for the consumers, PayPal supports the display of the shopping basket's content during checkout. To enable this feature, set the **Shopping Basket** field to **Yes.**

## Send Additional Information
If this field is set to **Yes,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

# Supported Post-Processing Operations
1. Select **Sales/Orders** to access post-processing operations:<br/>
  ![PostPro_Step1](img/Post_Processing_1.png)<br/>

    [![Transaction_table](img/thumbs/Sales_Orders_Table_ed_scal.png)](img/Sales_Orders_Table_ed.png) <br/>

2. Click **View** in the **Action** column to display the order details. It shows all available post-processing operations, e.g.:<br/>
  [![Transaction_details](img/thumbs/Order_Account_Information_Status_Processing_ed_scal.png)](img/Order_Account_Information_Status_Processing_ed.png) <br/>

Depending on your **Payment Action** settings, there are different post-processing operation workflows for PayPal:

## Payment Action **Authorization**  
 **1. Void:** Triggers transaction type **void-authorization.** The payment will be canceled/voided.

 **2. Capture:** Triggers transaction type **capture-authorization.** The payment will be captured/invoiced.

 **3. Refund:** Triggers transaction type **refund-capture.** The payment/invoice will be refunded.

You also have the option of partial **Capture/Refund.** Partial **Capture/Refund** is possible until the payment has been captured/refunded in full.

## Payment Action **Purchase**  
 **1. Refund:** Triggers transaction type **refund-debit.** The payment/invoice will be refunded.

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.


For a step-by-step guide to **voiding, capturing** and **refunding** payments, go to our [Post-Processing Operations](Post‐Processing-Operations-Workflow) page.

***
Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard extension but only in Magento 2 order management.
