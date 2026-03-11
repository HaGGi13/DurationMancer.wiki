## Format

```
[-][d.]HH:mm:ss[.fff]
```

## Components

| Component       | Notation | Required?          | Constraints                                       |
| --------------- | -------- | ------------------ | ------------------------------------------------- |
| _Negative sign_ | `-`      | ❌ Optional prefix | Defines that the value provided is negative.      |
| Days            | `d.`     | ❌ Optional prefix | Any non-negative integer (`\d+`), followed by `.` |
| Hours           | `HH`     | ✅ Required        | `00`–`23` (2-digit, leading zero required)        |
| Minutes         | `mm`     | ✅ Required        | `00`–`59` (2-digit, leading zero required)        |
| Seconds         | `ss`     | ✅ Required        | `00`–`59` (2-digit, leading zero required)        |
| Milliseconds    | `.fff`   | ❌ Optional suffix | `.` followed by 0–3 digits                        |

## All Valid Combinations (4 total)

| #   | Form              | Example           |
| --- | ----------------- | ----------------- |
| 1   | `HH:mm:ss`        | `01:30:45`        |
| 2   | `-HH:mm:ss`       | `-01:30:45`       |
| 3   | `HH:mm:ss.fff`    | `01:30:45.500`    |
| 4   | `-HH:mm:ss.fff`   | `-01:30:45.500`   |
| 5   | `d.HH:mm:ss`      | `2.01:30:45`      |
| 6   | `-d.HH:mm:ss`     | `-2.01:30:45`     |
| 7   | `d.HH:mm:ss.fff`  | `1.23:45:56.789`  |
| 8   | `-d.HH:mm:ss.fff` | `-1.23:45:56.789` |

## Constraints & Edge Cases

- **Days** can be any integer length: `0.`, `1.`, `00.`, `365.` are all valid prefixes.
- **Hours** are strictly `00`–`23` — values like `24:00:00` or `25:00:00` are **rejected** (no roll-over, unlike the human-readable format).
- **Minutes and seconds** are strictly `00`–`59` — values like `00:60:00` or `00:00:60` are **rejected**.
- **Milliseconds** accept 0 to 3 digits after the dot: `.5`, `.50`, `.500` are all valid; `.0001` (4+ digits) is **rejected**.
- There are **no spaces** allowed anywhere in the standard format.
- **No decimals** in any component — all parts are integers.
- The format `HH:mm` (without seconds) is **not supported** — the seconds component is mandatory.
- **Negative** values are defined by a prefixed minus (`-`)
