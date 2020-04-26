# Useful Commands

## List secret keys

```bash
gpg -k
```

## Delete a private key

```bash
gpg --delete-secret-key "User Name"
```

## Delete a public key

```bash
gpg --delete-key "User Name"
```

## Backup the gpg keys

```bash
gpg2 --export-secret-keys > secret.gpg
```

## Restore the gpg keys

```bash
gpg2 --import secret.gpg
gpg --edit-key <KEY_ID>
gpg>trust
enter '5'
```
