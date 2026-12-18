

# CheckoutPaymentRefund


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**refundUuid** | **String** | The refund this belongs to, as listed by the refunds endpoint |  |
|**amount** | **Integer** |  |  |
|**method** | [**MethodEnum**](#MethodEnum) | &#x60;hold_reduction&#x60;: taken out of an authorised additional before its capture, with no refund at Stripe |  |
|**status** | [**StatusEnum**](#StatusEnum) | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned |  |
|**failureReason** | **String** |  |  |
|**providerRefundId** | **String** | The Stripe refund id (&#x60;re_…&#x60;) on your connected account |  |
|**createdAt** | **OffsetDateTime** |  |  |



## Enum: MethodEnum

| Name | Value |
|---- | -----|
| CARD_REFUND | &quot;card_refund&quot; |
| HOLD_REDUCTION | &quot;hold_reduction&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PROCESSING | &quot;processing&quot; |
| COMPLETED | &quot;completed&quot; |
| FAILED | &quot;failed&quot; |



