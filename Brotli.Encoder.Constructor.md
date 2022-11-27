# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[Encoder](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Encoder).Constructor

## Method Signature
```realbasic 
 Sub Constructor(Quality As Int32 = Brotli.BROTLI_DEFAULT_QUALITY)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Quality|`Int32`|Optional. The compression level (`0`-`11`).|

## Remarks
Constructs a new Encoder. If Brotli is not available at runtime an exception will be raised.
