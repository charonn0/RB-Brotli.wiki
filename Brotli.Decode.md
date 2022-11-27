# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).Decode

## Method Signature
```realbasic
 Protected Function Decode(Buffer As MemoryBlock, Optional DecodedSize As UInt64) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Buffer|MemoryBlock|The data to be decompressed|
|DecodedSize|UInt64|Optional. If specified, the original decompressed size of `Buffer` in bytes.|

## Return value
The decompressed data.

## Remarks
Decompresses the passed MemoryBlock. If the decompressed size is known it may be passed as `DecodedSize`. If `DecodedSize` is not set then the decompression operation will be repeated with progressively larger output buffers until it succeeds.

## See also
* [Brotli.Encode](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Encode)