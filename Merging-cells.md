You can merge a rectangular range of cells so they appear as a single cell in the resulting Excel file. The cell range must be in A1 reference style, for example `A1:C3`.

#### Basic example
```csharp
await using var spreadsheet = await Spreadsheet.CreateNewAsync(stream);
await spreadsheet.StartWorksheetAsync("Sheet 1");

await spreadsheet.AddRowAsync([new Cell("A long report title")]);
spreadsheet.MergeCells("A1:C1");

await spreadsheet.FinishAsync();
```

<img width="358" height="176" alt="image" src="https://github.com/user-attachments/assets/92b71157-38e2-4bb0-bd78-9cca6059c2ee" />


#### Example with alignment
```csharp
await using var spreadsheet = await Spreadsheet.CreateNewAsync(stream);
await spreadsheet.StartWorksheetAsync("Sheet 1");

var centerAlignStyle = new Style
{
    Alignment = new Alignment
    {
        Horizontal = HorizontalAlignment.Center,
        Vertical = VerticalAlignment.Center
    }
};

var centerAlignStyleId = spreadsheet.AddStyle(centerAlignStyle);

await spreadsheet.AddRowAsync([new Cell("Content...", centerAlignStyleId)]);
spreadsheet.MergeCells("A1:C5");

await spreadsheet.FinishAsync();
```

<img width="358" height="175" alt="image" src="https://github.com/user-attachments/assets/6e949c18-db36-496d-a945-940c1d73b3b7" />
<br>
<br>
  

> [!IMPORTANT]
> Only the content of the upper-left cell in the range will appear in the merged cell. Other cell values in the merged range are hidden.

#### Example with hidden cell values
```csharp
await using var spreadsheet = await Spreadsheet.CreateNewAsync(stream);
await spreadsheet.StartWorksheetAsync("Sheet 1");

Cell[] row = [new(1), new(2), new(3), new(4), new(5)];
await spreadsheet.AddRowAsync(row);
spreadsheet.MergeCells("B1:D1");

await spreadsheet.FinishAsync();
```

<img width="504" height="115" alt="image" src="https://github.com/user-attachments/assets/f236a5a0-de14-47d8-934b-cbae960ce58b" />
