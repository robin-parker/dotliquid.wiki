Converts a C# DateTimeOffset or an ISO-8601 date-time string with source timezone to a target time-zone.

The target timezone id is specified using Windows timezone identifiers (such as `AUS Eastern Standard Time`), these are retrieved from the local machine using [TimeZoneInfo.FindSystemTimeZoneById](https://docs.microsoft.com/en-us/dotnet/api/system.timezoneinfo.findsystemtimezonebyid?view=net-5.0).

*__NOTE:__ Future versions of this filter may offer [support for IANA timezone identifiers](https://devblogs.microsoft.com/dotnet/date-time-and-time-zone-enhancements-in-net-6/#time-zone-conversion-apis) (such as `Australia/Sydney`). IANA Timezone support was introduced to .NET 6 in preview 4 to provide improved interoperability on non-Windows platforms.*

# DateTimeOffset example
## Input
```liquid
UTC: {{ 1582967411000 | unix_ms | time_zone: 'yyyy-MM-ddThh:mm:sszzz', 'UTC' }}
EST: {{ 1582967411000 | unix_ms | time_zone: 'yyyy-MM-ddThh:mm:sszzz', 'Eastern Standard Time' }}
```
## Output
```html
UTC: 2020-02-29T09:10:11+00:00
EST: 2020-02-29T04:10:11-05:00
```

# ISO-8601 date-time string example
When a target timezone is not specified, the system timezone is used.
## Input
```liquid
Hawaii: {{ '2020-02-29T12:10:11+00:00' | time_zone: 'Hawaiian Standard Time' }}
```
## Output
```html
Hawaii: 2020-02-29T02:10:11-10:00
```