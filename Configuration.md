> [!NOTE]
> - The default location of the configuration file is `~/.yausa/yausa.conf` or the file specified in `$YAUSA_CONF`
> - It will be read by default when YAUSA starts, unless `-C`/`--no-config` is specified.
> - A different configuration file can be specified with `-c`/`--config`.

The format of the configuration file is YAML. All sections are optional.

## `agent`
This section configures the overall behaviour and parameters of the agent.
- `socket`: path to the socket where this agent listens on. Optional, defaults is `~/.yausa/agent.sock`. This is can be overridden by the argument to the `-A` command line option.
- `confirm`: true/false, if sign operations should be confirmed independent of the upstream agent. Optional, default is `false`. Specifying `--confirm` CLI option with no key fingerprints enables overall confirmation mode.
- `greedy`: if `true`, connections to upstream agents are kept open, if `false`, they are released after every client session to _this_ agent. Optional, default is `false`.
- `rename`: if `true`, comments for keys in this agent will be prefixed with the upstream's name/number. Optional, default is `false`.
- `reload`: if `true`, changes to the configuration file are monitored and fresh configuration file used for new clients. Optional, default is `false`.

## `askpass`
This section configures the interaction with a `ssh-askpass` program, which the agent uses to interact with the user.
- `path`: path to a ssh-askpass program to use. Defaults to `$SSH_ASKPASS` environment variable. The agent will refuse to run if it is configured to require confirmation of operations but askpass is not found/configured.
- `timeout`: how long to wait for user interaction (confirmation) via askpass progam, before the request is cancelled and automatically rejected. Leaving this unset or specifying `0` will wait forever, setting it to any other number (up to 3600) will wait that many seconds.

## `certificates`
Settings to control how this agent discovers and stores certificates.
- `path`: path to the folder where certificates are read from and persisted to (if configured so). Defaults to `~/.yausa/certificates` (optional)
- `persist`: set to `true` if certificates loaded with `SSH_AGENTC_ADD_IDENTITY` extension `any-cert@hardssh.com` should be persisted to the directory specified by `path`. Default is `false`, which means certificates are kept in memory and will be lost when the agent restarts.
- `confirm`: `true` if adding and removing certificates should be confirmed by the user, if the certificates are persisted to the filesystem (`persist` is `true`). Default is `false`.
- `monitor`: if set to `true` if the directory set with `path` should be monitored for file creation/removal when `persist` is `true` while the agent is running. Default is `false`. Adding and removing certificates will be confirmed by the user if `confirm` is `true`
- `cleanup`: set to `false` to not automatically remove expired certificates. Default is `true`.
## `upstreams`
Configures the upstream ssh-agents that provide access to keys in hardware. The agent will not start if there are no upstreams configured.
- `path`: path to the upstream agent socket. Can contain environment variables in the form of `${ENVNAME}`. Required. Equivalent of `-u`/`--upstream` command line option.
- `name`: friendly name for the upstream. Will be prefixed to key comments if `rename` is true in `agent` section. Default is `#<number>` where `<number>` is the index of the upstream in list of configured upstreams.
- `confirm`: set to `true` if operations with this upstream should be confirmed by the user. Default is `false`.

## `keys`
Configured override options for individual keys. These options have the highest precedence when deciding if and how a key should behave via this agent. This list is also used by the `yausa` utility to give human-readable names to keys when listing keys and certificates.

- `key`: the SHA256 fingerprint of the key. Required.
- `name`: friendly name for the key. Will be used by `yausa` when displaying keys and the agent as the comment for the key, if set. Optional.
- `confirm`: list (or string, split by comma) of patterns for key operations that must be confirmed.
- `deny`: if set to `true` makes this key disappear - it will not be visible in key list.
- `allow`: list (or string, split by comma) of key operation patterns to match. Default is to allow all operations, this allows to set restrictions.

### Operation patterns
The [patterns](https://man.openbsd.org/ssh_config.5#PATTERNS) that can be used (with wildcards (`*`,`?`) and negation (`!`)) for allowing and confirming operations:

- `sshsig:<namespace>`, for example `sshsig:git` to filter git commit signing. This can conveniently be combined with [SSH confirmations](https://github.com/martinpaljak/YAUSA/wiki/SSH-confirmations) with patterns like `sshsig:confirm:foo:*`.
- `auth:<user>@<host>`, for example `auth:root@*` to filter authenticating as root to any host
- `cert:<principal>`, for example `cert:*.example.com` to confirm all SSH certificate signatures for example.com hosts
- `generic`, matches any unstructured signature requests not detected by above patterns

## `hosts`
> [!WARNING]
> `hosts` is not yet fully implemented/designed

- `path`: path to a file in OpenSSH `known_hosts` format that is used for the `known-hosts-v01@hardssh.com` agent extension. Defaults to `~/.ssh/known_hosts`
- `readonly`: controls if the agent can make updates to the known hosts file. Default is `true` if `path` is not set, `false` otherwise
- `disabled`: set to `true` to disable trust tunneling extension. Default is `false`.

## `allow`
This is a list of SHA256 key fingerprints to allow in this agent instance. If present and non-empty, only these keys will be visible via this agent. This is equivalent to the `--allow` command line option. See also [SSH confirmations](https://github.com/martinpaljak/YAUSA/wiki/SSH-confirmations).

## `deny`
This is a list of SHA256 key fingerprints to remove from the aggregate key list of this agent. This is equivalent to the `--deny` command line option.

## `confirm`
This is a list of SHA256 key fingerprints that require explicit confirmation before use. This is equivalent to the `--confirm` command line option (if given with arguments). See also [SSH confirmations](https://github.com/martinpaljak/YAUSA/wiki/SSH-confirmations).

# Example configuration file
 
```yaml
agent:
  confirm: true # confirm all operations via this agent, unless loosened by more specific directives
  socket: /tmp/temporary # set this to your $SSH_AUTH_SOCK
  reload: true # the configuration file will be reloaded if changed
askpass:
  timeout: 30 # the default askpass program in $SSH_ASKPASS is rejected after 30 seconds
certificates:
  path: ${HOME}/.yausa/temporary # load and save certificates there
  monitor: true # monitor for added and removed certificates
  persist: true # if certificates added to _this_ agent should be persisted
  confirm: true
upstreams:
  - name: secretive # name to use in logs and notifications
    path: /Users/martin/Library/Containers/com.maxgoedjen.Secretive.SecretAgent/Data/socket.ssh # Secretive agent path
    confirm: false # requests to this upstream will not be confirmed
  - name: openssh
    path: ${HOME}/.ssh/agent # path to the OpenSSH ssh-agent socket
keys:
  - key: SHA256:2VvvSHHLB46DWjecnTefD7coL0eRkKI4v/BNGm0pcaI
    confirm: sshsig:*,!sshsig:git # confirm all SSHSIG operations with this key, except Git commit signatures
    allow: !userauth:* # This key can not be used for SSH user authentication
    name: HardSSH user confirmation key # This name will be shown instead of whatever the upstream gives as comment
  - key: SHA256:f1Uzn9hYPSzeJO+Ul2C4mb8Udm8OunxvPOK5xWR0JB0
    confirm: cert:* # confirm all certificate signing operations with this key
    name: HardSSH user CA key # This name will be shown instead of whatever the upstream gives as comment
deny: # the following keys will be invisible via this agent
  - SHA256:UD-mekhFJq5oM1qKMrcXujPdvwQMZmX_HUYLIr2j14A 
```