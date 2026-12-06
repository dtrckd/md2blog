@pqc
@crypto
@tls
@ssh
@security

# Post-quantum crypto: state of knowledge, end of 2026

See also `crypto-pki.md` (RSA / ECC / TLS basics).

## What happened (Dec 2026)

- NSA advisory PP-26-4956: "immediately accelerate" the move to PQC, after AI labs disclosed "recent discoveries" on crypto in use. No algorithm named; agencies say "no immediate and widespread threat".
- The advisory flags as not approved: EdDSA and every curve other than P-384 / P-521. It does not call out RSA.
- Rumour (Menezes, Drake, relayed by Guillemet, Buterin), unconfirmed: classical attack on elliptic curves in `2^(n/3)` instead of `2^(n/2)`.
    - P-256 / X25519 / Ed25519 / secp256k1: 128 -> ~85 bits. Est. $1.5-15B per key on ASICs: nation-state only.
    - P-384: ~128 bits, only if the attack really is `n/3`. A sub-exponential variant (`L[1/2]`) is also whispered: then nobody knows.
    - Pairing curves are worse: bn254 was already ~78 bits, bls12-381 (255-bit order) "no longer comfortably safe".
- Gotcha: "RSA is breaking, move to Ed25519 / ECDSA" is the wrong direction. The new result hits curves, not factoring.

## Algorithm status

| Algorithm                          | Quantum-safe | Status end 2026                               |
|------------------------------------|--------------|-----------------------------------------------|
| AES-256, SHA-384/512, HMAC         | yes          | fine (Grover only halves the bits)            |
| ML-KEM-768/1024 (FIPS 203)         | yes          | target for key exchange                       |
| ML-DSA-44/65/87 (FIPS 204)         | yes          | target for signatures                         |
| LMS / XMSS (SP 800-208)            | yes          | firmware / software signing only (stateful)   |
| X25519MLKEM768 (hybrid)            | yes          | deploy now; safe while either half holds      |
| RSA >= 3072                        | no           | stopgap, untouched by the curve rumour        |
| P-384 / P-521                      | no           | stopgap, less sure than RSA                   |
| RSA-2048                           | no           | below CNSA 1.0 minimum, legacy only           |
| P-256, X25519, Ed25519, secp256k1  | no           | move off                                      |
| RSA-1024, SHA-1, DSA               | no           | broken regardless                             |

CNSA 2.0 (NSA target): ML-KEM-1024, ML-DSA-87, AES-256, SHA-384/512, LMS/XMSS. CNSA 1.0 (interim): RSA/DH >= 3072, P-384, SHA-384.

## Principles

- Confidentiality first: traffic recorded today is decrypted later -> PQ key exchange now.
- Signatures can wait a little: no retroactive forgery, but rotate to ML-DSA before the attack exists. Long-lived roots (firmware, private PKI, SSH keys) first.
- Symmetric beats asymmetric when issuer == verifier (HMAC token, shared webhook secret, pinned hash).
- Short-lived credentials and automated certs = cheap rotation when the crypto changes again.
- Inventory before fixing: key exchange, signatures, certs, firmware/update validation.

## Audit

    ssh -Q key; ssh -Q kex                                  # local support (mldsa, mlkem)
    ssh-keyscan -p 22 HOST | ssh-keygen -lf -                # host key types and sizes
    ssh -vv HOST true 2>&1 | grep -E "kex: (algorithm|host key)|KEX algorithms"
    for f in ~/.ssh/*.pub; do ssh-keygen -lf $f; done       # user keys

    openssl s_client -connect HOST:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep "Negotiated TLS1.3 group"
    openssl s_client -connect HOST:443 -showcerts </dev/null 2>/dev/null | grep -E "s:|a:PKEY"   # leaf + chain keys
    openssl list -tls-groups                                # needs OpenSSL >= 3.5 for MLKEM groups

    rg -n -i "rsa|ecdsa|ed25519|RS256|ES256|EdDSA|InsecureSkipVerify|sha1" --type go

## Harden

**TLS (nginx, OpenSSL >= 3.5)**

    ssl_protocols TLSv1.3;
    ssl_ecdh_curve X25519MLKEM768:secp384r1;    # hybrid first; SecP384r1MLKEM1024 exists but browsers skip it

    certbot --nginx --key-type ecdsa --elliptic-curve secp384r1 -d example.org   # default ecdsa = P-256

- Go >= 1.24 (so recent Caddy) offers X25519MLKEM768 by default: just update. (from memory, check with the audit line)
- No public CA issues ML-DSA certs yet, afaik: P-384 leaf is the stopgap.
- Never `curl -k` / `validate_certs: false` / `InsecureSkipVerify`.

**SSH**

    # /etc/ssh/sshd_config
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512
    HostKey /etc/ssh/ssh_host_rsa_key           # RSA >= 3072; drop the ecdsa / ed25519 HostKey lines

    ssh-keygen -t mldsa44-ed25519 -f ~/.ssh/id_mldsa      # needs OpenSSH >= 10.6 on both ends
    ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa4096        # stopgap for older servers

- `mlkem768x25519-sha256` is the default kex since OpenSSH 10.0; restricting the list only removes classical fallbacks.
- Pin host keys in `known_hosts`; no trust-on-first-use in automation (`accept_hostkey`).

**Tokens / webhooks**

- JWT: HS256/HS512 with a 32-byte random secret when the same service signs and verifies. Else RSA >= 3072. Not ES256 / EdDSA.
- Webhook signed with a weak provider key (e.g. RSA-1024 + SHA-1): add a shared secret (constant-time compare) + source IP allowlist.

**Releases / updates**

    sha384sum release.zip                       # pin in the deploy repo, verify before unpack (ansible get_url checksum:)

    openssl genpkey -algorithm ML-DSA-87 -out sign.pem && openssl pkey -in sign.pem -pubout -out sign.pub
    openssl pkeyutl -sign -inkey sign.pem -in release.zip -out release.sig
    openssl pkeyutl -verify -pubin -inkey sign.pub -in release.zip -sigfile release.sig

**Email**

- DKIM: RSA >= 2048, no PQ option yet afaik. Not ed25519.

**Secrets hygiene (exploitable today, no new math needed)**

- No private key in git unencrypted (`ansible-vault`), files `0600`.

## Order of work

1. Anything exploitable today: leaked keys, disabled cert checks, RSA-1024 / SHA-1.
2. PQ key exchange everywhere (TLS, SSH), including internal service-to-service links.
3. Replace asymmetric with symmetric where one party holds both ends.
4. Move 256-bit curves to RSA >= 3072 / P-384, then to ML-DSA as tooling lands.

## Sources

- NSA advisory: https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
- F. Valsorda, "What to Make of the NSA Advisory": https://words.filippo.io/nsa-advisory/
- G. Rauch, "The eye of a cryptographic storm": https://x.com/rauchg/status/2128588951602811012
- C. Guillemet on the `2^(n/3)` rumour: https://x.com/P3b7_/status/2129152247799947571
- V. Buterin on bn254 / bls12-381 (quoted note, link not kept)
