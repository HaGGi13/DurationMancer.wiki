## Units & Their Aliases

All the following listed units can be prefixed with a minus ('-') to define a negative value.  
It should be noted that the minus sign must be in the first position in the string to be parsed.

| Unit         | Suffixes (case-insensitive)         | Supports Decimals?   |
| ------------ | ----------------------------------- | -------------------- |
| Days         | `d`, `day`, `days`                  | ✅ Yes               |
| Hours        | `h`, `hour`, `hours`                | ✅ Yes               |
| Minutes      | `m`, `min`, `minute`, `minutes`     | ✅ Yes               |
| Seconds      | `s`, `sec`, `second`, `seconds`     | ✅ Yes               |
| Milliseconds | `ms`, `millisecond`, `milliseconds` | ❌ No (integer only) |

## Combination Rules

All units are **optional**, but the order is **fixed** and must be:

```
[-] [ [days] | [hours] | [minutes] | [seconds] | [milliseconds] ]
```

This means any of the following **31 non-empty subsets** (maintaining order) are valid:

| #   | Combination                                     |
| --: | ----------------------------------------------: |
| 1   | days                                            |
| 2   | hours                                           |
| 3   | minutes                                         |
| 4   | seconds                                         |
| 5   | milliseconds                                    |
| 6   | days + hours                                    |
| 7   | days + minutes                                  |
| 8   | days + seconds                                  |
| 9   | days + milliseconds                             |
| 10  | hours + minutes                                 |
| 11  | hours + seconds                                 |
| 12  | hours + milliseconds                            |
| 13  | minutes + seconds                               |
| 14  | minutes + milliseconds                          |
| 15  | seconds + milliseconds                          |
| 16  | days + hours + minutes                          |
| 17  | days + hours + seconds                          |
| 18  | days + hours + milliseconds                     |
| 19  | days + minutes + seconds                        |
| 20  | days + minutes + milliseconds                   |
| 21  | days + seconds + milliseconds                   |
| 22  | hours + minutes + seconds                       |
| 23  | hours + minutes + milliseconds                  |
| 24  | hours + seconds + milliseconds                  |
| 25  | minutes + seconds + milliseconds                |
| 26  | days + hours + minutes + seconds                |
| 27  | days + hours + minutes + milliseconds           |
| 28  | days + hours + seconds + milliseconds           |
| 29  | days + minutes + seconds + milliseconds         |
| 30  | hours + minutes + seconds + milliseconds        |
| 31  | days + hours + minutes + seconds + milliseconds |

## Spacing Rules

- Space between the **number and unit suffix** is optional: `3s` and `3 s` are both valid.
- Components are separated by **one or more whitespace** characters.

## Additional Notes

- **Fractional values** (e.g. `3.5s`, `1.25d`) are allowed for days, hours, minutes, and seconds — they "unroll" into smaller units (e.g. `3.5s` → 3 seconds + 500 milliseconds).
- **Values can roll over** into larger units (e.g. `65s` → 1 minute 5 seconds, `25h` → 1 day 1 hour).
- **Milliseconds only accept integers** — `2.5ms` is invalid.
- The input is **case-insensitive** (`3S`, `3 Hours`, `5 MIN` all work).
- **Negative** values (e.g. `-3s`, `-2h 30min 5s`)
