# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[BrotliStream](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream).Flush

## Method Signature
```realbasic 
 Private Sub Flush() Implements Writeable.Flush
 Sub Flush(Operation As Brotli.Operation)
```

## Remarks
Flushes the compression stream according to the [`Operation`](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Operation) parameter. If called on the `Writeable` interface then `Operation.Flush` is used as the `Operation` parameter.

## See also
* [BrotliStream.Write](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Write)