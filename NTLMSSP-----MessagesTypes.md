The MessageType field **MUST** take one of the values from the following list:

| Name | Value | Meaning |
| ---- | ----- | ------ |
| NtLmInitial | 0x00000000 | The message is an INITIAL_MESSAGE. (SAMBA) |
| NtLmNegotiate | 0x00000001 | The message is a NEGOTIATE_MESSAGE. |
| NtLmChallenge | 0x00000002 | The message is a CHALLENGE_MESSAGE. |
| NtLmAuthenticate | 0x00000003 | The message is an AUTHENTICATE_MESSAGE. |
| NtLmUnknown | 0x00000004 | The message is an UNKNOWN_MESSAGE. (SAMBA) |
| NtLmDone | 0x00000005 | The message is an DONE_MESSAGE. (SAMBA) |
> (SAMBA): Samba internal states (Unix) only!