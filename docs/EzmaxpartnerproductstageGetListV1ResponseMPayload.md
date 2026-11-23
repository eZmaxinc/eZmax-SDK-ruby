# EzmaxApi::EzmaxpartnerproductstageGetListV1ResponseMPayload

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **i_row_returned** | **Integer** | The number of rows returned |  |
| **i_row_filtered** | **Integer** | The number of rows matching your filters (if any) or the total number of rows |  |
| **a_obj_ezmaxpartnerproductstage** | [**Array&lt;EzmaxpartnerproductstageListElement&gt;**](EzmaxpartnerproductstageListElement.md) |  |  |

## Example

```ruby
require 'Ezmaxapi'

instance = EzmaxApi::EzmaxpartnerproductstageGetListV1ResponseMPayload.new(
  i_row_returned: 100,
  i_row_filtered: 533,
  a_obj_ezmaxpartnerproductstage: null
)
```

