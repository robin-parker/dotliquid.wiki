### currency
Converts the input object into a currency, using parsing and formatting as specified by the context culture. The context culture can be overridden (for rendering only) by providing an explicit language-tag.

__NOTE__: this filter has known defects including dotliquid#349

#### Context culture
('en-US' assumed as context culture for example)
```liquid
{{ 6000000 | currency }}
```
```html
$6,000,000.00
```

#### Explicit language tag (for rendering)
An input string is parse using the context culture and rendered using the language tag 'de-DE'.
```liquid
{{ '6000000' | currency: 'de-DE'}}
```
```html
6.000.000,00 €
```