# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).Encode

## Method Signature
```realbasic
 Protected Function Encode(Buffer As MemoryBlock, Quality As Int32 = Brotli.BROTLI_DEFAULT_QUALITY, Mode As Brotli.EncoderMode = Brotli.EncoderMode.Default) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Buffer|MemoryBlock|The data to be decompressed|
|Quality|Int32|Optional. If specified, the compression level to use(0-11).|
|Mode|[EncoderMode](https://github.com/charonn0/RB-Brotli/wiki/Brotli.EncoderMode)|Optional. If specified, the compression mode to use.|

## Return value
The compressed data.

## Remarks
Compresses the passed MemoryBlock. 

## See also
* [Brotli.Decode](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Decode)