## `Keccak`

Implementation of KeccakF1600 permutation
```csharp
public static class StrobeNet.Keccak

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | KeccakF1600(`Byte[]&` a, `Int32` nr) | Perform KeccakF1600 permutation | 
| `void` | KeccakF1600(`UInt64[]&` a, `Int32` nr) | Perform KeccakF1600 permutation | 


## `Strobe`

Strobe instance
```csharp
public class StrobeNet.Strobe
    : ICloneable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Ad(`Boolean` meta, `Byte[]` additionalData) | Authenticate Additional Data.  Should be followed by a SendMAc or RecvMac in order to truly work | 
| `Object` | Clone() | Get clone of curent object | 
| `String` | DebugPrintState() | Print current state | 
| `void` | Key(`Byte[]` key) | Insert a key into the state.  Provides forward secrecy. | 
| `Byte[]` | Operate(`Boolean` meta, `Operation` operation, `Byte[]` dataConst, `Int32` length, `Boolean` more) | Operate runs an operation  For operations that only require a length, provide the length via the  length argument. For other operations provide a zero length.  Result is always retrieved through the return value. For boolean results,  check that the first index is 0 for true, 1 for false. | 
| `Byte[]` | Prf(`Int32` outputLen) | PRF provides a hash of all previous operations.  It can also be used to generate random numbers, it is forward secure. | 
| `void` | Ratchet(`Int32` length) | Introduce forward secrecy in a protocol. | 
| `Boolean` | RecvAead(`Byte[]` ciphertext, `Byte[]` ad, `Byte[]&` plaintext) | Decrypt data and authenticate additional data  It is similar to AES-GCM. | 
| `Byte[]` | RecvClr(`Boolean` meta, `Byte[]` cleartext) | Receive data in cleartext | 
| `Byte[]` | RecvEncUnauthenticated(`Boolean` meta, `Byte[]` ciphertext) | Decrypt some received ciphertext.  it should be followed by RecvMac in order to protect its integrity | 
| `Boolean` | RecvMac(`Boolean` meta, `Byte[]` mac) | Verify a received authentication tag. | 
| `Byte[]` | SendAead(`Byte[]` plaintext, `Byte[]` ad) | Encrypt data and authenticate additional data | 
| `Byte[]` | SendClr(`Boolean` meta, `Byte[]` cleartext) | Send data in cleartext | 
| `Byte[]` | SendEncUnauthenticated(`Boolean` meta, `Byte[]` plaintext) | Encrypt plaintext.  Should be followed by SendMac in order to protect its integrity | 
| `Byte[]` | SendMac(`Boolean` meta, `Int32` outputLength) | Produce an authentication tag. | 


