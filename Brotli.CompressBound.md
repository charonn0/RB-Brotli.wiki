# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).CompressBound

## Method Signatures
```realbasic 
 Protected Function CompressBound(DataLength As UInt64) As UInt64
```

## Remarks
Computes the upper bound of the compressed size after deflation of `DataLength` bytes. This allows you to determine the maximum number of bytes that the algorithm *might* produce in a worst-case scenario. 
