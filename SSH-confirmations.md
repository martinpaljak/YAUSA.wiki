
> [!NOTE]
> This function is intended to be used in non-writable UNIX shell scripts (like when set up with sudo NOPASSWD or executed via OpenSSH `force-command`) for requesting additional self-verifying "sudo-like" challenge-response confirmations from remote users before critical operations.

```shell
yausa --confirm foobar --allow SHA256:imETu6oUAsbvUsZL1z1zYyBVRK0ipdPMAtJHAm7ggSk -o /some/where
```

It will create a `SSHSIG` signature with the namespace `confirm:foobar` over the message `confirm:foobar` via `$SSH_AUTH_SOCK`, verify the resulting signature to match the one in `--allow`, print the ASCII-armored signature to standard output or the file specified with `--output`, and exit with 0 for success or 1 on any errors.

- If no argument is given to `--confirm`, a 6-digit random number is generated (`confirm:123223:%t`).
- If the `--confirm` argument contains `%t` it will be replaced with the current UNIX timestamp.
- `--allow` can be either a fingerprint (of a key or certificate) or a path to `allowed_signers` file.
- Multiple `--allow` options can be specified, the order of options specifies search order.
- The first matching key (or certificate) available from `$SSH_AUTH_SOCK` will be used.
- Pattern matching in `allowed_signers` can be used to further restrict confirmations in a declarative manner (like `namespaces="confirm:reboot:*"`). See also [patterns in `yausa.conf`](https://github.com/martinpaljak/YAUSA/wiki/Configuration#operation-patterns) and [ALLOWED_SIGNERS](https://man.openbsd.org/ssh-keygen.1#ALLOWED_SIGNERS) in `ssh-keygen(1)`.
- `--timeout N` will exit with 1 after N seconds have passed.

> [!TIP]
> The resulting signature file can be stored for "paper trail" purposes.

# Usage example

> [!NOTE]
> The goal is to provide _password-free_ additional authorization for shell scripts. Neater setups would make use of SSH certificates (`HardSSH`), but the principle can be explained with simple SSH keys.

For example, assume there is a script (`/usr/local/bin/service-monitor`) for monitoring a service, which is allowed to be executed with `sudo` by users in `helpdesk` group:

```shell
# /etc/sudoers
Defaults env_keep += SSH_AUTH_SOCK
%helpdesk ALL = (service) NOPASSWD:/usr/local/bin/service-monitor
```

That script can allow querying the service status, but also restarting the service. For restarting with `sudo /usr/local/bin/service-monitor restart`, additional confirmation is required, which is cryptographically validated against the allowed signers list:

```shell
# /usr/local/bin/service-monitor
...
if [ yausa --confirm "service:restart:%t" --allow /etc/service_operators >> /var/log/receipts ]; then
   # do the critical operation
   /usr/sbin/service restart
fi
...
```

User gets a request to sign a SSHSIG document with unique namespace (as prompted by YAUSA), tunneled via forwarded SSH agent to the local hardware key:

<img width="552" alt="Screenshot 2025-02-28 at 11 21 41" src="https://github.com/user-attachments/assets/a6c6e37b-081d-4593-8027-a1b0b0524a38" />

which is validated against the allowed signers file in `/etc/service_operators` (that is not modifiable by the invoker):

```shell
# /etc/service_operators

* namespaces="confirm:service:*",valid-before="20251231" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBHg00RG83sHBbBmivDApthAk3O1yaFgGokDJHL/vor2
```

and cryptographically verifiable receipt appended to the receipts log:

```shell
$ cat /var/log/receipts
-----BEGIN SSH SIGNATURE-----
U1NIU0lHAAAAAQAAAGgAAAATZWNkc2Etc2hhMi1uaXN0cDI1NgAAAAhuaXN0cDI1NgAAAE
EEuHbDVDyN+K1Y9PNTAg1fvV3koYSS8Ves3cb8bv6bEuBIEGEFh6dfSyX4joYB8G38Kw4J
GxMjArKRv8IZlyG2JgAAACJjb25maXJtOnNlcnZpY2U6cmVzdGFydDoxNzQwNzM0MTYwAA
AAAAAAAAZzaGE1MTIAAABkAAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAABJAAAAIHqaapqo
EmRlsOzc6Huhc8Ru9CeSrInOm72VeqLkHD2pAAAAIQCJudeNSaM+M9Jf+SBugkRsb0gMOz
WC9Oscv2VtA1yBUQ==
-----END SSH SIGNATURE-----
```

Similar setup can be done with `force-command` option in `~/.ssh/authorized_keys`, instead of `sudoers`.


# See also
- https://github.com/jbeverly/pam_ssh_agent_auth
  - PAM is a fragile system, this utility is designed to offer similar benefits with less intrusive approach to the required host configuration.
