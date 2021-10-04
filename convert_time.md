Converts a UNIX Epoch timestamp in milliseconds, or a date-time value into a target time-zone.

## Input
```liquid
UTC: {{ 1582967411000 | convert_time: 'yyyy-MM-ddThh:mm:sszzz' }}
EST: {{ 1582967411000 | convert_time: 'yyyy-MM-ddThh:mm:sszzz', 'Eastern Standard Time' }}
```
## Output
```html
UTC: 2020-02-29T09:10:11+00:00
EST: 2020-02-29T04:10:11-05:00
```