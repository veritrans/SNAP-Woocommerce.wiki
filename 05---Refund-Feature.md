Midtrans Woocommerce supports the merchant to **refund** their transaction via WooCommerce Dashboard.

# Which transaction can do a refund?
1. We only support refund for payment type `gopay` and `credit_card`.
2. The transaction status must be `Processing` and received a `settlement` status from midtrans HTTP notification.

## Step to refund a transaction

1. Go to **WooCommerce - Orders - Select Order**. <br>

2. Please make sure the order status has been changed to `Processing` and received a `settlement` status on order notes then click the `Refund` button on the left side.
![refund3](https://user-images.githubusercontent.com/41278885/81423976-65063080-917f-11ea-8ac6-a0ad6600b7fe.png)

3. Fill in the information then click the `Refund via Midtrans` button.
![refund2](https://user-images.githubusercontent.com/41278885/81423957-60417c80-917f-11ea-93e5-ba9b561ffe4c.png)

4. Refund success and you will get midtrans response on order notes.
![refund1](https://user-images.githubusercontent.com/41278885/81423945-5a4b9b80-917f-11ea-8442-4c39c8f97fee.png)