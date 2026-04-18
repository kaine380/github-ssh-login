# GitHub SSH Login

Set up and verify SSH access to GitHub on a local machine.

## What it does

- Checks local Git identity and SSH state
- Creates or reuses an `ed25519` SSH key
- Trusts GitHub's host key
- Verifies access with `ssh -T git@github.com`

## When to use it

Use this skill when you want this computer to log in to GitHub over SSH, or when `ssh -T git@github.com` fails with host key or authentication issues.

## Typical flow

1. Check `git config --global --get user.name` and `git config --global --get user.email`.
2. Check whether `~/.ssh/id_ed25519` exists and whether `ssh-add -l` already shows a key.
3. Add GitHub's host key to `~/.ssh/known_hosts` if needed.
4. Run `ssh -T git@github.com`.

## Success signal

The login is working when GitHub replies with:

`Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.`
