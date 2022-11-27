# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[BrotliStream](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream).EOF

## Method Signature
```realbasic 
 Function EOF() As Boolean
```

## Return value
Returns `True` if the compressed stream has no more data. If the stream is not opened for reading/decompression then this method will always return `False`.

## See also
* [BrotliStream.Read](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Read)