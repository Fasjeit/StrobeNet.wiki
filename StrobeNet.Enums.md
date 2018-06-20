## `Operation`

Strobe operation type
```csharp
public enum StrobeNet.Enums.Operation
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Ad | Authenticate Additional Data | 
| `1` | Key | Insert a key into the state | 
| `2` | Prf | Hash current state | 
| `3` | SendClr | Send data in cleartext | 
| `4` | RecvClr | Receive data in cleartext | 
| `5` | SendEnc | Encrypt plaintext | 
| `6` | RecvEnc | Decrypt some received ciphertext | 
| `7` | SendMac | Produce an authentication tag | 
| `8` | RecvMac | Verify a received authentication tag | 
| `9` | Ratchet | Introduce forward secrecy in a protocol. | 


