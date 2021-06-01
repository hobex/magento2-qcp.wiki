Guaranteed Invoice lets consumers pay by invoice after receipt of goods and guarantees that merchants receive the respective amount (lower fees) from the financial service provider even if the consumer does not pay.

# Guaranteed Invoice Configuration
1. Select **Stores/Configuration.**

2. Go to **Sales** and scroll down to **Payment Methods.**

3. Select **Guaranteed Invoice by Wirecard** to open the configuration page:

  [![Guaranteed Invoice Configuration ](img/thumbs/Wirecard_Guaranteed_Invoice_ed_scal.png)](img/Wirecard_Guaranteed_Invoice_ed.png) <br/>

## Payment Action
Guaranteed Invoice by Wirecard transactions allow only payment action **Authorization,** which triggers the transaction type **authorization** for payment method Guaranteed Invoice by Wirecard.

Once the order is ready, the transaction can be captured, after which the payment will take place and the order can be shipped to the consumer.

## Payment From Specific Countries
During checkout, the consumer can choose Guaranteed Invoice by Wirecard only, if their billing country is one of the countries determined in this menu. CTRL-click a country to select/deselect it. By default, **Germany (DE) & Austria (AT)** are set as allowed billing countries, but this can be changed to all available countries in the shop system.  
Select the countries according to your Wirecard contract.

## Send Additional Information
If this field is set to **Yes,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

## Billing/Shipping Address Must Be Identical
If this field is set to **Yes,** only consumers with identical billing and shipping address can place an order.

## Minimum Order Total
During checkout, the consumer can choose Guaranteed Invoice by Wirecard only, if the total order amount is higher than the minimum value set here.   
Select the minimum amount according to your Wirecard contract.

## Maximum Order Total
During checkout, the consumer can choose Guaranteed Invoice by Wirecard only, if the total order amount is lower than the maximum value set here.   
Select the maximum amount according to your Wirecard contract.


# Supported Post-Processing Operations

1. Select **Sales/Orders** to access post-processing operations:<br/>
  ![PostPro_Step1](img/Post_Processing_1.png)<br/>

    [![Transaction_table](img/thumbs/Sales_Orders_Table_ed_scal.png)](img/Sales_Orders_Table_ed.png) <br/>

2. Click **View** in the **Action** column to display the order details. It shows all available post-processing operations, e.g.:<br/>
  [![Transaction_details](img/thumbs/Order_Account_Information_Status_Pending_Payment_ed_scal.png)](img/Order_Account_Information_Status_Pending_Payment_ed.png) <br/>

After successful authorization, the following post-processing operations are possible:

**1. Void:** Triggers transaction type **void-authorization.** The payment will be canceled/voided.

**2. Capture:** Triggers transaction type **capture-authorization.** The payment will be captured/invoiced.

**3. Refund:** Triggers transaction type **refund-capture.** The payment/invoice will be refunded.

For a step-by-step guide to **voiding, capturing** and **refunding** payments, go to our [Post-Processing Operations](Post‐Processing-Operations-Workflow) page.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard extension but only in Magento 2 order management.
