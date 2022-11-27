# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[BrotliStream](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream).Open

## Method Signatures
```realbasic 
 Shared Function Open(InputStream As FolderItem) As Brotli.BrotliStream
 Shared Function Open(InputStream As Readable) As Brotli.BrotliStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InputStream|Readable, FolderItem|The file or stream to decompress from.|

## Return value
A new instance of BrotliStream.

## Remarks
Opens a compressed file or readable stream for decompression. On error an exception will be raised.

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
* [BrotliStream.Read](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Read)
* [BrotliStream.Create](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Create)
