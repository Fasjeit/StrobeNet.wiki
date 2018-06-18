## `Keccak`

```csharp
public static class StrobeNet.Keccak

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | KeccakF1600(`Byte[]&` a, `Int32` nr) |  | 
| `void` | KeccakF1600(`UInt64[]&` a, `Int32` nr) |  | 
| `UInt64[]` | TransformArray(`Byte[]` input) |  | 
| `Byte[]` | TransformArrayBack(`UInt64[]` input) |  | 


## `Strobe`

```csharp
public class StrobeNet.Strobe
    : ICloneable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `UInt64[]` | GetUint64State | Get current state | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Ad(`Boolean` meta, `Byte[]` additionalData) | Authenticate Additional Data  Should be followed by a Send_MAC or Recv_MAC in order to truly work | 
| `Object` | Clone() | Get clone of curent object | 
| `String` | DebugPrintState() | Print current state | 
| `void` | Key(`Byte[]` key) | Insert a key into the state  Provides forward secrecy. | 
| `Byte[]` | Operate(`Boolean` meta, `String` operation, `Byte[]` dataConst, `Int32` length, `Boolean` more) | Operate runs an operation (see OperationMap for a list of operations).  For operations that only require a length, provide the length via the  length argument with an empty slice []byte{}. For other operations provide  a zero length.  Result is always retrieved through the return value. For boolean results,  check that the first index is 0 for true, 1 for false. | 
| `Byte[]` | Prf(`Int32` outputLen) | PRF provides a hash of all previous operations  It can also be used to generate random numbers, it is forward secure. | 
| `void` | Ratchet(`Int32` length) | Introduce forward secrecy in a protocol. | 
| `Boolean` | RecvAead(`Byte[]` ciphertext, `Byte[]` ad, `Byte[]&` plaintext) | Decrypt data and authenticate additional data  It is similar to AES-GCM. | 
| `Byte[]` | RecvEncUnauthenticated(`Boolean` meta, `Byte[]` ciphertext) | Recv_ENC_unauthenticated is used to decrypt some received ciphertext.  it should be followed by Recv_MAC in order to protect its integrity  `meta` is used for decrypting framing data. | 
| `Boolean` | RecvMac(`Boolean` meta, `Byte[]` mac) | Recv_MAC allows you to verify a received authentication tag. | 
| `Byte[]` | SendAead(`Byte[]` plaintext, `Byte[]` ad) | Encrypt data and authenticate additional data | 
| `Byte[]` | SendClr(`Boolean` meta, `Byte[]` cleartext) | Send data in cleartext | 
| `Byte[]` | SendEncUnauthenticated(`Boolean` meta, `Byte[]` plaintext) | Encrypt plaintext.  Should be followed by Send_MAC in order to protect its integrity | 
| `Byte[]` | SendMac(`Boolean` meta, `Int32` outputLength) | Produce an authentication tag. | 


