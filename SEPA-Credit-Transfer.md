SEPA Credit Transfer is not a payment method in the traditional sense. It is used to execute the payment action **Refund** for other supported payment methods: [iDEAL](iDEAL), [SEPA Direct Debit](SEPA-Direct-Debit) and [Sofort.](Sofort.)

SEPA Credit Transfer needs to be set up correctly in order for you to be able to execute refunds for [iDEAL](iDEAL), [SEPA Direct Debit](SEPA-Direct-Debit) and [Sofort.](Sofort.)

# SEPA Credit Transfer Configuration
1. Select **Stores/Configuration.**

2. Go to **Sales** and scroll down to **Payment Methods.**

3. Select **SEPA Credit Transfer** to open the configuration page:</br>

  [![SEPA Credit Transfer Configuration](img/thumbs/Wirecard_SEPA_Credit_Transfer_ed_scal.png)](img/Wirecard_SEPA_Credit_Transfer_ed.png)


SEPA Credit Transfer is used to carry out a refund for the payment methods [iDEAL](iDEAL), [SEPA Direct Debit](SEPA-Direct-Debit) and [Sofort](Sofort.), i.e. to return funds to the consumer if delivered goods are faulty or do not meet consumers' expectations.

The following fields are *mandatory:*

* **Merchant Account ID (MAID)**
* **Secret Key**
* **Wirecard Server Address (URL)**
* **Username**
* **Password**

*Note: The optional feature **cross-MAID** (cross-payment-method referencing) has to be ordered and activated by [Wirecard technical support](Contact-Information).*

# Supported Post-Processing Operations

**Refund** triggers transaction type **credit.** The payment/invoice will be refunded.

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

For a step-by-step guide to **voiding, capturing** and **refunding** payments, go to our [Post-Processing Operations](Post‐Processing-Operations-Workflow) page.

***
Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard extension but only in Magento 2 order management.
