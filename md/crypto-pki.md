@crypto
@tls
@ssh
@security

**RSA: why factoring breaks it**

Trapdoor: `p × q = n` is easy; recovering `p, q` from `n` is infeasible (2048-bit).

    encrypt: c = m^e mod n        # (n, e) public
    decrypt: m = c^d mod n        # d secret
    e·d ≡ 1 mod φ(n),  φ(n) = (p-1)(q-1)

Know `p, q` -> `φ(n)` -> `d`. Knowing `n, φ(n)` also yields `p, q`: breaking RSA by key recovery = factoring.

Toy: `p=5 q=11 n=55 φ=40 e=3 d=27`; `2^3 mod 55 = 8`; `8^27 mod 55 = 2`.

ECC / DH rely on discrete log, not factoring. Shor (quantum) breaks both -> post-quantum (lattices).

**Key pair: two directions**

| Operation  | With        | Undone/checked with | Purpose         |
|------------|-------------|---------------------|-----------------|
| Encryption | public key  | private key         | confidentiality |
| Signature  | private key | public key          | authenticity    |

**Hybrid encryption (real-world streams)**

Never encrypt bytes independently (= substitution cipher, frequency analysis; RSA on 256 values = brute force).

| Layer      | Algorithm             | Role                         | When            |
|------------|-----------------------|------------------------------|-----------------|
| Asymmetric | ECDH / RSA / ECDSA    | agree on key, prove identity | once/session    |
| Symmetric  | AES-GCM / ChaCha20    | encrypt data                 | every byte      |

    keystream  = AES(key, nonce||0), AES(key, nonce||1), ...
    ciphertext = plaintext XOR keystream     # + auth tag (GCM/Poly1305)

Nonce: same message twice -> different ciphertext. Tag: detects tampering.

**TLS 1.3 handshake**

1. Ephemeral Diffie-Hellman: each side sends `g^a mod p`; both compute same `g^ab`, never transmitted.
2. Server signs handshake with cert private key; client verifies with cert public key (identity, not decryption).
3. Symmetric keys derived from shared secret, used both directions.

Forward secrecy: server key leak later does not expose past sessions.
Old TLS (<=1.2, RSA kex, removed in 1.3): client encrypted random secret with server public key -> no forward secrecy.

DH analogy: public yellow + secret red -> orange, + secret blue -> green; swap, add own secret -> same brown; can't unmix.

**HTTPS vs SSH: who proves identity**

Encryption keys are ephemeral in both. `~/.ssh` keys = authentication, not encryption.

|                   | HTTPS                     | SSH                                  |
|-------------------|---------------------------|--------------------------------------|
| Encryption keys   | ephemeral, automatic      | ephemeral, automatic                 |
| Server identity   | cert signed by CA         | host key, TOFU (`~/.ssh/known_hosts`)|
| Client identity   | password/cookie (app)     | key pair (`~/.ssh`) or password      |
| Trust distributed | CAs (`/etc/ssl/certs`)    | you, manually                        |

SSH client auth: public key in server `~/.ssh/authorized_keys`; server sends challenge, client signs with private key; private key never leaves.
SSH host keys: `/etc/ssh/ssh_host_*_key`.

Variants: mTLS (client cert in TLS), SSH certificates (SSH CA replaces TOFU/authorized_keys).

**Glossary FR / EN**

| Français                        | English                        |
|---------------------------------|--------------------------------|
| chiffrer / chiffrement          | encrypt / encryption           |
| déchiffrer                      | decrypt                        |
| décrypter (sans la clé)         | crack / break                  |
| message clair / texte en clair  | plaintext                      |
| message chiffré / cryptogramme  | ciphertext                     |
| clé publique / clé privée       | public key / private key       |
| paire de clés                   | key pair                       |
| chiffrement asymétrique         | public-key / asymmetric crypto |
| chiffrement symétrique          | symmetric encryption           |
| chiffrement hybride             | hybrid encryption              |
| factorisation                   | factorization                  |
| nombre premier                  | prime number                   |
| arithmétique modulaire          | modular arithmetic             |
| indicatrice d'Euler             | Euler's totient (φ)            |
| logarithme discret              | discrete logarithm             |
| fonction à sens unique          | one-way function               |
| trappe                          | trapdoor                       |
| échange de clés                 | key exchange                   |
| secret partagé                  | shared secret                  |
| clé de session                  | session key                    |
| clé éphémère                    | ephemeral key                  |
| confidentialité persistante     | forward secrecy                |
| signature numérique             | digital signature              |
| authentification                | authentication                 |
| certificat                      | certificate                    |
| autorité de certification (AC)  | certificate authority (CA)     |
| chiffrement par bloc / par flot | block cipher / stream cipher   |
| flux de clé                     | keystream                      |
| nonce / vecteur d'init. (IV)    | nonce / initialization vector  |
| étiquette d'authentification    | authentication tag             |
| attaque de l'homme du milieu    | man-in-the-middle attack       |
| analyse de fréquences           | frequency analysis             |
| force brute                     | brute force                    |
| empreinte                       | fingerprint                    |
| confiance au premier usage      | trust on first use (TOFU)      |
| post-quantique                  | post-quantum                   |
