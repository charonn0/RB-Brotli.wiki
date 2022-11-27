# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[BrotliStream](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream).BufferedReading

## Property declaration
```realbasic 
 Dim BufferedReading As Boolean
 ```

## Remarks
When `False`, [BrotliStream.Read(Count)](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Read) will read `Count` **compressed** bytes and return zero or more (possibly _a lot_ more) **decompressed** bytes. The decompressor will emit zero bytes if no output can be generated without further input; users should continue reading until [`EOF=True`](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.EOF) even if zero bytes are returned.

When `True` (default), `BrotliStream.Read(Count)` will return either exactly `Count` **decompressed** bytes, buffering any leftovers in memory until the next call to `BrotliStream.Read(Count)`; or, fewer than `Count` bytes if there is not enough bytes left to read from the stream.

## See also
* [BrotliStream.Lookahead](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Lookahead)