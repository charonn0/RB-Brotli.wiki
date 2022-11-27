# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[BrotliStream](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream).Create

## Method Signatures
```realbasic
 Shared Function Create(OutputStream As FolderItem, Quality As Int32 = Brotli.BROTLI_DEFAULT_QUALITY, Overwrite As Boolean = False) As Brotli.BrotliStream
 Shared Function Create(OutputStream As Writeable,  Quality As Int32 = Brotli.BROTLI_DEFAULT_QUALITY) As Brotli.BrotliStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OutputStream|`Writeable`, `FolderItem`|Compressed output will be written to this object|
|Quality|Int32|Optional. The compression level for the stream. Valid levels are `0`(fast) to `11`(best)|
|Overwrite|Boolean|Optional. If `True`, the `OutputStream` FolderItem is overwritten if it exists.|

## Return value
A new instance of BrotliStream.

## Remarks
Creates a new Brotli stream for writing. Compressed data will be written to the `OutputStream` object. On error an exception will be raised.

## Example
This example demonstrates how to use the `BrotliStream.Open` and `BrotliStream.Create` shared methods in concert with the built-in `BinaryStream` class to read and write a gzip-compressed text file on the user's desktop.

```realbasic
Dim outfile As FolderItem = SpecialFolder.Desktop.Child("hello.txt.gz")
Dim filestream As BinaryStream
Dim brstream As BrotliStream

' Create the file and then the compression stream
filestream = BinaryStream.Create(outfile)
brstream = BrotliStream.Create(filestream)
For i As Integer = 0 To 9
  brstream.Write("This text will be compressed using gzip!")
Next
brstream.Close()
filestream.Close()

' Open the file and then the decompression stream
filestream = BinaryStream.Open(outfile)
brstream = BrotliStream.Open(filestream)
Dim s As String
Do Until brstream.EOF
  s = brstream.Read(1024 * 64)
Loop
brstream.Close
filestream.Close

MsgBox(s)
```

## See also
* [BrotliStream.Write](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Write)
* [BrotliStream.Open](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Open)

