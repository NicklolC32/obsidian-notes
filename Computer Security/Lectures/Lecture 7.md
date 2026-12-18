date: 05-10-2026
time: 19:36
topic: Cryptographic Protocols
tags:

# Cryptographic Protocols
- a fixed exchange of *messages* between *principals* 
- e.g. WhatsApp has end-to-end encryption so no one can read their messages apart from senders
- https webpages use TLS (another encryption protocol)
- WPA2 and WPA3 encrypt data between user and wifi router

- Verifpal - create, design protocols
![[Pasted image 20261114132903.png|340]]

> [!NOTE] Verifpal Terms
> "confidentiality?" checks whether a value can be obtained by the receiver
> "authentication?" checks if the message came from the same, single session, replay attacks will fail authentication


### Attackers
"Assume that every message passes through an attacker." - Dolev and Yao, 1983
![[Pasted image 20261114133613.png]]
- **passive** - reads and records all messages. Computes with anything it's learned, monitors traffic
- **active** - can ALSO block, replace, replay, inject messages. Claim to be the sender
- ISPs can be **active network attackers** e.g. Vodafone

### Symmetric Encryption
- re-use same key to decrypt
- **plaintext/m** - message itself
- **ciphertext/c** - encrypted message
- **pre-shared key** - key that they both know and is pre-shared and also **out-of band**, meaning it has been established outside of the realm
![[Pasted image 20261114142124.png]] 
### Perfect Cryptography
DEC(k, ENC(k, m)) - gives m
HASH(x) - there is no way back to x

| attacker has:             | can it get m?:                              |
| ------------------------- | ------------------------------------------- |
| ENC(k, m)                 | no they just get encrypted m                |
| ENC(k, m), k              | yes they have the key to decrypt            |
| ENC(k, m), HASH(k)        | no k can't be retrieved if it's been hashed |
| ENC(k, m), ENC(k2, k), k2 | yes k has been decrypted                    |

### Authenticated Encryption (AEAD)
- encryption plus can detect if a message has been tampered
![[Pasted image 20261114154058.png]]
- k - shared secret key
- n - **nonce**, a number used once. It can be public but must never repeat under the same key
- m - the message
- ad - **associated data**, sealed but not hidden, such as a header. 'nil' if there's none
- ? - will abort the encryption if it detects a seal being tampered

**Replay Attacks**
- attacker captures a legitimate request you send over a network, eg previous messages, then reuses it later


Stream cipher: bit by bit
Block cipher: block by block (block = many bits)