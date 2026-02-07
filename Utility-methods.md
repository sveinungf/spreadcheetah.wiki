The `SpreadsheetUtility` class provides convenience methods for working with spreadsheet column names and numbers. All methods are static and thread-safe.

### Column number to name

There are cases where you might want to convert a column number (e.g. `1`) to a column name (e.g. `"A"`). The utility class contains two methods for doing this:
- `string GetColumnName(int columnNumber)`
- `bool TryGetColumnNameUtf8(int columnNumber, Span<byte> destination, out int bytesWritten)`

The first method is the easiest to use, and returns a `string`. The second method can be used to avoid any allocations by writing the result as UTF-8 into an existing `Span<byte>`.

Both methods take a 1-based column number. Here are some examples of column numbers and the resulting column names:

| Column number | Column name |
|--------------|--------|
| 1            | "A"    |
| 26           | "Z"    |
| 27           | "AA"   |
| 52           | "AZ"   |
| 53           | "BA"   |

An exception is thrown if the column number is less than 1 or greater than the maximum allowed columns (16384).


### Column name to number

The utility class also contains a methods for doing the opposite, converting column names into column numbers:
- `bool TryParseColumnName(ReadOnlySpan<char> columnName, out int columnNumber)`

The column name can be of type `string` or `ReadOnlySpan<char>`. Column names are case-sensitive and must be uppercase letters (`A-Z`). The method returns `false` if the column name is not valid.
