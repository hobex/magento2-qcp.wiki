Credit and debit cards are one of the most popular payment methods worldwide. They allow the consumer (aka cardholder) to buy goods and services using a (virtual) card.

# Card Payments Configuration
1. Select **Stores/Configuration.**

2. Go to **Sales** and scroll down to **Payment Methods.**

3. Select **Card Payments** to open the configuration page:

  [![Card Payments Configuration ](img/thumbs/magento2-ee-creditcard-wpp_scal.png)](img/magento2-ee-creditcard-wpp.png) </br>

## Send Additional Information

If this field is set to **Yes,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.


## Non 3D Secure and 3D Secure Limits
Depending on the order value, you might consider reducing payment risks and keeping the payment process simple. Therefore, the extension allows configuring non 3D Secure and 3D Secure limits.  

The limit settings here need to match the limit settings defined in your acquirer contract. Acquiring contract settings may not be overruled by extension settings.

The following six examples assist you in setting the limits according to the order value:<br/>[![3D Configuration Settings](img/thumbs/pm/creditcard/creditcard-ssl-3d-new_700px.png)](img/pm/creditcard/creditcard-ssl-3d-new.png)


## Payment Action
Card Payments can be performed using two different payment actions:  

**1. Authorization:** Payments for orders are not captured/invoiced but only authorized by the consumer, and therefore only reserved. For debit, you have to confirm/capture the amount manually.

  * This payment action triggers the transaction type **authorization** for payment method Card Payments.
  * The order created in Magento 2 order management will be labeled as **Authorized.**

**2. Purchase:** Set payment action to **Purchase** to invoice payments of orders automatically.
  * This payment action triggers the transaction type **purchase** for payment method Card Payments.
  * The order created in Magento 2 order management will be labeled as **Processing.**


## Challenge Indicator
Use this feature to set your preference whether or not each card transaction should be subject to [**S**trong **C**ustomer **A**uthentication (SCA)](https://doc.wirecard.com/CreditCard_3DS2.html#CreditCard_PSD2_SCA).

> _The [**P**ayment **S**ervices **D**irective 2 (PSD 2)](https://doc.wirecard.com/CreditCard_3DS2.html#CreditCard_PSD2) aims to reduce fraud in the European e-commerce sector. It makes SCA mandatory for consumer-initiated online payments._

Available options:

* **No preference** (default).
* **No challenge requested:** Select this option if you do not want to request SCA for each card transaction. Selecting this option may lead to a higher conversion rate, but could also increase the probability of fraud.

    > _No shift of liability takes place._

* **Challenge requested:** Select this option to request SCA for each card transaction. Selecting this option may help to reduce fraud, but could also lead to a lower conversion rate.


## One-Click Checkout
The Wirecard Magento 2 Extension supports *recurring payments,* which allow consumers to check out without having to reenter their card details.

1. Select **Stores/Configuration.**

2. Go to **Sales** and scroll down to **Payment Methods.**

3. Select **Wirecard One-Click Checkout** to enable one-click checkout:

  ![Card Payments Configuration ](img/Wirecard_One_Click_Checkout_ed.png) </br>

If this feature is **Enabled,** consumers will be asked to save their card details for later use.

**Card Payments** will be listed as one of the available payment methods the next time the consumer proceeds to the checkout. Card details do not have to be modified and can be deleted at any time.


# Character Limit for Cardholder Data
Card processing may run into an error if certain cardholder data exceed the maximum character limit.

To avoid processing issues, adjust Magento 2 to limit the number of characters for the following input fields:

<table>
<tr>
 <th colspan="2">Field</th>
 <th>Size</th>
</tr>
<tr>
 <td rowspan="4">Account Holder</td>
 <td>Email Address</td>
 <td>64</td>
</tr>
<tr>
 <td>First Name</td>
 <td>32</td>
</tr>
<tr>
 <td>Last Name</td>
 <td>50</td>
</tr>
<tr>
 <td>Phone Number</td>
 <td>32</td>
</tr>
<tr>
 <td rowspan="7">Billing Address / Shipping Address </td>
 <td>Street Address 1</td>
 <td>50</td>
</tr>
<tr>
 <td>Street Address 2</td>
 <td>50</td>
</tr>
<tr>
 <td>Street Address 3</td>
 <td>50</td>
</tr>
<td>City</td>
<td>50</td>
</tr>
<tr>
<td>State / Province</td>
<td>3</td>
</tr>
<tr>
<td>ZIP / Postal Code</td>
<td>16</td>
</tr>
<td>Country</td>
<td>2</td>
</tr>
</table>

# Supported Post-Processing Operations
1. Select **Sales/Orders** to access post-processing operations:<br/>
  ![PostPro_Step1](img/Post_Processing_1.png)<br/>

    [![Transaction_table](img/thumbs/Sales_Orders_Table_ed_scal.png)](img/Sales_Orders_Table_ed.png) <br/>

2. Click **View** in the **Action** column to display the order details. It shows all available post-processing operations, e.g.:<br/>
  [![Transaction_details](img/thumbs/Order_Account_Information_Status_Processing_ed_scal.png)](img/Order_Account_Information_Status_Processing_ed.png) <br/>

Depending on your **Payment Action** settings, there are different post-processing operation workflows for Card Payments:

## Payment Action **Authorization**
**1. Void:** Triggers transaction type **void-authorization.** The payment will be canceled/voided.

**2. Capture:** Triggers transaction type **capture-authorization.** The payment will be captured/invoiced.

**3. Refund:** Triggers transaction type **refund-capture.** The payment/invoice will be refunded.

You also have the option of partial **Capture/Refund.** Partial **Capture/Refund** is possible until the payment has been captured/refunded in full.

## Payment Action **Purchase**
**1. Refund:** Triggers transaction type **refund-purchase.** The payment/invoice will be refunded.

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

For a step-by-step guide to **voiding, capturing** and **refunding** payments, go to our [Post-Processing Operations](Post‐Processing-Operations-Workflow) page.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard extension but only in Magento 2 order management.
