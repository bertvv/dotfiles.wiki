# Installation

After logging in:

1. git init
2. git remote add -t \* -f origin https://github.com/bertvv/dotfiles.git
3. git checkout --force master
4. Promptastic setup: [see instructions](https://github.com/bertvv/dotfiles/blob/master/.bash.d/prompt.sh)
    - Warning: Fedora does not have a `python` executable, change the shebang of promptastic.py into `python3`