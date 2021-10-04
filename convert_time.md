Converts a UNIX Epoch timestamp in milliseconds, or a date-time value into a target time-zone.

Supported inputs are similar to the Date format, except a UNIX Epoch timestamp in seconds is not supported. If you need that then pipe date filter output into this filter.

# Local timezone
## Input
```liquid
Local: {{ 1582967411000 | convert_time: 'yyyy-MM-ddThh:mm:sszzz' }}
```
## Output
```html
Local: 2020-02-29T09:10:11+00:00
```

# Specified timezone
## Input
```liquid
EST: {{ 1582967411000 | convert_time: 'yyyy-MM-ddThh:mm:sszzz', 'Eastern Standard Time' }}
```
## Output
```html
EST: 2020-02-29T04:10:11-05:00
```