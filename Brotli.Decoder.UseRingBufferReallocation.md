# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[Decoder](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Decoder).UseRingBufferReallocation

## Property declaration
```realbasic 
 Dim UseRingBufferReallocation As Boolean
 ```

## Remarks
Gets and sets whether the "canny" ring buffer allocation strategy is used internally. The ring buffer is allocated according to window size, despite the real size of the content.