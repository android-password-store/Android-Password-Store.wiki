# How to backup everything

## Backup

Backup the pass data folder

```bash
cp -r ~/.password-store password-store
```

Backup the gpg keys

```bash
gpg2 --export-secret-keys > secret.gpg
```

## Restore

Restore the pass data folder

```bash
cp -r ~/password-store ~/.password-store
```

Restore the gpg keys

```bash
gpg2 --import secret.gpg
gpg --edit-key <KEY_ID>
gpg>trust
enter '5'
```
