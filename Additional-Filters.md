Additional filters are a collection of filters that contributors have found useful and submitted to the DotLiquid library.
They are over and above the [Liquid syntax filters](https://shopify.github.io/liquid/filters/), so are not enabled by default (with the notable exception of [currency](#currency)).

## For Designers
These filters can be enabled on a per-render basis using the `addfilters` Tag.
For example `{%- addfilters 'ShopifyFilters' -%}` would enable all filters in the ShopifyFilters category from the table below.

## For Developers
Filters can be registered globally with the `Template.RegisterFilters` method.
For example `Template.RegisterFilter(typeof(ExtendedFilters));` would register all filters in the ExtendedFilters category.

## Filters
| Filter | Category | Description |
| --- | --- | --- |
| [hmac_sha1](https://shopify.dev/api/liquid/filters/string-filters#hmac_sha1) | ShopifyFilters | See shopify docs
| [hmac_sha256](https://shopify.dev/api/liquid/filters/string-filters#hmac_sha256) | ShopifyFilters | See shopify docs
| [md5](https://shopify.dev/api/liquid/filters/string-filters#md5) | ShopifyFilters | See shopify docs
| [sha1](https://shopify.dev/api/liquid/filters/string-filters#sha1) | ShopifyFilters | See shopify docs
| [sha256](https://shopify.dev/api/liquid/filters/string-filters#sha256) | ShopifyFilters | See shopify docs
| ~~[json](https://shopify.dev/api/liquid/filters/string-filters#json)~~ | ShopifyFilters | See shopify docs
| [currency](filters/currency) | N/A - available by default | Converts the input object into a formatted currency as specified by the context culture. |
| H | N/A - available by default | Use the Liquid [escape](https://shopify.github.io/liquid/filters/escape_once/) filter instead. |
| [titleize](filters/titleize) | ExtendedFilters | Capitalize all the words in the input sentence. |
| [upcase_first](filters/upcase_first) | ExtendedFilters | Converts just the first (non-whitespace) character to uppercase. |