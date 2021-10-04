Additional filters are a collection of filters that contributors have found useful and submitted to the DotLiquid library.
They are over and above the [Liquid syntax filters](https://shopify.github.io/liquid/filters/), so are not enabled by default (with the notable exception of [[currency]].

## For Designers
Additional filters can be enabled on a per-render basis using [Runtime Settings].
For example, adding `{%param using='ShopifyFilters'%}` to a template would enable all filters in the ShopifyFilters category (see table below).

## For Developers
Filters can be registered globally with the `Template.RegisterFilter` method.
For example `Template.RegisterFilter(typeof(ExtendedFilters));` would register all filters in the ExtendedFilters category.

## Filters
| Filter | Category | Description |
| --- | --- | --- |
| [[currency]] | N/A - available by default | Converts the input object into a formatted currency as specified by the context culture. |
| H | N/A - available by default | __Deprecated__, use the Liquid [escape](https://shopify.github.io/liquid/filters/escape/) filter instead. |
| [hmac_sha1](https://shopify.dev/api/liquid/filters/string-filters#hmac_sha1) | ShopifyFilters |
| [hmac_sha256](https://shopify.dev/api/liquid/filters/string-filters#hmac_sha256) | ShopifyFilters |
| ~~[json](https://shopify.dev/api/liquid/filters/string-filters#json)~~ | ShopifyFilters |
| [md5](https://shopify.dev/api/liquid/filters/string-filters#md5) | ShopifyFilters |
| [sha1](https://shopify.dev/api/liquid/filters/string-filters#sha1) | ShopifyFilters |
| [sha256](https://shopify.dev/api/liquid/filters/string-filters#sha256) | ShopifyFilters |
| [[titleize]] | ExtendedFilters | Capitalize all the words in the input sentence. |
| [[upcase_first]] | ExtendedFilters | Converts just the first (non-whitespace) character to uppercase. |
| [[convert_time]] | ExtendedFilters | Converts a UNIX Epoch timestamp in milliseconds, or a date-time value into a target time-zone. |