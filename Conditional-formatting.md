Conditional formatting can be used to automatically apply a style based on the cell's value or a criteria. A conditional format rule must be added to a cell range to take effect. The cell range must be in A1 reference style, for example `A1:C3`.

For now only "unique values" rules are supported. More types of rules will be added in the future.

### Basic example
```csharp
await using var outputStream = File.Create("conditional-formatting.xlsx");
await using var spreadsheet = await Spreadsheet.CreateNewAsync(outputStream);

await spreadsheet.StartWorksheetAsync("Sheet");

var style = new ConditionalFormatStyle { Fill = { Color = Color.Yellow } };
var rule = ConditionalFormatRule.UniqueValues().WithStyle(style);

const string cellRange = "A1:E1";
spreadsheet.AddConditionalFormatRule(cellRange, rule);

DataCell[] row = [new(1), new(2), new(3), new(3), new(1)];
await spreadsheet.AddRowAsync(row);

await spreadsheet.FinishAsync(Token);
```

#### Result
<img width="450" height="132" alt="image" src="https://github.com/user-attachments/assets/e67edaae-0d53-4744-9bc6-6a57d3eb688b" />
