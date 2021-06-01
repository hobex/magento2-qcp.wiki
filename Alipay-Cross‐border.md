Alipay Cross-border is one of the most popular wallet systems in China. It makes international online shopping easy for Chinese consumers: they can pay using Renminbi (RMB). Alipay Cross-border makes the currency exchange and remits the sum in the currency of the merchant.


# Alipay Cross-border Configuration
1. Select **Stores/Configuration.**

2. Go to **Sales** and scroll down to **Payment Methods.**

3. Select **Alipay Cross-border** to open the configuration page:

  [![Alipay Cross-border Configuration ](img/thumbs/Wirecard_Alipay_ed_scal.png)](img/Wirecard_Alipay_ed.png) <br/>

## Send Additional Information
If this field is set to **Yes,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

## Payment Action
Alipay Cross-border payment allows only payment action **Purchase,** which triggers the transaction type **debit** for Alipay Cross-border.  
Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.


# Supported Post-Processing Operations
1. Select **Sales/Orders** to access post-processing operations:<br/>
  ![PostPro_Step1](img/Post_Processing_1.png)<br/>

    [![Transaction_table](img/thumbs/Sales_Orders_Table_ed_scal.png)](img/Sales_Orders_Table_ed.png) <br/>

2. Click **View** in the **Action** column to display the order details. It shows all available post-processing operations, e.g.:<br/>
  [![Transaction_details](img/thumbs/Order_Account_Information_Status_Processing_ed_scal.png)](img/Order_Account_Information_Status_Processing_ed.png) <br/>

Alipay Cross-border supports the post-processing operation **Refund.**  

**Refund** triggers the transaction type **refund-debit.** The payment/invoice will be refunded.

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

For a step-by-step guide to **voiding, capturing** and **refunding** payments, go to our [Post-Processing Operations](Post‐Processing-Operations-Workflow) page.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard extension but only in Magento 2 order management.
