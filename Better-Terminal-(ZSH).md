**Time Required:** 3 minutes

**Prerequesites:** MacOS, git, curl

## TL;DR

1. Install ZSH: `brew install zsh zsh-completions`
2. Set ZSH as default: `chsh -s $(which zsh)`
2. Install Oh My ZSH `$ sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`
3. In your terminal, hit ⌘i, select `Homebrew`

This will give you more customizability and shortcuts like (`gcm` for `git checkout master`, `ga` for `git add`, etc.) and a lot more functionality like better autocompleting and substring search history.

### Further instructions, customization, and help

[Oh My ZSH](https://github.com/robbyrussell/oh-my-zsh)

[Installing ZSH](https://github.com/robbyrussell/oh-my-zsh/wiki/Installing-ZSH)

To customize more, edit your ~/.zshrc file (has instructions in it). 
It is probably hidden so you can't see it in your visual file navigator, but you can edit it with nano. Use `nano ~/.zshrc`, then use your keyboard to edit the file, and then close and save by hitting ^X (control x), y, then enter.