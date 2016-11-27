### The "Type 1 Message" (NEGOTIATE)
The **NEGOTIATE_MESSAGE** defines an NTLM Negotiate message that is sent from the client to the server.
This message allows the client to specify its supported NTLM options to the server.

> Offsets are always **RELATED** from the **START** of the "NTLMSSP\0" string.

| Offset | Description | Type | Content |
| ------ | ----------- | ------- |  ------- |
| 0 | Signature | ASCII String | "NTLMSSP\0" (0x4E544C4D53535000) |
| 8 | [Message Type](https://github.com/LipkeGu/bootpd/wiki/NTLMSSP-----MessagesTypes) | uint32 | 0x01000000 |
| 12 | [Negotiation Flags](https://github.com/LipkeGu/bootpd/wiki/NTLMSSP---Negotiation-Flags) | uint32 (LE) | 0x178608A0 |
| 16 | Supplied Domain (Optional) | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 24 | Supplied Workstation (Optional) | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 32 | OS Version Structure (Optional) | uint8, uint8, uint16, uint32 | [Major], [Minor], [Build], [NTLMSSP Version] |
| 32 (40) | start of data block |  |  |

### The "Type 2 Message" (CHALLENGE)
The Type 2 message is sent by the server to the client in response to the client's Type 1 message. It serves to complete the negotiation of options with the client and also provides a challenge to the client.
It may optionally contain information about the authentication target.

| Offset | Description | Type | Content |
| ------ | ----------- | ------- |  ------- |
| 0 | Signature | ASCII String | "NTLMSSP\0" (0x4E544C4D53535000) |
| 8 | [Message Type](https://github.com/LipkeGu/bootpd/wiki/NTLMSSP-----MessagesTypes) | uint32 | 0x02000000 |
| 12 | Target Name | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 20 | [Negotiation Flags](https://github.com/LipkeGu/bootpd/wiki/NTLMSSP---Negotiation-Flags) | uint32 (LE) | 0x178608A0 |
| 24 | Challenge | uint64 | 0xabcdef0123456789 |
| 32 | Context | uint64 | 0x0000000000000000 |
| 40 | Target Information (optional) | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 48 | OS Version Structure (Optional) | uint8, uint8, uint16, uint32 | [Major], [Minor], [Build], [NTLMSSP Version] |
| 56 | Target Name | UTF16 String | "D.O.M.A.I.N." |
| 32 (48) (56) | start of data block |  |  |

### The "Type 3 Message" (AUTHENTICATE)
The Type 3 message is the final step in authentication. This message contains the client's responses to the Type 2 challenge, which demonstrate that the client has knowledge of the account password without sending the password directly. The Type 3 message also indicates the authentication target (domain or server name) and username of the authenticating account, as well as the client workstation name.

| Offset | Description | Type | Content |
| ------ | ----------- | ------- |  ------- |
| 0 | Signature | ASCII String | "NTLMSSP\0" (0x4E544C4D53535000) |
| 8 | [Message Type](https://github.com/LipkeGu/bootpd/wiki/NTLMSSP-----MessagesTypes) | uint32 | 0x02000000 |
| 12 | LM/LMv2 Response | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 20 | NTLM/NTLMv2 Response | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 28 | Target Name | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 36 | User Name | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 44 | Workstation Name | uint16, uint16, uint32 | [Length], [MaxLength], [Offset] |
| 52 | Session Key (optional) | uint8, uint8, uint16, uint32 | [Major], [Minor], [Build], [NTLMSSP Version] |
| 60 | [Negotiation Flags](https://github.com/LipkeGu/bootpd/wiki/NTLMSSP---Negotiation-Flags) | uint32 (LE) | 0x178608A0 |
| 64 | OS Version Structure (Optional) | uint8, uint8, uint16, uint32 | [Major], [Minor], [Build], [NTLMSSP Version] |
| 52 (64) (72) | start of data block |  |  |
