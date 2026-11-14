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

### Attackers
"Assume that every message passes through an attacker." - Dolev and Yao, 1983
![[Pasted image 20261114133613.png]]
- **passive** - reads and records all messages. Computes with anything it's learned, monitors traffic
- **active** - can ALSO block, replace, replay, inject messages. Claim to be the sender
- ISPs can be **active network attackers** e.g. Vodafone

### Symmetric Encryption
- re-use same key to decrypt
- *plaintext/m* - message itself
- *ciphertext/c* - encrypted message
![[Pasted image 20261114142124.png]]