## Better Terminal (ZSH)

**Time Required:** 3 minutes

**Prerequisites:** MacOS, git, curl

### TL;DR

1. Install ZSH: `brew install zsh zsh-completions`
2. Set ZSH as default: `chsh -s $(which zsh)`
2. Install Oh My ZSH `$ sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`
3. In your terminal, hit ⌘i, select Homebrew

This will give you more customizability and shortcuts like (`gcm` for `git checkout master`, `ga` for `git add`, etc.) and a lot more functionality like better autocompletion and substring search history.

### Further instructions, customization, and help

[Oh My ZSH](https://github.com/robbyrussell/oh-my-zsh)

[Installing ZSH](https://github.com/robbyrussell/oh-my-zsh/wiki/Installing-ZSH)

To customize more, edit your ~/.zshrc file (has instructions in it). 
It is probably hidden so you can't see it in your visual file navigator, but you can edit it with nano. Use `nano ~/.zshrc`, then use your keyboard to edit the file, and then close and save by hitting ^X (control x), y, then enter.

## Disabling Preview Mode in VSCode

**Time Required:** 2 minutes

**Prerequisites:** VSCode

### About Preview Mode

Preview Mode is a feature in VSCode, and the default mode for any file you open. Files in Preview Mode cannot be edited, and only one can be open at the same time. This window will be replaced when you open a new Preview Mode window, and it will change to editing mode if you edit it (or press save). Tabs in Preview Mode are in italics.

If this is something you don't want (e.g. you want every file you open to be in a new tab automatically), then there is a way to disable it.

### Instructions

1. In VSCode, go to your settings and make sure you're in `User Settings`.
2. Search `preview` and uncheck the setting `Enable Preview`.

## Auto Import in VSCode

**Time Required:** 30 seconds

**Prerequisites:** VSCode

### About AutoImport

Automatically finds, parses and provides code actions and code completion for all available imports.

### Instructions

1. In VSCode, go to the Extensions Tab and search `Auto Import`.
2. Install the first result.
3. Hit `Reload` to quickly refresh VSCode (won't delete anything unsaved).

[[images/auto_import.png]]