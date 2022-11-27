# [Brotli](https://github.com/charonn0/RB-zlib/wiki/Brotli).CodecOption

## Enumeration
```realbasic
Protected Enum CodecOption
    Mode=0
    Quality=1
    LGWIN=2
    LGBLOCK=3
    DisableLiteralContextModeling=4
    SizeHint=5
    DisableRingBufferRealloc=0
```

## Remarks
These are the supported option types for [Codec.SetParam](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Codec.SetParam).

|CodecOption|Use in|Comment|
|----|-----|-------|
|`Mode`|Compression only|Tune the encoder for a specific input type.|
|`Quality`|Compression only|The compression level.|
|`LGWIN`|Compression only|Recommended sliding window size.|
|`LGBLOCK`|Compression only|Recommended input block size.|
|`DisableLiteralContextModeling`|Compression only|Toggle literal context modeling.|
|`SizeHint`|Compression only|Estimated total size of the data to be encoded.|
|`DisableRingBufferRealloc`|Decompression only|Disable "canny" ring buffer allocation strategy.|
