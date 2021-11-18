/*# target
- FIDO2 (Webauthn)
- SSH key by PGP
- Git Signing by PGP
- Github something

# Initialize your Yubikey
- install yubikey manager
  - https://www.yubico.com/support/download/yubikey-manager/
  - ykman command exists at `/Applications/YubiKey\ Manager.app/Contents/MacOS/`
- choose interface
![image](https://user-images.githubusercontent.com/47701149/119863641-bd5bcc00-bf54-11eb-91ef-9fd18358bd59.png)
- reset FIDO2
![image](https://user-images.githubusercontent.com/47701149/119863622-b7fe8180-bf54-11eb-9165-105449620f83.png)
At this point, FIDO2 is ready. You can register your security key on any web services.
- reset the OpenPGP Applet
```
# ykman openpgp reset
```
- gpg menu
  - set gpg PIN
```
gpg/card> passwd
gpg: OpenPGP card no. xxxxxx detected

1 - change PIN
2 - unblock PIN
3 - change Admin PIN
4 - set the Reset Code
Q - quit

Your selection? 1
PIN changed.

1 - change PIN
2 - unblock PIN
3 - change Admin PIN
4 - set the Reset Code
Q - quit

Your selection? 3
PIN changed.

1 - change PIN
2 - unblock PIN
3 - change Admin PIN
4 - set the Reset Code
Q - quit

Your selection? Q

```
  - set key attribute
```

gpg/card> key-attr
Changing card key attribute for: Signature key
Please select what kind of key you want:
   (1) RSA
   (2) ECC
Your selection? 1
What keysize do you want? (2048) 4096
The card will now be re-configured to generate a key of 4096 bits
Changing card key attribute for: Encryption key
Please select what kind of key you want:
   (1) RSA
   (2) ECC
Your selection? 1
What keysize do you want? (2048) 4096
The card will now be re-configured to generate a key of 4096 bits
Changing card key attribute for: Authentication key
Please select what kind of key you want:
   (1) RSA
   (2) ECC
Your selection? 1
What keysize do you want? (2048) 4096
The card will now be re-configured to generate a key of 4096 bits

```
  - generate keys

```
gpg/card> admin
Admin commands are allowed

gpg/card> generate
Make off-card backup of encryption key? (Y/n) n

gpg: Note: keys are already stored on the card!

Replace existing keys? (y/N) y

Please note that the factory settings of the PINs are
   PIN = '123456'     Admin PIN = '12345678'
You should change them using the command --change-pin

Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 0
Key does not expire at all
Is this correct? (y/N) y

GnuPG needs to construct a user ID to identify your key.

Real name: ynary
Email address: ynary@mercari.com
Comment: 
You selected this USER-ID:
    "ynary <ynary@mercari.com>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? O
```



# create PGP key directly on your Yubikey

- install gpg command
```
# brew install gpg
```

#
- 
```
```
[Official Manpage](https://support.yubico.com/hc/en-us/articles/360013790259-Using-Your-YubiKey-with-OpenPGP)
# SSH key by PGP*/