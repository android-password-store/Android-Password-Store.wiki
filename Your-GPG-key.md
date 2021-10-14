## Export your gpg private key

* Get your pass script gpg id(s) ie: `cat ~/.password-store/.gpg-id`
* You can also get a full ids list using `gpg -k`
* Export your private key with

```bash
gpg --export-secret-key [the_id] > keys.asc
```

* Transfer the key to your device

* Import it in [OpenKeychain](https://github.com/open-keychain/open-keychain).
