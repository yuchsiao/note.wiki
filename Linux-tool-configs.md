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

In `.gitconfig`,

```sh
[user]
    name = <full name>
    email = <email>
[push]
    default = simple
[color]
    diff = auto
    status = auto
    branch = auto
    interactive = auto
    ui = true
    pager = true
```

## .gitignore

```
**/__pycache__/
**/.ipynb_checkpoints/
**/*.swp
**/.idea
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