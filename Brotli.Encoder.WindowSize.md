# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[Encoder](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Encoder).WindowSize

## Property declaration
```realbasic 
 Dim WindowSize As UInt32
 ```

## Remarks
Gets and sets the recommended sliding LZ77 window size. The encoder may reduce this value, e.g. if input is much smaller than window size.

Range is from `BROTLI_MIN_WINDOW_BITS` to `BROTLI_MAX_WINDOW_BITS`.