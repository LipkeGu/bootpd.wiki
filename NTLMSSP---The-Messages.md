### The "Type 1 Message" (NEGOTIATE)
The **NEGOTIATE_MESSAGE** defines an NTLM Negotiate message that is sent from the client to the server.
This message allows the client to specify its supported NTLM options to the server.

> Offsets are always **RELATED** from the **START** of the "NTLMSSP\0" string.

| Offset | Description | Type | Content |
| ------ | ----------- | ------- |  ------- |
| 0 | Signature | ASCII String | "NTLMSSP\0" (0x4E544C4D53535000) |
| 8 | MessageType | uint32 | 0x01000000 |
| 12 | [Negotiation Flags](https://github.com/LipkeGu/bootpd/wiki/NTLMSSP---Negotiation-Flags) | uint32 (LE) | 0x178608A0 |
| 16 | Supplied Domain (Optional) | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 24 | Supplied Workstation (Optional) | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 32 | OS Version Structure (Optional) | uint8, uint8, uint16, uint32 | [Major], [Minor], [Build], [NTLMSSP Version] |
| ... | ... | ... | ... |

### The "Type 2 Message" (CHALLENGE)
The Type 2 message is sent by the server to the client in response to the client's Type 1 message. It serves to complete the negotiation of options with the client and also provides a challenge to the client.
It may optionally contain information about the authentication target.
