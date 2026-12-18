

# CheckoutRefund


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**uuid** | **String** | The &#x60;refund_id&#x60; of the refund webhooks |  |
|**merchantRefundRef** | **String** |  |  |
|**reason** | **String** |  |  |
|**status** | [**StatusEnum**](#StatusEnum) | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned |  |
|**amount** | **Integer** | Total across the payments refunded, in minor units |  |
|**currency** | **String** |  |  |
|**initiatedBy** | [**CheckoutRefundInitiatedBy**](CheckoutRefundInitiatedBy.md) |  |  |
|**createdAt** | **OffsetDateTime** |  |  |
|**completedAt** | **OffsetDateTime** |  |  |
|**payments** | [**List&lt;CheckoutRefundPayment&gt;**](CheckoutRefundPayment.md) | One entry per payment this refund returns money from |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PROCESSING | &quot;processing&quot; |
| COMPLETED | &quot;completed&quot; |
| FAILED | &quot;failed&quot; |



