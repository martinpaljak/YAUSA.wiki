# YAUSA &middot; Yet Another Useful SSH Agent

> [!NOTE]
> The goal of YAUSA is to have a single `$SSH_AUTH_SOCK` in your environment that Just Works<sup>TM</sup> after initial setup and allows you to focus on (and assists you with) _key management_.

`yausa` is a "swiss army knife"-style **SSH agent** and a **command line utility** for working with [compatible SSH agents](https://datatracker.ietf.org/doc/draft-ietf-sshm-ssh-agent/) (including YAUSA itself).

Unlike most other SSH agents, it is designed to **_not_** handle your private keys. Instead, it talks to _other_ (one or more) SSH agents that contain actual keys (and expects _those agents_ to actually talk to dedicated hardware devices like **secure enclaves**, **TPM** chips or **smart cards**).

What YAUSA _does_ is working as an overlay to enhance the use of those hardware backed keys with advanced **routing**, **filtering** and **user consent** assurance of signing requests, and flexible **certificate management**.

> [!TIP]
> Think of it as a "reverse proxy with built-in [Little Snitch](https://www.obdev.at/products/littlesnitch/index.html) and [Let's Encrypt](https://certbot.eff.org/pages/about)", but for (hardware backed) SSH keys.

While opinionated, it aims to be a simple and universal "fire and forget" setup for enhancing the UX of various hardware backed keys on any supported platform (currently Unix), while providing a bunch of meaningful knobs for advanced users to tune their experience. 

It enhances _user experience_ while not providing a (graphical) _user interface_. Instead, it interacts with the user via standard `ssh-askpass` compatible GUI programs, either detected from `$SSH_ASKPASS` or set in [[Configuration]].

> [!NOTE]
> There's a good `ssh-askpass` for macOS with some quality of life improvements done to the upstream here: https://github.com/martinpaljak/ssh-askpass-mac

## Support for OpenSSH key files
> [!IMPORTANT]
> YAUSA does _not_ support working with plaintext private key files in any form _by design_.
> You need use OpenSSH `ssh-agent` as an upstream for YAUSA for plaintext software keys with `ssh-add` to continue working via YAUSA-s `$SSH_AUTH_SOCK`.

Some features of `yausa` only work when talking to the YAUSA agent itself (like OpenSSH `ssh-add` is _de facto_ tightly coupled with OpenSSH `ssh-agent`). But it is designed to not interfere with existing scripts or setups using plaintext keys with `ssh-add`, if set up accordingly.

## Status, future
At this point YAUSA is implemented in Java (21; backportable to 17, but pattern matching in `switch` statements is good for mental health) for rapid prototyping and due to being sufficient in my personal environment (think: [GlobalPlatformPro](https://github.com/martinpaljak/GlobalPlatformPro), [nfc4pc](https://github.com/martinpaljak/nfc4pc) etc). At some point it should be re-written in a "modern language with multi-platform native binaries" for ease of distribution. Rather Go than Rust. Native binaries with GraalVM is not that widely accepted as a "good solution" but will probably happen before a re-write into Go. I have been dogfooding YAUSA for close to a month while developing it, a release will happen soon once some structural organization has been made and some design decisions settled into place as being sufficient. [SSHProvider](https://github.com/martinpaljak/java-ssh-provider) together with the underlying `yausa-common` library will be released first.

# IMPORTANT CLARIFICATION
YAUSA is an acronym inspired by (and pronounced like) the line from timeless disco track [Dance, Dance, Dance by Chic](https://www.youtube.com/watch?v=7T08NtkokeQ#t=6m53s) and has nothing to do with the once great country on the northern shore of the Gulf of Mexico.

[![Made in Estonia](https://img.shields.io/badge/Made_in-Estonia-0072CE)](https://estonia.ee)
