The `SpreadsheetUtility` class provides convenience methods for working with spreadsheet column names and numbers. All methods are static and thread-safe.

### `string GetColumnName(int columnNumber)`

This method is useful when you need to convert a column number to a column name, e.g. when you need a cell reference. The method takes a 1-based column number and returns the column name as a `string`.

**Example**

| columnNumber | Result |
|--------------|--------|
| 1            | "A"    |
| 26           | "Z"    |
| 27           | "AA"   |
| 52           | "AZ"   |
| 53           | "BA"   |

An exception is thrown if the column number is less than 1 or greater than the maximum allowed columns (16384).


### `bool TryGetColumnNameUtf8(int columnNumber, Span<byte> destination, out int bytesWritten)`

This method also converts a numeric column index to a column name, but instead of returning a `string` it will write the result as UTF-8 into `Span<byte> destination`. The method returns `false` if `destination` is too small. An exception is thrown if the column number is less than 1 or greater than the maximum allowed columns (16384).


### `bool TryParseColumnName(ReadOnlySpan<char> columnName, out int columnNumber)`

This method is useful when you need to convert a column name to a column number. Column names are case-sensitive and must be uppercase letters (`A-Z`). The method returns `false` if the column name is not valid.

**Example**

| columnName | columnNumber |
|------------|--------------|
| "A"        | 1            |
| "Z"        | 26           |
| "AA"       | 27           |
| "AZ"       | 52           |
| "BA"       | 53           |