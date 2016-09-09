# OS X

## Hide All The Icons On Your Desktop
```
defaults write com.apple.finder CreateDesktop false
killall Finder
```

## Sublime in Terminal
```ln -s /Applications/Sublime\ Text\ 2.app/Contents/SharedSupport/bin/subl /usr/local/bin/sublime```

## Change PHP
1. Edit files
```~/.zshenv``` and ```~/.zprofile```
2. Add the following line
```export PATH="/Applications/MAMP/bin/php/php5.6.10/bin:$PATH"```

## Alias
```
alias custom_ssh='ssh root@127.0.01 -t "cd /root/ ; /bin/bash"'
alias custom_dir='cd /Users/user/Desktop/project_file/'
```

## Composer command for zsh
add this in ~/.zshenv
```
/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin:$HOME/.composer/vendor/bin/
```

## Symlink folder
```
ln -s [Source] [Target]
```
