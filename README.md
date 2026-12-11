# dotfiles

Written with Claude Code.

For a fresh install, create symbolic links in `$HOME` to all files in `src`, with backups of existing files:

```sh
brew bundle install --no-lock --verbose

./install.sh -b
```

To overwrite existing files, replace `-b` with `-f`.

## Machine-specific config

Config that shouldn't be public lives in untracked files in `$HOME`, loaded through these seams:

- `~/.gitconfig.local` is included at the end of `.gitconfig`, so its values win. Git ignores it if it's missing.
- `~/.zshrc.local` is sourced by `.zshrc` if it exists.

Other config, like `~/.config/gh/config.yml`, is just left untracked.

## Commit identity and signing

`.gitconfig` signs commits with `~/.ssh/id_ed25519.pub`, using `~/.ssh/allowed_signers` to verify them locally. Add that key to GitHub as a signing key, and list it in `allowed_signers`:

```sh
echo "brian@bhrutledge.com $(cat ~/.ssh/id_ed25519.pub)" >> ~/.ssh/allowed_signers
```

When `~/.gitconfig.local` sets a different identity, restore the personal one in this repo:

```sh
git config --local user.email brian@bhrutledge.com
git config --local user.signingkey ~/.ssh/id_ed25519.pub
git config --local gpg.format ssh
```

## GitHub CLI

`gh` defaults to HTTPS for git operations when its config is untracked, so set it back to SSH:

```sh
gh config set git_protocol ssh
```
