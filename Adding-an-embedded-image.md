An image must first be embedded into the spreadsheet before it can be used in a worksheet.

To embed an image, call `Spreadsheet.EmbedImageAsync(Stream stream)` with the `Stream` being the source image. This method must be called before the first call to `Spreadsheet.StartWorksheetAsync`. This is to achieve good performance by avoiding the need of keeping another copy of the image in memory. `EmbedImageAsync` streams the image directly into the resulting XLSX file, while also some required metadata about the image is being read. The method returns an `EmbeddedImage` object which is then used later when referencing the image in a worksheet.

To use the image in a worksheet, call `Spreadsheet.AddImage(ImageCanvas canvas, EmbeddedImage image)`. The `ImageCanvas` parameter is used for placement and size of the image. Create an `ImageCanvas` by calling one of its static methods, e.g. `ImageCanvas.OriginalSize("B3")` which would place the image in its original size with its upper left corner at cell B3.

_Note: When running on .NET Framework you might need to call e.g. `ImageCanvas.OriginalSize("B3".AsSpan())` instead._