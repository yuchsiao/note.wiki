# tmux

.tmux.conf

```sh
unbind C-b
set -g prefix C-a

bind -n M-Left select-pane -L
bind -n M-Right select-pane -R
bind -n M-Up select-pane -U
bind -n M-Down select-pane -D

setw -g monitor-activity on
set -g visual-activity on

set-window-option -g window-status-current-bg colour58
set-window-option -g window-status-current-fg colour7
set-window-option -g window-status-fg colour106
set-window-option -g window-status-bg colour22

#set-option -g mouse-select-window on

#ibind C-x setw synchronize-panes on
#bind -n M-x setw synchronize-panes off
#unbind -n C-x

bind -n C-x source-file ~/.tmux/broadcast-on
bind -n M-x source-file ~/.tmux/broadcast-off

#set -g mouse on

bind C-g source-file ~/.tmux/gpu-box 

set -ag terminal-overrides ',*:cud1=\E[1B'

set-window-option -g automatic-rename off
set-option -g allow-rename off

bind a send-prefix

set -sg escape-time 0

set-option -g history-limit 50000
```

.tmux/boardcast-on
```
setw synchronize-panes on
set -g status-bg colour54
```

.tmux/boardcast-off
```
setw synchronize-panes off
set -g status-bg colour22 
```

.tmux/gpu-box
```
new-window -n "gpu-box"
splitw -h -p 80  
splitw -h -p 80
splitw -h -p 80
splitw -h -p 80
select-layout even-horizontal
 
selectp -t 0 
splitw -v -p 50 
selectp -t 2 
splitw -v -p 50 
selectp -t 4 
splitw -v -p 50 
selectp -t 6 
splitw -v -p 50 
selectp -t 8 
splitw -v -p 50 

send-keys -t 0 "gp01"
send-keys -t 2 "gp02"
send-keys -t 4 "gp03"
send-keys -t 6 "gp04"
send-keys -t 8 "gp05"
send-keys -t 1 "gp06"
send-keys -t 3 "gp07"
send-keys -t 5 "gp08"
send-keys -t 7 "gp09"
send-keys -t 9 "gp10"
```



# vim

.vimrc

```sh
syntax on

set t_Co=256
colorscheme jellybeans

filetype plugin indent on
set tabstop=4
set shiftwidth=4
set expandtab
set backspace=indent,eol,start

set hlsearch
hi Search guibg=Yellow guifg=Black ctermbg=Yellow ctermfg=Black
```

For the jellybeans color theme,

```
mkdir -p ~/.vim/colors
cd ~/.vim/colors
curl -O https://raw.githubusercontent.com/nanotech/jellybeans.vim/master/colors/jellybeans.vim
```

# git

## `.gitconfig`

```sh
[user]
    name = <full name>
    email = <email>
[push]
    default = simple
[core]
    editor = vim
[color]
    diff = auto
    status = auto
    branch = auto
    interactive = auto
    ui = true
    pager = true
[alias]
    lg = lg1
    lg1 = lg1-specific --all
    lg2 = lg2-specific --all
    lg3 = lg3-specific --all

    lg1-specific = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(auto)%d%C(reset)'
    lg2-specific = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset)%C(auto)%d%C(reset)%n''          %C(white)%s%C(reset) %C(dim white)- %an%C(reset)'
    lg3-specific = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset) %C(bold cyan)(committed: %cD)%C(reset) %C(auto)%d%C(reset)%n''          %C(white)%s%C(reset)%n''          %C(dim white)- %an <%ae> %C(reset) %C(dim white)(committer: %cn <%ce>)%C(reset)'

    l = log --pretty=format:"%C(yellow)%h\\ %ad%Cred%d\\ %Creset%s%Cblue\\ [%cn]" --decorate --date=short

    a = add
    ap = add -p
    c = commit --verbose
    ca = commit -a --verbose
    cm = commit -m
    cam = commit -a -m
    m = commit --amend --verbose

    d = diff
    ds = diff --stat
    dc = diff --cached

    s = status -s
    co = checkout
    cob = checkout -b
    # list branches sorted by last modified
    b = "!git for-each-ref --sort='-authordate' --format='%(authordate)%09%(objectname:short)%09%(refname)' refs/heads | sed -e 's-refs/heads/--'"

    # delete already merged branches
    bd = "!git branch | grep -v main | xargs git branch -d"

    # list aliases
    la = "!git config -l | grep alias | cut -c 7-"
```

## .gitignore

Please use [this file](https://github.com/github/gitignore/blob/main/Python.gitignore) and uncomment the PyCharm part.

```
**/__pycache__/
**/.ipynb_checkpoints/
**/*.swp
**/.idea
```

## Display branch

In `.bashrc`, place the following "before" conda block:

```sh
# git branch name display
parse_git_branch() {
     git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/[\1]/'
}
export PS1="\u@\h \[\e[32m\]\w \[\e[91m\]\$(parse_git_branch)\[\e[00m\]$ "
```

In `.zshrc`, place the following "before" conda block:

```sh
# git branch name display
function parse_git_branch() {
    git branch 2> /dev/null | sed -n -e 's/^\* \(.*\)/[\1]/p'
}

COLOR_DEF=$'%f'
COLOR_USR=$'%F{243}'
COLOR_DIR=$'%F{197}'
COLOR_GIT=$'%F{39}'
setopt PROMPT_SUBST
export PROMPT='${COLOR_USR}%n ${COLOR_DIR}%~ ${COLOR_GIT}$(parse_git_branch)${COLOR_DEF} $ '
```

# Squid Proxy

- Install SquidMan on MacOS
- Launch it and set port as 3128
- Get on the remote box by reverse port forwarding
    ```
    ssh -R 3128:localhost:3128 user@host
    ```
- Set up global variables on the remote box
    ```
    export http_proxy="http://127.0.0.1:3128"
    export https_proxy="https://127.0.0.1:3128"
    export ftp_proxy="http://127.0.0.1:3128"
    ```
  Note that `localhost` does not work in this case as it indicates looping itself without going out.

# Boshiamy input method

Use fcitx. On ubuntu.

```sh
sudo apt install fcitx-libs-dev

git clone https://github.com/fcitx/fcitx5-table-extra.git
cd fcitx5-table-extra
mkdir build
cd build
cmake ..
cmake --build .
sudo cp tables/boshiamy.* /usr/share/fcitx/table/
```