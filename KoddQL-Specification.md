### Syntax

| Name | Example | Description |
|---|---|---|
| Name | test<br/>\`test with spaces\` | |
| Variable | _test | |
| String | "test" | |
| Number | 1234 | |

| Operators | Name | Description |
| --- | --- | --- |
| -> | Forwarding operator | |
| \|<br/>OR | Union | |
| &<br/>AND | Intersection | |

| Operations | Description |
| --- | --- |
| `table` -> `RESULT` | Returns a SELECT query. |
| `table` AND `tuple` -> `table` | Inserts specified `tuple` into the `table` |
| `table`[] -> DELETE | |