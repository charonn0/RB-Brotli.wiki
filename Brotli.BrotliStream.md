# [Brotli](https://github.com/charonn0/RB-Brotli/wiki/Brotli).BrotliStream

## Class Declaration
```xojo
 Global Class BrotliStream
 Implements Readable,Writeable
```

## Remarks
A BrotliStream is a Brotli-compressed data stream.

Instances of BrotliStream can be created directly from a `BinaryStream` or `MemoryBlock` by passing it to the `Constructor()` method, or from other kinds of objects through the `Open()` and `Create()` shared methods.

A BrotliStream has a reference to a `Writeable` object to which all compressed output is ultimately written; this is the "output stream". Another reference is held to a `Readable` object which is the ultimate source for all compressed input; this is the "input stream". Typically, when compressing you only specify the output stream and when decompressing only the input stream.

This class implements the [Readable](http://docs.xojo.com/index.php/Readable) and [Writeable](http://docs.xojo.com/index.php/Writeable) class interfaces.

## Methods
* [Close](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Close)
* [Constructor](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Constructor)
* [EOF](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.EOF)
* [Flush](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Flush)
* [Lookahead](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Lookahead)
* [Read](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Read)
* [ReadError](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.ReadError)
* [Reset](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Reset)
* [Write](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Write)
* [WriteError](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.WriteError)

## Properties
* [BufferedReading As Boolean](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.BufferedReading)
* [Decoder As Decoder](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Decoder)
* [Encoder As Encoder](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Encoder)
* [IsReadable As Boolean](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.IsReadable)
* [IsWriteable As Boolean](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.IsWriteable)
* [LastError As Int32](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.LastError)
* [Quality As Int32](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Quality)

## Shared Methods
* [Create](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Create)
* [Open](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Open)

## Example
This example creates an in-memory compression stream by calling [Constructor(MemoryBlock)](https://github.com/charonn0/RB-Brotli/wiki/Brotli.BrotliStream.Constructor), and writes some data that will be compressed using Brotli compression:

```xojo
  Dim output As New MemoryBlock(0)
  Dim compressor As New BrotliStream(output)
  compressor.Write("Hello, world!")
  compressor.Close
```
