The message flags are contained in a bitfield within the header. This is a long, in which each bit represents a specific flag.
Most of these will make more sense later, but we'll go ahead and present them here to establish a frame of reference for the rest of the discussion.
Flags marked as "unidentified" or "unknown" in the table below are outside the realm of the author's knowledge (which is not by any means absolute). 


| Flags         | Name           | Alt Name  | Description |
| ------------- |:--------------:|:---------:| ----------- |
| 0x00000001    | Negotiate Unicode | NTLMSSP_NEGOTIATE_UNICODE | Indicates that Unicode strings are supported for use in security buffer data. |
| 0x00000002    | Negotiate OEM | NTLMSSP_NEGOTIATE_OEM | Indicates that OEM strings are supported for use in security buffer data. |
| 0x00000004    | Request Target | NTLMSSP_REQUEST_TARGET | A **TargetName** field of the **CHALLENGE_MESSAGE** MUST be supplied. |
| 0x00000010    | Negotiate SIGN | NTLMSSP_NEGOTIATE_SIGN | Requests session key negotiation for message signatures. |
| 0x00000020    | Negotiate SEAL | NTLMSSP_NEGOTIATE_SEAL | Requests session key negotiation for message confidentiality. |
| 0x00000040    | Negotiate Datagram Style | NTLMSSP_NEGOTIATE_DATAGRAM | Requests connectionless authentication. |
| 0x00000080    | Negotiate LM Key | NTLMSSP_NEGOTIATE_LM_KEY | Requests LM session key computation for signing and sealing authenticated communications. |
| 0x00000100    | Negotiate Netware | NTLMSSP_NEGOTIATE_NETWARE |  |
| 0x00000200    | Negotiate NTLM | NTLMSSP_NEGOTIATE_NTLM | Requests usage of the NTLM v1 session security protocol. |
| 0x00000400    | Negotiate NT Key Only | NTLMSSP_NEGOTIATE_NT_ONLY | Requests only NT session key computation for signing and sealing authenticated communications. |
| 0x00000800    | Negotiate Anonymous | NTLMSSP_NEGOTIATE_ANONYMOUS | The connection SHOULD be anonymous. |
| 0x00001000    | Negotiate Domain Supplied | NTLMSSP_NEGOTIATE_OEM_DOMAIN_SUPPLIED | The domain name is provided. |
| 0x00002000    | Negotiate Workstation Supplied | NTLMSSP_NEGOTIATE_OEM_WORKSTATION_SUPPLIED | The workstation name is provided. |
| 0x00004000    | Negotiate Local Call | NTLMSSP_NEGOTIATE_LOCAL_CALL | Server and client are on the same machine. |
| 0x00008000    | Negotiate Always Sign | NTLMSSP_NEGOTIATE_ALWAYS_SIGN | Requests the presence of a signature block on all messages. |
| 0x00010000    | Target Type Domain | NTLMSSP_TARGET_TYPE_DOMAIN | **TargetName** MUST be a domain name in the TargetName field of the **CHALLENGE_MESSAGE**. |
| 0x00020000    | Target Type Server | NTLMSSP_TARGET_TYPE_SERVER | **TargetName** MUST be a server name in the TargetName field of the **CHALLENGE_MESSAGE**. |
| 0x00040000    | Target Type Share | NTLMSSP_TARGET_TYPE_SHARE | **TargetName** MUST be a share name in the TargetName field of the **CHALLENGE_MESSAGE**. |
| 0x00080000    | Negotiate Extended Session Security | NTLMSSP_NEGOTIATE_EXTENDED_SESSIONSECURITY | Requests usage of the NTLM v1 session security protocol **WITH Extended session security**. |
| 0x00100000    | Negotiate Identify | NTLMSSP_NEGOTIATE_IDENTIFY | Requests an identify level token. |
| 0x00100000    | Request Accept Response | NTLMSSP_NEGOTIATE_ACCEPT |  |
| 0x00200000    | Request Non-NT Session Key | NTLMSSP_REQUEST_NON_NT_SESSION_KEY | Requests a key generation based on the user's password. |
| 0x00400000    | Negotiate Target Info | NTLMSSP_NEGOTIATE_TARGET_INFO | Indicates that the **TargetInfo** fields in the **CHALLENGE_MESSAGE** are populated. |
| 0x02000000    | Negotiate Version | NTLMSSP_NEGOTIATE_VERSION | Requests the protocol version number. |
| 0x20000000    | Negotiate 128 | NTLMSSP_NEGOTIATE_128 | Requests 128-bit session key negotiation. |
| 0x40000000    | Negotiate Key Exchange | NTLMSSP_NEGOTIATE_KEY_EXCH  | Requests an explicit key exchange. |
| 0x80000000    | Negotiate 56 | NTLMSSP_NEGOTIATE_56 | Requests 56-bit encryption. |