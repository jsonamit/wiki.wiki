# ### Get date by time zone

`private static TimeZoneInfo India_Standard_Time = TimeZoneInfo.FindSystemTimeZoneById("India Standard Time");`

`var timeZoneInfo = TimeZoneInfo.FindSystemTimeZoneById("India Standard Time");`
`var now = TimeZoneInfo.ConvertTimeFromUtc(DateTime.UtcNow, timeZoneInfo);`

`now.ToString("yyyy-MM-dd")`