## Getting started
`Spreadsheet.CreateNewAsync` is the starting point for creating an XLSX file. It can write to any writable `Stream`, such as a memory stream, a file stream, or for example a stream to a blob in Azure Blob storage. Note that this library can only create new spreadsheet files, it can not open existing or append rows to an existing file.

The method takes an optional `SpreadCheetahOptions` parameter which has the following properties:
- `CompressionLevel` - An XLSX file is actually a ZIP archive, and this property sets the level of compression when creating the archive. Defaults to `Fastest`. It can be set to `Optimal` to create files with smaller size, at the cost of throughput.
- `DefaultDateTimeFormat` - The default cell format used for `DateTime` cells. Note that this must be an Excel number format, either a built-in format, or a custom format (see e.g. https://www.ablebits.com/office-addins-blog/custom-excel-number-format/). Defaults to `yyyy\-mm\-dd\ hh:mm:ss`, which is equivalent to the `yyyy-MM-dd hh:mm:ss` string format in .NET. This property can be set to `null` if you don't need a default cell format for `DateTime` cells.
- `DefaultFont` - The default font name and size. If not set, the default is Calibri with size 11.
- `WriteCellReferenceAttributes` - Cells are written as XML elements inside the XLSX file. These XML elements can have an optional attribute that contains information about the cell reference. This attribute is optional according to the Open XML specification, and by default these attributes will not be written. However, some readers expect cells to have this attribute, such as Microsoft's Excel ADO OleDb provider, and Microsoft's Spreadsheet Compare tool. Enabling this option can increase compatibility with those readers, but at the cost of a performance impact.

Instances of `SpreadCheetahOptions` don't contain any state, so an instance can be reused for calls to `Spreadsheet.CreateNewAsync`.

`Spreadsheet.CreateNewAsync` returns an instance of `Spreadsheet`, which contains methods for adding data into a spreadsheet. The class is not thread safe, meaning that a single `Spreadsheet` instance should not be accessed concurrently from multiple threads.

`Spreadsheet` instances are stateful and works in a forward-only manner. Calling `StartWorksheetAsync` starts the first worksheet, and subsequent calls to `AddRowAsync` adds rows into that worksheet. Calling `StartWorksheetAsync` again on the same instance starts the second worksheet, and calls to `AddRowAsync` will now add rows into the second worksheet. The forward-only manner means that there is no way to go back to a previously added worksheet or a previously added row, but the advantage of this approach is that the memory footprint can be kept low.


## Supported spreadsheet functionality

Cell data types
- `string`
- `int`, `long`
- `float`, `double`, `decimal`
- `bool`
- `DateTime`

Cell styling
- Alignment (horizontal/vertical, wrapping text, indentation)
- Borders
- Fill color
- Fonts (font name, size, color, bold, italic, underline, strikethrough)
- Number format (custom or standard)

Default styling
- Column and row styles
- Global default font

Worksheet options
- Setting column width
- Setting row height
- Freezing columns and rows
- Hiding columns
- Hiding gridlines
- Hiding worksheets
- Auto filter

Data validations for
- Decimal
- Integer
- DateTime
- Text length
- Values from a list
- Values from a range of cells

Other
- Formulas
- [Merging cells](https://github.com/sveinungf/spreadcheetah/wiki/Merging-cells)
- Plain-text notes (formerly called "comments" in earlier versions of Excel)
- [Tables](https://github.com/sveinungf/spreadcheetah/wiki/Tables)
- [Adding embedded images](https://github.com/sveinungf/spreadcheetah/wiki/Adding-an-embedded-image)

\
Something missing? New features will be prioritized from the list of issues: https://github.com/sveinungf/spreadcheetah/issues