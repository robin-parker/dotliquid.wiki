# Introduction
DotLiquid is a .NET port of the popular [Ruby Liquid templating language](https://shopify.github.io/liquid/). It is a separate project that aims to
retain the same template syntax as the original, while using .NET coding conventions where possible. Refer to the official [Liquid Documentation](https://shopify.github.io/liquid/) for syntax.

Due to practical and historical considerations, there are differences between the .NET implementation and the official Ruby implementation. Since many of these differences can be dictated by development, it is important that designers communicate with developers to know what of the below applies.

* [Date Format](#date-format) - When using the `date` filter, DotLiquid supports both Ruby and .NET date format strings (but not both at the same time). By default, it will use .NET date format strings. .NET Format strings can be found at <http://msdn.microsoft.com/en-us/library/8kb3ddd4(v=vs.110).aspx>
* [Naming Convention](#naming-convention) - As this template syntax emulates the Ruby syntax, two conventions are included with this library. By default, filters and operators will use the snake_case naming convention of Ruby. Alternatively, developers can opt for PascalCase more familiar to the C# world.
* [Unsupported Filters](#unsupported-filters) - We are aware of some filters not working at present. This includes, but is not limited to:
   * `json` and other Shopify extended filters (feature request [#384](https://github.com/dotliquid/dotliquid/issues/384))
   * `echo` and `liquid` (feature request [#438](https://github.com/dotliquid/dotliquid/issues/438))
   * *Please create an issue if you notice any other differences or gaps.*

## Strict Liquid Syntax
DotLiquid contributors are working to align filters with their Ruby counterparts. _For backward compatibility reasons, this is not the default_.

You can opt-in to one of the newer DotLiquid syntax listed below using the options outlined under [Syntax Compatibility](#syntax-compatibility).
|*Syntax*|*Notes*|
|---|---|
|`DotLiquid20`|This is the original and default syntax for DotLiquid 2.x|
|`DotLiquid21`|DotLiquid 2.1 attempts to align several filters with the Ruby counterparts, for backward compatibility reasons, this is not the default. <br/>If your project is still using DotLiquid 2.0 syntax, see Issue [#419](https://github.com/dotliquid/dotliquid/issues/419) for a list of differences in the filters `date`, `replace`, `replace_first`, `remove_first`, `capitalize` and math related filters.|
|`DotLiquid22`|DotLiquid 2.2 continues the work aligning DotLiquid with its Ruby counterpart. See Issue [#432](https://github.com/dotliquid/dotliquid/issues/432) for a list of differences in `sort` and `capitalize` filters. There is also stricter parsing changes. Additionally, dictionary handling within for loops has changed - see Issue [#443](https://github.com/dotliquid/dotliquid/issues/443). <br/><br/> DotLiquid 2.2 introduces a new way to parse templates. Since `Parse` is called before `Render`, setting the `RenderParameters` will have no effect. Similarly, runtime parameters will have no effect on parse phase. Instead, `Parse` changes can be enabled globally as described in [Syntax Compatibility](#syntax-compatibility) or by calling `Template.Parse(string, SyntaxCompatibility)`. |
|`DotLiquid22a`|A few minor Liquid vs. DotLiquid inconsistencies in the Slice filter were fixed during the implementation of slice on arrays [#455](https://github.com/dotliquid/dotliquid/issues/455).|

# Developers - Implementation
## Date Format
This can be changed by setting a configuration property:
```c#
    Liquid.UseRubyDateFormat = true;
```
## Naming Convention
To allow your designers to use PascalCase (e.g. `ReplaceFirst` instead of `replace_first` and `StartsWith` instead of `starts_with`) set `Template.NamingConvention = new CSharpNamingConvention();` before rendering.

## Syntax Compatibility
We are working to close gaps between DotLiquid and the Liquid syntax. By default any breaking syntax changes are disabled to protect existing library users from unexpected results.

There are several ways to opt-in to the newer DotLiquid syntax:

1. **Global** - `Template.DefaultSyntaxCompatibilityLevel = SyntaxCompatibility.DotLiquid21;`
2. **Instance** - Construct a custom RenderParameters class, set SyntaxCompatibilityLevel, and pass to the Template.Render method. Example:
```c#
    var renderParameters = new RenderParameters(System.Globalization.CultureInfo.InvariantCulture) {
        SyntaxCompatibilityLevel = SyntaxCompatibility.DotLiquid21
    };
    Template.Parse(@"{{ 'disney land' | capitalize }}").Render(renderParameters);
```
3. **Runtime** - designers can mark template files explicitly to render with the latest syntax. This is set with `{% param syntax = 'DotLiquid21' %}`. See [[Runtime-Settings#Syntax]] for more information.

## Unsupported Filters
Extending DotLiquid is very easy. See [[create your own filters|DotLiquid-for-Developers#create-your-own-filters]] to implement any needed filters that are not provided out of the box. Example for JSON output (depends on Newtonsoft Json.NET)
```c#
    public static string Json(object input)
    {
        return Newtonsoft.Json.JsonConvert.SerializeObject(input);
    }
```
If you do create useful filters or tags, please consider creating a "pull request" to this repository (dotliquid/dotliquid). Refer to our [Contributing Guidelines](https://github.com/dotliquid/dotliquid/blob/master/contributing.md) for more information.
