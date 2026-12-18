

# CheckoutPayment


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**uuid** | **String** | Use this to refund the payment |  |
|**type** | [**TypeEnum**](#TypeEnum) | What the payment is. Several payments can share a type; always target a payment by &#x60;uuid&#x60;. |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**amount** | **Integer** | What the payer was charged, in minor units |  |
|**serviceFeeAmount** | **Integer** | The part of &#x60;amount&#x60; that is the Maytes service fee; never refunded |  |
|**capturedAmount** | **Integer** | Null while the payment is only authorised |  |
|**currency** | **String** |  |  |
|**capturedAt** | **OffsetDateTime** |  |  |
|**refundedAmount** | **Integer** | Completed refunds of this payment |  |
|**refundableAmount** | **Integer** | The most a refund of this payment may take right now |  |
|**receiptNumber** | **String** | The Maytes receipt number (&#x60;MYT-…&#x60;) the payer can quote, shown in the portal. Null until captured. |  |
|**providerPaymentIntentId** | **String** | The Stripe PaymentIntent id on your connected account |  |
|**providerChargeId** | **String** | The Stripe charge id on your connected account |  |
|**paymentMethod** | [**CheckoutPaymentMethod**](CheckoutPaymentMethod.md) |  |  |
|**payer** | [**CheckoutPaymentPayer**](CheckoutPaymentPayer.md) | Who paid a &#x60;payment_request&#x60;. Null on the buyer&#39;s own payments. |  |
|**refunds** | [**List&lt;CheckoutPaymentRefund&gt;**](CheckoutPaymentRefund.md) |  |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| LEAD | &quot;lead&quot; |
| ADDITIONAL | &quot;additional&quot; |
| PAYMENT_REQUEST | &quot;payment_request&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| AUTHORIZED | &quot;authorized&quot; |
| CAPTURED | &quot;captured&quot; |
| PARTIALLY_REFUNDED | &quot;partially_refunded&quot; |
| REFUNDED | &quot;refunded&quot; |



