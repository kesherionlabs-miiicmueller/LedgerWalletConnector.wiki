# SSH

The bridge serves an **SSH agent** on the standard Windows pipe
`\\.\pipe\openssh-ssh-agent`, so `ssh` finds it with no configuration. The
private key never leaves the Ledger, and every use needs a button press.

Verified by authenticating to GitHub, and by pushing this repository.

## Your key

`ecdsa-sha2-nistp256`, derived on the device at Ledger's usual SSH path
`44'/535348'/0'/0/0`. That path is deliberate: it is the same key Ledger's own
`agent.py` produces, so an `authorized_keys` entry you already have keeps working.

To see it:

```
C:\Windows\System32\OpenSSH\ssh-add.exe -L
```

Or open the flyout and click the **`ssh key`** row — it shows the fingerprint and
copies the full public key to the clipboard. The key is cached at
`%APPDATA%\LedgerWalletConnector\ssh-key.pub`, so it can be listed and copied
while the device sleeps. Only *signing* needs the Ledger awake.

Because the key comes from your seed at a fixed path, **restoring that seed onto
any Ledger regenerates the same key**. Losing the device does not lose the key.

## Use it with git

Git for Windows ships **its own `ssh`** — an MSYS build that finds agents through
Unix-socket emulation and *cannot see a Windows named pipe*. Point git at
Windows' OpenSSH instead:

```
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

Then `git push`, `git clone` and `git fetch` over SSH ask the Ledger to approve.

If you script it, the equivalent is:

```
$env:GIT_SSH_COMMAND = 'C:/Windows/System32/OpenSSH/ssh.exe -o IdentityAgent=//./pipe/openssh-ssh-agent'
```

Naming the pipe explicitly matters when an inherited `SSH_AUTH_SOCK` (Git Bash
sets one) would otherwise send ssh looking at a socket that holds nothing.

## Add it to GitHub

1. Copy the key (flyout row, or `ssh-add -L`).
2. GitHub → Settings → **SSH and GPG keys** → New SSH key → paste.
3. Test: `C:\Windows\System32\OpenSSH\ssh.exe -T git@github.com`

Expect *"Hi <you>! You've successfully authenticated, but GitHub does not provide
shell access."* — and exit code 1, which is normal there.

## Signing commits

The same key can sign commits, since OpenSSH-format signatures are supported:

```
git config --global gpg.format ssh
git config --global user.signingkey "key::ecdsa-sha2-nistp256 AAAA… "
git config --global commit.gpgsign true
```

Use the full public key line in `user.signingkey`, prefixed with `key::`. Every
commit then needs a button press, which is either excellent discipline or
intolerable depending on your habits.

## If the pipe is taken

Windows ships an "OpenSSH Authentication Agent" service that may already own the
standard pipe. When that happens the bridge serves `\\.\pipe\lwc-ssh-agent`
instead and says so in the log. Either stop that service, or point
`SSH_AUTH_SOCK` at the fallback pipe.
