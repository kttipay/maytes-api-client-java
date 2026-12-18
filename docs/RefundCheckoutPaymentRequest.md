

# RefundCheckoutPaymentRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**amount** | **Integer** | Amount to refund, in minor units. At most the payment&#39;s &#x60;refundable_amount&#x60;. |  |
|**merchantRefundRef** | **String** | Your own tag for this refund, sent back in the refund webhooks. It may repeat across refunds. |  [optional] |
|**reason** | **String** | Free-text reason, sent back in the refund webhooks. |  [optional] |



