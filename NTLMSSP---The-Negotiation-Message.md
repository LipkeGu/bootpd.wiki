The **NEGOTIATE_MESSAGE** defines an NTLM Negotiate message that is sent from the client to the server.
This message allows the client to specify its supported NTLM options to the server. This Message is mostly
Embedded in a Application Message like SMB (Server Message Block).

### The NTLMSSP Informations are

| Offset | Description | Type | Content |
| ------ | ----------- | ------- |  ------- |
| 0 | Signature | ASCII String | "NTLMSSP\0" (0x4E544C4D53535000) |
| 8 | MessageType | uint32 | 0x01000000 |
| 12 | [Negotiation Flags](https://github.com/LipkeGu/bootpd/wiki/NTLMSSP---Negotiation-Flags) | uint32 (LE) | 0x178608A0 |
> Offsets are **RELATED** from the **start** of the "NTLMSSP\0" string.

### Example of a embedded NTLMSSP Negotiate Message

The Message in this REAL Example is embedded in a Application Message Protocol.
In this Example the Offsets are shifted by 8 bytes. This means that the NTLMSSP Packet starts in this Example at Offset 8

```
814E454720000000 - 4E544C4D5353500001000000178608A0 - .NEG ... - NTLMSSP..........
```
| Offset | Description | Type | Content |
| ------ | ----------- | ------- |  ------- |
| 0 | Application Info | uint8 | 0x814E4547 |
| 4 | The Length of the embedded NTLMSSP Packet | uint32 | 0x20000000 |
| 8 | Signature | ASCII String | "NTLMSSP\0" (0x4E544C4D53535000) |
| 16 | MessageType | uint32 | 0x01000000 |
| 24 | [Negotiation Flags](https://github.com/LipkeGu/bootpd/wiki/NTLMSSP---Negotiation-Flags) | uint32 (LE) | 0x178608A0 |