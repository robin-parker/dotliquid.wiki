Converts a UNIX Epoch timestamp in milliseconds, or a date-time value into a target time-zone.

Supported inputs are similar to the Date format, except a UNIX Epoch timestamp in seconds is not supported. If you need that then pipe date filter output into this filter.

# Local timezone
When a target timezone is not specified, the system timezone is used.
## Input
```liquid
Local: {{ 1582967411000 | convert_time: 'yyyy-MM-ddThh:mm:sszzz' }}
```
## Output
```html
Local: 2020-02-29T09:10:11+00:00
```

# Specified timezone
The target timezone id is specified using Windows timezone identifiers (such as `AUS Eastern Standard Time`), these are retrieved from the local machine using [TimeZoneInfo.FindSystemTimeZoneById](https://docs.microsoft.com/en-us/dotnet/api/system.timezoneinfo.findsystemtimezonebyid?view=net-5.0).

*.NET 6 preview 4 introduced [support for IANA timezone identifiers](https://devblogs.microsoft.com/dotnet/date-time-and-time-zone-enhancements-in-net-6/#time-zone-conversion-apis) (such as `Australia/Sydney`) to provide improved interoperability on non-Windows platforms.*
## Input
```liquid
UTC: {{ 1582967411000 | convert_time: 'yyyy-MM-ddThh:mm:sszzz', 'UTC' }}
EST: {{ 1582967411000 | convert_time: 'yyyy-MM-ddThh:mm:sszzz', 'Eastern Standard Time' }}
```
## Output
```html
UTC: 2020-02-29T09:10:11+00:00
EST: 2020-02-29T04:10:11-05:00
```