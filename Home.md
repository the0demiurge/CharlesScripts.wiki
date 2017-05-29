
# 项目目录： #
目录更新日期：2017年5月29日
```
MyScripts/
├── configs
│   ├── ads                               # chrome中的AdBlock广告过滤里面的自定义部分  
│   │   ├── my-ublock-backup.txt
│   │   └── my-ublock-static-filters.txt
│   ├── pac                               # 记录了我收集的一部分pac自动配置脚本
│   └── tampermonkey_backup.zip
├── install-hosts.sh                      # linux科学上网安装脚本
├── install-linux.sh                      # 安装我备份的所有软件，并进行配置的一键部署脚本(警告：这个还未完成，功能有bug)
├── linux
│   ├── etc                               # 包含了系统设置更改以及hosts自动更新，脚本自动备份
│   │   ├── cron.daily
│   │   │   ├── backup-scripts            # 我的自动备份脚本，使用时需要修改里面的用户名
│   │   │   └── update-hosts              # 自动更新hosts以供解除部分网页的使用限制
│   │   ├── cron.weekly
│   │   │   └── update -> /home/ash/.userscripts/update
│   │   ├── hosts.add                     # 添加到hosts列表里面的自定义hosts
│   │   ├── hosts.allow
│   │   ├── hosts.deny
│   │   ├── hosts.list                    # hosts自动更新列表，计划任务里面自动索引到它
│   │   └── rc.local
│   └── home
│       └── ash
│           ├── .backup
│           │   ├── apps
│           │   │   └── ubuntu.list
│           │   ├── omf.list
│           │   └── ppa
│           ├── .bash_logout
│           ├── .config                  # 我的配置文件
│           │   ├── fusuma
│           │   │   └── config.yml
│           │   └── sublime-text-3
│           ├── .profile
│           ├── .shell.d                 # shell 初始化脚本，主要包括alias等
│           │   ├── init.fish
│           │   └── init.shell
│           ├── .userscripts
│           │   ├── add-ppa              # 可批量增加ppa，并备份ppa列表到~/.backup/ppa
│           │   ├── adduser              # 为系统增加用户，并记录何时、为谁添加的账户，比如adduser san 张三（管理服务器的时候方便）
│           │   ├── apt-unlock           # apt-get异常终止之后可以用它来去掉lock文件
│           │   ├── cb2pdf
│           │   ├── ef                   # 编辑fifo命令
│           │   ├── fifo                 # 先入先出队列，用来暂时放一些准备一会再跑的脚本命令
│           │   ├── inst                 # 安装软件并备份软件列表到~/.backup/app/ubuntu.list
│           │   ├── note                 # 提醒，用法为note <time> <to-do>,作用为在<time>之后提醒我做<to-do>,如 note 10m '回家' 为提醒我十分钟之后回家（需要输入sudo apt install espeak安装语音合成引擎）
│           │   ├── quit-qq              # 完全退出Longene TM2013版的TM.exe和wineserver
│           │   ├── star-wars-one
│           │   ├── update               # 类似于pacman -Syu，自动更新所有软件，实际上就是 sudo apt update; sudo apt upgrade -y; sudo apt autoremove -y
│           │   ├── wallpaper-earthview  # 自动抓取Google Earthview作为Gnome桌面壁纸（其他桌面也能用，需要调整里面修改壁纸的命令）
│           │   └── .init                # 通过运行install.py安装并配置docker、powerline、oh-my-fish，其中每个项目都是可选的
│           │       ├── conf.d
│           │       │   ├── config-bash
│           │       │   ├── config-fish
│           │       │   ├── config-git
│           │       │   ├── config-powerline-bash
│           │       │   ├── config-powerline-ipython
│           │       │   ├── config-powerline-tmux
│           │       │   └── config-vim
│           │       ├── get.d
│           │       │   ├── get-calibre
│           │       │   ├── get-docker
│           │       │   ├── get-oh-my-fish
│           │       │   ├── get-powerline
│           │       │   ├── get-resilio_sync.sh
│           │       │   ├── get-spacevim
│           │       │   └── get-xsh.sh
│           │       ├── install.py
│           │       ├── omf-backup
│           │       ├── .omflist
│           │       └── omf-restore
│           └── .vimconfig.vim
├── README.md
├── tools
│   ├── codecombine
│   └── README.md
└── windows
    ├── README.md
    └── update-hosts
        ├── install.bat
        ├── README.md
        └── uninst.bat
```