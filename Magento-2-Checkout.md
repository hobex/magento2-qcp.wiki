## Configuring the Magento 2 Checkout Page

The Magento 2 checkout consists of two steps:

- **Shipping**
- **Review & Payments**

By default, **Shipping** displays the following input fields / information:

1. Shipping Address (incl. Email Address)
2. Order Summary

[![Magento 2 Checkout Page Shipping](img/thumbs/1_checkout_shipping_scal.png)](img/1_checkout_shipping.png)

**Review & Payments** displays the following information:

1. Selected [Payment Method](Home#supported-payment-methods)
2. Shipping/Billing Address
3. Order Summary

![Magento 2 Checkout Page Review & Payment](img/1_checkout_review_ed.png)

### Shipping Address

**Available fields:**<br/>
1. Email Address (\*)
2. First Name (\*)
3. Last Name (\*)
4. Company
5. Street Address (address line 1) (\*)
6. Street Address (address line 2)
7. Street Address (address line 3)
8. City (\*)
9. State/Province (\*) - not required for Austria
10. Zip/Postal Code (\*)
11. Country (\*)
12. Phone Number

> _Fields marked with (\*) are mandatory for a 3D Secure 2 payment process. They are **required** by default._ <br/>

By default, the shipping address is set up as the billing address. If shipping and billing addresses differ, consumers can display additional input fields by clearing the checkbox **My billing and shipping address are the same.**<br/>

![Use Shipping Address](img/1_checkout_review_checkbox_ed_2.png)


### Billing Address

**Available fields:**<br/>
1. First Name (\*)
2.  Last Name (\*)
3.  Company
4.  Street Address (address line 1) (\*)
5.  Street Address (address line 2)
6.  Street Address (address line 3)
7.  City (\*)
8.  State/Province (\*) - not required for Austria
9.  Zip/Postal Code (\*)
10. Country (\*)
11. Phone Number

> _Fields marked with (\*) are mandatory for a 3D Secure 2 payment process. They are **required** by default._ <br/>


### Change required/not required checkout fields

1. To set certain address fields as required or optional, select **Stores/Configuration** in the admin panel of your shop.
2. Go to **Customers** and scroll down to **Customer Configuration.**
3. Open the **Name and Address Options** section.
4. Set specific fields to **No,** **Optional** or **Required.**
5. Click **Save Config** to save your changes.

[![Change required checkout fields](img/thumbs/5_required_checkout_fields_ed_scal.png)](img/5_required_checkout_fields_ed.png)

### Guest Checkout

1. To enable/disable the **Guest Checkout** feature, select **Stores/Configuration** in the admin panel of your shop.
2. Go to **Sales** and scroll down to **Checkout.**
3. Open the **Checkout Options** section.
4. **Allow Guest Checkout:**
    - Clear the **Use system value** checkbox.
    - Set the field to **Yes** or **No.**
5. Click **Save Config** to save your changes.

[![Enable/Disable Guest Checkout](img/thumbs/3_guest_checkout_ed_scal.png)](img/3_guest_checkout_ed.png)

### General Terms and Conditions

**Terms and Conditions** are disabled by default. You can enable them in the admin panel of your shop:

1. Select **Stores/Configuration.**
2. Go to **Sales** and scroll down to **Checkout.**
3. Open the **Checkout Options** section.
4. Set the **Enable Terms and Conditions** field to **Yes.**
5. Click **Save Config** to save your changes.

[![Enable/Disable Terms and Conditions](img/thumbs/3_guest_checkout_enable-terms&conditions_ed_scal.png)](img/3_guest_checkout_enable-terms&conditions_ed.png)

You can also add custom conditions to your checkout page:
1. Select **Stores/Terms and Conditions.**
2. Add a customized condition by clicking on **Add New Condition** and editing the desired values.

[![Add Custom Condition](img/thumbs/6_custom_condition_ed_scal.png)](img/6_custom_condition_ed.png)

### Customizing Checkout

In Magento 2, you can customize the checkout in multiple ways. Visit [Magento DevDocs](https://devdocs.magento.com/guides/v2.3/howdoi/checkout/checkout_overview.html) for more information.
