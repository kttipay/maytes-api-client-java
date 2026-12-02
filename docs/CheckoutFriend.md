

# CheckoutFriend


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** |  |  |
|**mobile** | **String** | Best as E.164, e.g. +61412345678. A national number of your own country is fine. It only pre-fills the customer’s screen, so it is never a reason to refuse the checkout. Leave it out when you only know the name. |  [optional] |
|**email** | **String** |  |  [optional] |
|**amount** | **Integer** | This friend’s share in minor units. Give it for every friend or for none. |  [optional] |
|**items** | [**List&lt;CheckoutFriendItem&gt;**](CheckoutFriendItem.md) | The cart lines this friend pays for (item_assignment only). Give it for every friend or for none. |  [optional] |



