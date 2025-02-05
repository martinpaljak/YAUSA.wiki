## Configure Git to use SSH keys for signing

> [!NOTE]
> All options can be set either globally (`--global`) or for current repository (`--local`). It is recommended to set options globally and only disable them when not supported by workflows/tooling in a repository.
>
> The most common exception is allowed signers file, which in most cases will vary for different repositories.

1. Make Git use SSH for signing: `git config --global gpg.format ssh`
2. Set up your `allowed_signers` file: use `namespace="git"` as described in [ALLOWED_SIGNERS](https://man.openbsd.org/ssh-keygen.1#ALLOWED_SIGNERS) format documentation
3. Configure the allowed signers (either globally or for current repo): `git config --local gpg.ssh.allowedSignersFile $PWD/allowed_signers`
4. (optional) Make Git show signatures with `git log`: `git config --global log.showSignature true`
   - or manually specify `--show-signature` with `git log`
5. (optional) Make Git sign tags automatically: `git config --global tag.gpgsign true`
   - or manually specify `-s` when creating a tag
6. (optional) Make Git sign all commits automatically `git config --global commit.gpgsign true`
   - or manually specify `-S` with `git commit`

> [!TIP]
> It is practical to store and version the `allowed_signers` file in the Git repository.

## Automatically select the right Git SSH signature key
The classical way to configure the key Git uses for SSH signing (in addition to setting up Git to use SSH for signing in the first place) is to make [`user.signingKey`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-usersigningKey) point to a private plaintext private key or a SSH public key available from the agent.

When working on remote machines or with removable hardware, the available key can not be configured statically, as it depends on the client machine and available keys.

The solution is to select the right key from `$SSH_AUTH_SOCK` at runtime. Since Git version 2.34 (released on 2021-11-15) Git supports [`gpg.ssh.defaultKeyCommand`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-gpgsshdefaultKeyCommand) configuration option.

This is what `yausa --git-key` does:
- based on configured Git `user.email`
- finds the **valid** (not expired) keys allowed for the user in the configured [`gpg.ssh.allowedSignersFile`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-gpgsshallowedSignersFile)
- emits the first matching key from `$SSH_AUTH_SOCK`

## Configure Git to use YAUSA
`git config --global gpg.ssh.defaultKeyCommand "$HOME/.yausa/yausa.sh --git-key"`

This can be enabled both on remote hosts as well as client computer and should be a "fire and forget" configuration. As the list of keys is processed in order, one can specify removable keys before machine-bound keys in `allowed_signers` file, to use a plugged in Yubikey before falling back to Secretive, for example.
