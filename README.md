# Hsu-Myat-Noe-

## Git signing key configuration

If you meant Git's config key, the correct key name is lowercase:

```bash
git config --global user.signingkey <YOUR_GPG_OR_SSH_KEY_ID>
```

You can verify it with:

```bash
git config --global --get user.signingkey
```
