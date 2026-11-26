# dotfiles

## Zed

Set up on a new machine or user account:

```bash
git clone https://github.com/<you>/dotfiles.git ~/dotfiles
mv ~/.config/zed ~/.config/zed.bak 2>/dev/null
mkdir -p ~/.config
ln -s ~/dotfiles/zed ~/.config/zed
```

Sync: `git pull` to get changes, `git commit -am "Update zed" && git push` to share them.
