System Developer will configure global settings that in most cases meet the needs of template Designers. However, if a template Designer needs to change a setting at runtime, they can use a `param` tag to do so.

`param` is an extension to the Liquid syntax and is used within a template, For example: `{% param syntax = 'DotLiquid22' %}`. It is applied to the context during rendering and will not modify any global settings.

## Culture
Specifies an alternative culture to be used for rendering.

- Equivalent global setting: `CultureInfo.CurrentCulture`
- Options: Any language tag, such as `en-US`, `en-GB`, `fr-FR`, `de-DE`, etc.
- Example: `{% param culture='fr-FR' %}`

## Date Format
Switches the format of the date filter to [Ruby (strftime)](https://docs.ruby-lang.org/en/2.2.0/DateTime.html#method-i-strftime) or [.NET](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings).

- Equivalent global setting: `Liquid.UseRubyDateFormat`
- Options: `Ruby`, `Csharp`
- Example: `{% param date_format='ruby' %}`

## Syntax
Sets the supported syntax version, see [[DotLiquid Syntax Compatibility]] for more details.

- Equivalent global setting: `Template.DefaultSyntaxCompatibilityLevel`
- Options: `DotLiquid20`, `DotLiquid21`, etc.
- Example: `{% param syntax='DotLiquid21' %}`

## Using
Adds an Additional filter category to the filters available, see [[Additional Filters]] for more details.

- Equivalent global setting: `Template.RegisterFilter`
- Options: see [[Additional Filters#Filters]]
- Example: `{%param using = 'ShopifyFilters'%}`
