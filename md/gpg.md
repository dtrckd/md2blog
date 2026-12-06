@gpg
@pgp
@thunderbird

**Check a signature**

download the signature and import the signer's public key

    wget ...xxx.asc
    gpg --import signer-pubkey.asc   # or: gpg --recv-keys <KEYID>

check the signature against the content

    gpg --verify xxx.asc xxx.tar.bz2


**Encrypt a file/password (mutt case)**

generate a new pair of keys (email `myemail@gpg.fr`)

    gpg --gen-key

Encrypt the secret file

    gpg -r myemail@gpg.fr -e ~/.mutt/password

In mutt decrypt the file with

    source "gpg -d ~/.mutt/password.gpg |"


**Backup / export keys**

    gpg --export-secret-keys --armor > pgp-private-keys.asc   # own keys (secret + public)
    gpg --export --armor > pgp-public-keys.asc                # whole public keyring (contacts)
    gpg --export-ownertrust > pgp-ownertrust.asc              # trust db, gpg-only

Restore

    gpg --import pgp-private-keys.asc pgp-public-keys.asc
    gpg --import-ownertrust pgp-ownertrust.asc


**Inspect an .asc file without importing**

    head -1 file.asc                      # BEGIN PGP PRIVATE KEY BLOCK / PUBLIC KEY BLOCK
    gpg --show-keys --with-fingerprint file.asc
    gpg --list-packets file.asc | grep -e 'secret key packet' -e protected   # real secret material?

`sec#` in `--show-keys` output doesn't mean a stub; check `--list-packets` (`gnu-dummy` = stub, `protected` = real key).

Keys present in A but not in B

    for f in A.asc B.asc; do gpg --show-keys --with-colons $f | awk -F: '$1=="fpr"{print $10}' | sort -u > /tmp/$f.fpr; done
    comm -23 /tmp/A.asc.fpr /tmp/B.asc.fpr


**Import into Thunderbird**

- Own key: Account Settings > End-to-End Encryption > Add Key > Import existing OpenPGP key > `pgp-private-keys.asc` (asks passphrase)
- Contacts: Tools > OpenPGP Key Manager > File > Import Public Key(s) From File > `pgp-public-keys.asc`
- ownertrust is not usable by Thunderbird.


**Extend an expired key**

    gpg --quick-set-expire <FPR> 2y          # primary key
    gpg --quick-set-expire <FPR> 2y '*'      # all subkeys
    gpg --export-secret-keys --armor <FPR> > key.asc   # re-export, then re-import in Thunderbird
