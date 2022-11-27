# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[Encoder](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Encoder).BlockSize

## Property declaration
```realbasic 
 Dim BlockSize As UInt32
 ```

## Remarks
Gets and sets the recommended input block size. The encoder may reduce this value, e.g. if input is much smaller than input block size.

Range is from `BROTLI_MIN_INPUT_BLOCK_BITS` to `BROTLI_MAX_INPUT_BLOCK_BITS`. Bigger input block size allows better compression, but consumes more memory. 