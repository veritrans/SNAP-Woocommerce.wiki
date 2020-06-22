**Credit Card Subscription Payment** is a feature that allows merchant to process subscription transactions from [**WooCommerce Subscriptions**](https://woocommerce.com/products/woocommerce-subscriptions/).

# Requirement:
* You must have [**WooCommerce Subscriptions**](https://woocommerce.com/products/woocommerce-subscriptions/) installed on your WordPress online store.
* You must have recurring acquiring bank MID & Core API feature on your Midtrans account (please contact your Midtrans PIC for further details).

> Note:
> * WooCommerce might charge you extra fee for using WooCommerce Subscriptions, but it have no relation to Midtrans, and Midtrans does not have any control over their business model. Midtrans scope is to develop capability to process subscription technical-wise, if you choose to use WooCommerce Subscriptions.
> * Midtrans are not in any way affiliated or endorsing any of WooCommerce products, and are not getting any direct financial benefit from it.

## Credit Card Subscription Configuration

1. Go to **WooCommerce - Settings - Payments - Midtrans Credit Card Subscription - Set up**. <br> (this method will appear if [**WooCommerce Subscriptions**](https://woocommerce.com/products/woocommerce-subscriptions/) installed on your WordPress online store)
![Subs-Midtrans_Subs_Settings](https://user-images.githubusercontent.com/41278885/81409817-fcf91f80-9169-11ea-84ed-f178ec57d94a.png)

2. Enable the feature and fill all necessary information then click the `Save changes` button.
![Subs-Midtrans_Subs_Settings](https://user-images.githubusercontent.com/41278885/81409357-2c5b5c80-9169-11ea-897c-c17af66d5997.png)

## Credit Card Subscription Payment's flow

1. Let's buy a subscription product that you've already made - go to the checkout page - choose `Subscription via Midtrans`
![Subs-Checkout](https://user-images.githubusercontent.com/41278885/81411542-b6f18b00-916c-11ea-872a-c161f3119992.png)

2. Your customer need to tick the **Save Credit Card Details** on the SNAP page and complete the payment.

<p align="center"><img width="402" alt="Subs-Snap_Subs1" src="https://user-images.githubusercontent.com/41278885/81409656-b1df0c80-9169-11ea-85c1-dc47d2341d6f.png"><img width="402" alt="Subs-snaps_Subs2" src="https://user-images.githubusercontent.com/41278885/81409669-b73c5700-9169-11ea-8583-2859ad0c7079.png"></p>

3. The recurring payment (due subscription schedule) will automatically deduct based on the previous credit card detail which the customer used to pay the initial subscription payment.
![Subs-Succeeded_Recurring](https://user-images.githubusercontent.com/41278885/81409413-4006c300-9169-11ea-9d53-ccc99025c997.png)

## Note:

If the customer did not tick the `Save Credit Card Details` on the SNAP page, the first recurring payment will fail, the subscription will become `on-hold` and your customer need to renew the subscription to continue the subscription by complete the renewal payment that we've given in the order details on the customer page.
![Subs-Renewal_Payment](https://user-images.githubusercontent.com/41278885/81412011-6169ae00-916d-11ea-98fd-0f073ef2e739.png)

![Subs-Checkout_Renewal](https://user-images.githubusercontent.com/41278885/81412455-12704880-916e-11ea-8865-f07cb12d2155.png)