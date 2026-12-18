

# Checkout


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**checkoutUuid** | **String** |  |  |
|**merchantOrderId** | **String** |  |  |
|**status** | **String** |  |  |
|**transactionRef** | **String** | Always null. Will be removed in a future API version. |  |
|**checkoutUrl** | **String** |  |  |
|**refundUrl** | **String** | The Maytes refund screen for this checkout, for a popup in your own dashboard. Add &#x60;?refund&#x3D;full&#x60; or &#x60;?refund&#x3D;partial&#x60; to open on that step. Your staff sign in to the portal. |  |
|**merchantExpiresAt** | **OffsetDateTime** |  |  |
|**capturedAt** | **OffsetDateTime** |  |  |
|**returnUrl** | **String** |  |  |
|**cancelUrl** | **String** |  |  |
|**amount** | **Integer** |  |  |
|**currency** | **String** |  |  |
|**site** | [**CheckoutSite**](CheckoutSite.md) | The site this checkout is for, or null when it names none. |  |
|**serviceFee** | [**Fee**](Fee.md) |  |  |
|**refundedAmount** | **Integer** |  |  |
|**remainingAmount** | **Integer** |  |  |
|**merchantProcessorFee** | **Integer** |  |  |
|**merchantServiceFee** | **Integer** |  |  |
|**lastRefundAt** | **OffsetDateTime** |  |  |



