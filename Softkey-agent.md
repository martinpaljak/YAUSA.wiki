> [!CAUTION]
> Softkey support is solely for testing & debugging purposes. Please don't use it for anything else.

For testing purposes YAUSA _does_ support playing with plaintext software keys.

```
yausa -A /tmp/softkey --softkey 14079d09cce2e24cf3b38bb32b30d7fd144e3bf7e7fdb645b21b73f977d766a5
```

This will create an agent, listening on `/tmp/softkey`, with a single `ecdsa-sha2-nistp256` key that allows all operations.

## Environment variables
- `$YAUSA_FIDO_COUNTER` - if set to a value greater than zero, will be used as FIDO counter and incremented on each signature. Default is counter value of 0 ("no counter available")
- `$YAUSA_FIDO_DOMAIN` - set this to a domain or string (OpenSSH defaults to `ssh:`) to report a `sk-ecdsa-sha2-nistp256@openssh.com` key and generate `sk-ecdsa-sha2-nistp256@openssh.com` signatures (raw FIDO/CTAP2)
- `$YAUSA_FIDO_ORIGIN` - set this to an origin (`https://example.com`) to report a `sk-ecdsa-sha2-nistp256@openssh.com` key and generate `webauthn-sk-ecdsa-sha2-nistp256@openssh.com` signatures (WebAuthn FIDO)
- `$YAUSA_FIDO_CONFIRM` - set this to `true` to trigger `$SSH_ASKPASS` with a confirmation before signing