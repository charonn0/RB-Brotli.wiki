# [Brotli](https://github.com/charonn0/RB-zlib/wiki/Brotli).Operation

## Enumeration
```xojo
Protected Enum Operation
    Process
    Flush
    Finish
    EmitMetaData
```

## Remarks
These are the possible operations that can be used when calling [Codec.Perform](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Codec.Perform).

|Operation|Use in|Comment|
|----|-----|-------|
|`Process`|Compression or decompression|Process more input data and/or emit all available output data.|
|`Flush`|Compression only|Emit all available output data.|
|`Finish`|Compression only|Emit all remaining output data and end the stream.|
|`EmitMetaData`|Compression only|Emit a custom metadata block.|
