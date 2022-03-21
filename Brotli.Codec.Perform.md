# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[Codec](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Codec).Deflate

## Method Signature
```xojo 
 Function Perform(ReadFrom As Readable, WriteTo As Writeable, Operation As Brotli.Operation, ReadCount As Integer = -1) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ReadFrom|[`Readable`](http://docs.xojo.com/index.php/Readable)|The stream from which to read uncompressed data.|
|WriteTo|[`Writeable`](http://docs.xojo.com/index.php/Writeable)|The stream to which compressed data will be written.|
|Operation|[`Operation`](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Operation)|The operation to be performed.|
|ReadCount|`Integer`|Optional. If specified, the number of bytes to read from `ReadFrom`.|


## Remarks
Processes bytes from `ReadFrom` into the codec, and writes any bytes that were emitted to `WriteTo`. If `ReadCount` is specified then exactly `ReadCount` input bytes are read; otherwise input bytes will continue to be read until `ReadFrom.EOF=True`. Any unprocessed portion of the input is retained by the compressor until a subsequent call to this method.

`Perform` does not necessarily consume data immediately. The "sliding window" determines the size of the compression buffer, and the size of the compression buffer determines how many input bytes have to be consumed in order to emit one or more output bytes.
