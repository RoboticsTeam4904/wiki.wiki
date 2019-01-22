## Better Terminal (ZSH)

**Time Required:** 3 minutes

**Prerequisites:** MacOS, git, curl

### TL;DR

1. `$ brew install zsh zsh-completions` (install ZSH)
2. `$ chsh -s $(which zsh)` (set ZSH as default)
2. `$ sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"` (install Oh My ZSH)
3. In your terminal, hit ⌘i, select Homebrew (or another theme)

This will give you more customizability and shortcuts like (`gcm` for `git checkout master`, `ga` for `git add`, etc.) and a lot more functionality like better autocompletion and substring search history.

[[images/zsh_example.png | height=300]]

### Further instructions, customization, and help

[Oh My ZSH](https://github.com/robbyrussell/oh-my-zsh)

[Installing ZSH](https://github.com/robbyrussell/oh-my-zsh/wiki/Installing-ZSH)

To customize more, edit your ~/.zshrc file (has instructions in it). 
It is probably hidden so you can't see it in your visual file navigator, but you can edit it with nano. Use `nano ~/.zshrc`, then use your keyboard to edit the file, and then close and save by hitting ^X (control x), y, then enter.

I use `ZSH_THEME="fino"`, and [iTerm2](https://www.iterm2.com).

## Disabling Preview Mode in VSCode

**Time Required:** 2 minutes

**Prerequisites:** VSCode

### About Preview Mode

Preview Mode is a feature in VSCode, and the default mode for any file you open. Files in Preview Mode cannot be edited, and only one can be open at the same time. This window will be replaced when you open a new Preview Mode window, and it will change to editing mode if you edit it (or press save). Tabs in Preview Mode are in italics.

If this is something you don't want (e.g. you want every file you open to be in a new tab automatically), then there is a way to disable it.

### Instructions

1. In VSCode, go to your settings and make sure you're in `User Settings`.
2. Search `preview` and uncheck the setting `Enable Preview`.

## VSCode Extensions

**Time Required:** 15 seconds each

**Prerequisites:** VSCode


### Instructions

1. In VSCode, go to the Extensions Tab and search for the extension (e.g. `Auto Import`).
2. Click `Install` and then `Reload`.

[[images/vscode/search_extensions.png | height=100]]
[[images/vscode/reload_install.png | height=100]]

### Extensions

**Live Share**: Seamlessly edit code with multiple devices on one collaborative session. Highly recommended when multiple people are collaborating on the same file (otherwise just use git).

For additional audio/chat/whiteboard, search for the extension pack.

[[images/vscode/extension_live_share.png | height=100]]

[[https://visualstudio.microsoft.com/wp-content/uploads/2018/11/v2-Edit-Comp_FINAL-optimized840.gif=250x]]

**Auto Import**: Automatically adds imports for classes as you type them, and provides autocompletion for any class or method you might be using.

[[images/vscode/extension_auto_import.png | height=100]]

**GitHub Pull Requests**: Browse, review, and manage GitHub pull requests in VS Code.

[[images/vscode/extension_github_prs.png | height=100]]
[[images/vscode/github_example.png | height=100]]

Make sure to log in to GitHub (appears when you reload).
[[images/vscode/github_instruction.png | height=100]]

**Bracket Pair Colorizer**: Identify matching brackets by color. Customize which characters to match, and which colors to use.

[[images/vscode/extension_brackets.png | height=100]]
[[images/vscode/brackets_example.png | height=100]]


