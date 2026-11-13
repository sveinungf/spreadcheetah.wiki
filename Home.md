## Getting started
`Spreadsheet.CreateNewAsync` is the starting point for creating an XLSX file. It can write to any writable `Stream`, such as a memory stream, a file stream, or for example a stream to a blob in Azure Blob storage. Note that this library can only create new spreadsheet files, it can not open existing or append rows to an existing file.

The method takes an optional `SpreadCheetahOptions` parameter. See more details about that [here](https://github.com/sveinungf/spreadcheetah/wiki/SpreadCheetahOptions).

`Spreadsheet.CreateNewAsync` returns an instance of `Spreadsheet`, which contains methods for adding data into a spreadsheet. Note that the class is not thread safe, meaning that a single `Spreadsheet` instance should not be accessed concurrently from multiple threads.

`Spreadsheet` instances are stateful and works in a forward-only manner. Calling `StartWorksheetAsync` starts the first worksheet, and subsequent calls to `AddRowAsync` adds rows into that worksheet. Calling `StartWorksheetAsync` again on the same instance starts the second worksheet, and calls to `AddRowAsync` will now add rows into the second worksheet. The forward-only manner means that there is no way to go back to a previously added worksheet or a previously added row, but the advantage of this approach is that the memory footprint can be kept low.


## Supported spreadsheet functionality

Cell data types
- `string`
- `int`, `long`
- `float`, `double`, `decimal`
- `bool`
- `DateTime`

Cell styling ([wiki page](https://github.com/sveinungf/spreadcheetah/wiki/Styling#cell-styling))
- Alignment (horizontal/vertical, wrapping text, indentation)
- Borders
- Fill color
- Fonts (font name, size, color, bold, italic, underline, strikethrough)
- Number format (custom or standard)

Default styling ([wiki page](https://github.com/sveinungf/spreadcheetah/wiki/Styling#default-styling))
- Column and row styles
- Global default font

Worksheet options
- Setting column width
- Setting row height
- Freezing columns and rows
- Hiding columns and rows
- Hiding gridlines
- Hiding worksheets
- Auto filter
- Tab color

Data validations for
- Decimal
- Integer
- DateTime
- Text length
- Values from a list
- Values from a range of cells

Conditional formatting ([wiki page](https://github.com/sveinungf/spreadcheetah/wiki/Conditional-formatting))
- Unique values
- Duplicate values
- Comparison against numeric value (e.g. GreaterThan, LessThan, etc.)
- Comparison against numeric range (e.g. Between, NotBetween)
- Comparison against average value (e.g. AboveAverage, BelowAverage, etc.)
- Matching formula

Other
- Formulas (A1 or R1C1 notation)
- [Merging cells](https://github.com/sveinungf/spreadcheetah/wiki/Merging-cells)
- [Row grouping](https://github.com/sveinungf/spreadcheetah/wiki/Row-grouping)
- Column grouping
- Plain-text notes (formerly called "comments" in earlier versions of Excel)
- [Tables](https://github.com/sveinungf/spreadcheetah/wiki/Tables)
- [Adding embedded images](https://github.com/sveinungf/spreadcheetah/wiki/Adding-an-embedded-image)

\
Something missing? New features will be prioritized from the list of issues: https://github.com/sveinungf/spreadcheetah/issues