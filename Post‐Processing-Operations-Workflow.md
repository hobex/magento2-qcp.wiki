The Wirecard Magento 2 Extension supports

  * payment cancelation (void),
  * full amount capture and refund,
  * partial capture and partial refund.


## Canceling & Voiding a Payment
This feature is only available for orders that where paid using a payment method configured with **Payment Action** set to **Authorization**.
If **Payment Action** is set to **Purchase** an order is complete, you can however refund the payment by creating a **Credit Memo**.

### Difference between cancel and void
* **Void** invalidates the payment. It removes the authorization hold from the consumer's credit/debit card. This makes it impossible for you to capture the amount by creating an **Invoice**. The stock will still be reserved and the order will stay in the state **processing**. Once you have received the funds offline you can continue to invoice and ship the goods.

* **Cancel** will cancel the order. This will also result in voiding the payment like above but most importantly it will also free the reserved stock for other customers and put the order into the state **canceled**. You can not invoice this order anymore or ship the goods.

### Canceling an order incl. voiding the payment

After successful payment with payment action **Authorization,** orders may be canceled and the payment voided.

1. On your Magento 2 admin panel select **Sales/Orders.** A list of all orders is shown:<br/>![Voiding](img/Post_Processing_1.png) <br/>

2. Click **View** to open the order you want to cancel.

3. On the **Order & Account Information** page click **Cancel:**<br/>[![Canceling](img/Post_Processing_3_Cancel_700.png)](img/Post_Processing_3_Cancel.png)<br/>

4. A popup window is displayed - confirm your action:<br/>![Confirm Cancel](img/Post_Processing_4_Cancel.png)<br/>

5. Have a look at the **Transactions.** The **Transaction Type** should have changed to **Void:**<br/>[![Voiding_5](img/thumbs/Voiding_5_ed_scal.png)](img/Voiding_5_ed.png)<br/>

6. Stock has been restored & the order is in state **canceled**<br/>


## Capturing a Payment
After successful payment with payment action **Authorization,** the payment is not captured/invoiced yet.
To capture the payment manually, you have to create an invoice for your order:  

1. On your Magento 2 admin panel select **Sales/Orders.** A list of all orders is shown:<br/>![PostPro_Step1](img/Post_Processing_1.png) <br/>

2. Click **View** to open the order you want to capture.  

3. On the **Order & Account Information** page click **Invoice:**<br/>[![Capturing_3](img/thumbs/Capturing_3_ed_scal.png)](img/Capturing_3_ed.png)<br/>

4. For a partial-capture, update specific items to the desired quantity.

5. From the **Amount** dropdown list select **Amount: Capture Online** and click **Submit Invoice:**<br/>[![Capturing_5](img/thumbs/Capturing_5_ed_scal.png)](img/Capturing_5_ed.png)<br/>

    *Note: Make sure to always select **Capture Online.** **Capture Offline** will only decrease your stock without triggering payment.*

6. After successful online capture, the invoice status should be labeled as **Paid** on the **Invoices** page:<br/>[![Capturing_6](img/thumbs/Capturing_6_ed_scal.png)](img/Capturing_6_ed.png)<br/>

## Refunding a Payment

Captured/invoiced payments can be refunded via **Credit Memo.** Credit memo creation should be done in the payment specific invoice, otherwise the credit memo will not be processed via the Wirecard Payment Gateway but offline.

1. On your Magento 2 admin panel select **Sales/Invoices.** A list of all invoices is shown:<br/>![Refunding](img/Refunding_ed.png) <br/>

2. Click **View** to open the invoice you want to refund.

3. On the **Order & Account Information** page click **Credit Memo:**<br/>[![Refunding_3](img/thumbs/Refunding_3_ed_scal.png)](img/Refunding_3_ed.png)<br/>

4. For a partial-refund, update specific items to the desired quantity.

5. For captured/invoiced payments, a **Refund** button should be available:<br/>[![Refunding_5](img/thumbs/Refunding_5_ed_scal.png)](img/Refunding_5_ed.png)<br/>

    *Note: Make sure to always select **Refund.** **Refund Offline** will affect your stock without triggering cash flow.*

    **Troubleshooting**
 
    * If you can not see **Refund** make sure that you clicked on **Credit Memo** from within the invoice and not from within the order. Also make sure that you created an invoice before trying to refund it.

6. After successful online refund, the credit memo status should be labeled as **Refunded** on the **Credit Memos** page:<br/>[![Refunding_6](img/thumbs/Refunding_6_ed_scal.png)](img/Refunding_6_ed.png)<br/>
