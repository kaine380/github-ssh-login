---
name: github-ssh-login
description: Set up and verify SSH access to GitHub on a local machine. Use when a user wants to log this computer into GitHub over SSH, confirm the key is loaded, or fix host key verification problems during `ssh -T git@github.com`.
---

# GitHub SSH Login

## Overview

Use this skill when the only goal is to make GitHub SSH authentication work on the local machine. It covers the minimal sequence: check local SSH state, create or reuse an `ed25519` key, trust GitHub's host key, and verify the login with `ssh -T git@github.com`.

## Workflow

1. Check the current state.
   - Run `git config --global --get user.name` and `git config --global --get user.email`.
   - Check for an SSH key with `ls ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub`.
   - Check loaded identities with `ssh-add -l`.
   - Check whether `github.com` is already trusted with `ssh-keygen -F github.com -f ~/.ssh/known_hosts`.

2. Configure Git identity for GitHub.
   - Set `user.name` to the GitHub username.
   - Set `user.email` to the GitHub noreply address when available.
   - Keep the identity consistent with the SSH key comment when possible.

3. Create or load an SSH key.
   - Prefer `ssh-keygen -t ed25519 -C "<email>" -f ~/.ssh/id_ed25519 -N ""`.
   - If the key already exists, reuse it instead of creating a second one.
   - Load the key into the agent with `ssh-add ~/.ssh/id_ed25519`.

4. Trust GitHub's host key.
   - Add GitHub's host key to `~/.ssh/known_hosts` if the first connection fails with `Host key verification failed`.
   - Keep the file permissions restrictive: `chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/known_hosts`.

5. Verify the login.
   - Run `ssh -T git@github.com`.
   - Treat `Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.` as success.
   - If verification fails, inspect the exact error before changing anything else.

## Guardrails

- Do not introduce PAT or HTTPS login flows.
- Do not overwrite an existing SSH key without checking first.
- Do not claim success until `ssh -T git@github.com` returns GitHub's authentication message.
