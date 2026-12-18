

# RefundCheckout409Response


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**message** | **String** |  |  |
|**error** | **String** |  |  |
|**code** | [**CodeEnum**](#CodeEnum) |  |  |
|**metadata** | **Map&lt;String, Object&gt;** |  |  [optional] |



## Enum: CodeEnum

| Name | Value |
|---- | -----|
| NOT_REFUNDABLE | &quot;not_refundable&quot; |
| REFUND_IN_PROGRESS | &quot;refund_in_progress&quot; |
| PAYMENT_HAS_CHARGEBACK | &quot;payment_has_chargeback&quot; |



