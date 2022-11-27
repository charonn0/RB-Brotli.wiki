# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).[BrotliStream](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream).Constructor

## Method Signatures
```realbasic
 // General purpose constructors
 Sub Constructor(Source As BinaryStream, Quality As Int32 = Brotli.BROTLI_DEFAULT_QUALITY)
 Sub Constructor(Source As MemoryBlock,  Quality As Int32 = Brotli.BROTLI_DEFAULT_QUALITY)

 // Constructors available to subclasses
 Protected Sub Constructor(Engine As Brotli.Decoder, Source As Readable)
 Protected Sub Constructor(Engine As Brotli.Encoder, Destination As Writeable)
```

## Parameters
#### `Constructor(MemoryBlock or BinaryStream, Int32)`
|Name|Type|Comment|
|----|----|-------|
|Source|`MemoryBlock`, `BinaryStream`|A zero-length MemoryBlock or BinaryStream to use for output, or a >0 length MemoryBlock or BinaryStream to use for input|
|Quality|`Int32`|Optional. The compression level for the output. Valid levels are `0`(fast) to `11`(best)|

#### `Protected Constructor(Brotli.Encoder, Writeable)`
|Name|Type|Comment|
|----|----|-------|
|Engine|[Encoder](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Encoder)|An instance of `Encoder` that is ready to receive uncompressed input.|
|Destination|Writeable|The stream to which compressed output will be written.|

#### `Protected Constructor(Brotli.Decoder, Readable)`
|Name|Type|Comment|
|----|----|-------|
|Engine|[Decoder](https://github.com/charonn0/RB-Brotli/wiki/Brotli.Decoder)|An instance of `Decoder` that is ready to receive compressed input.|
|Source|Readable|The stream from which compressed input is to be read.|

## Remarks
Constructs a BrotliStream from the `Source` MemoryBlock or BinaryStream. If the `Source` as a MemoryBlock has a `Size` of zero, or as a BinaryStream its `Length` is equal to its `Position`, then compressed data will be written to the `Source`; otherwise, the `Source` will be used as input to be decompressed.

### Protected constructors
The protected constructors are for advanced users with special cases. If that's not you then you probably want the [BrotliStream.Create](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Create) and [BrotliStream.Open](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Open) shared methods instead.

To use the protected constructors create a custom subclass of `BrotliStream` and use the [Super](http://docs.xojo.com/Super) keyword (i.e. `Super.Constructor()`). 

## Example
This example creates a BrotliStream from a zero-length MemoryBlock and writes(compresses) as string into it, then it creates a second BrotliStream for reading the compressed string:

```realbasic
  Dim data As New MemoryBlock(0)
  Dim br As New BrotliStream(data)
  br.Write("Hello, world!")
  br.Close
  br = New Brotli.BrotliStream(data)
  MsgBox(br.Read(data.Size))
```
