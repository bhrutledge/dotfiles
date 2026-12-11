# dotfiles

Written with Claude Code.

The files in `src` are linked into `$HOME` with [GNU Stow](https://www.gnu.org/software/stow/). Run it from the repo root, so it reads `.stowrc`:

```sh
brew bundle install --verbose

stow src
```

Stow aborts without changing anything if a file it would link already exists. Move the existing file aside, or into `src` to replace the repo's copy, and run it again.

`.stowrc` sets `--no-folding`, so stow links individual files rather than whole directories like `~/.config`. Untracked files in those directories stay out of the repo.

To add a file from `$HOME`, move it into `src` and restow:

```sh
mv ~/.foo src/.foo
stow src
```

To stop managing a file, replace its link with the file:

```sh
rm ~/.foo
mv src/.foo ~/.foo
```

After pulling changes that add or delete files in `src`, run `stow -R src`. It links new files and removes links to deleted ones.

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
