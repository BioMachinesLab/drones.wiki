In order to increase the User-Machine interface quality, there are some "hacks" to be made:
 * To display system information on login, replace the _~/.profile_ content by:
```sh
# if running bash
if [ -n "$BASH_VERSION" ]; then
    # include .bashrc if it exists
    if [ -f "$HOME/.bashrc" ]; then
        . "$HOME/.bashrc"
    fi
fi

# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/bin" ] ; then
    PATH="$HOME/bin:$PATH"
fi

echo ""
echo -e '\E[33;40m'"\033[1mSystem Uptime Information and Who is logged in:\033[0m
"
w # uptime information and who is logged in

#echo ""
#echo -e '\E[33;40m'"\033[1mDisk Usage:\033[0m"
#df -h -x tmpfs -x udev # disk usage, minus def and swap

echo ""
```
You can also remove the _Message of The Day_ (that present information about Debian GNU license) by deleting the content of _/etc/motd_.
Finally, you can add extra information on the local console by editing the content of _/etc/issue_ file ([this website](http://www.linuxfromscratch.org/blfs/view/svn/postlfs/logon.html) contains more information about this).

* To display colors on _bash_ when using _root_ user account, add the following lines to the bottom of _/root/.bashrc_:
```sh
force_color_prompt=yes
PS1='\[\e[0;31m\]\u@\h \[\e[m\]\e[1;34m\]\w\e[m\]\[\e[0;31m\] $ \[\e[m\]\[\e[0;37m\]'
```

* Remove unwanted programs from startup using _sudo sysv-rc-conf_ command (considering that you already installed the application)

* You can enable CGroups by adding _cgroup_enable=memory_ before _elevator=deadline_, in _/boot/cmdline.txt_ file.

### Reference
* [Colorizing Bash](http://www.tldp.org/LDP/abs/html/colorizing.html)
* [Color Configurations on Bash Prompt](https://wiki.archlinux.org/index.php/Color_Bash_Prompt)
* [Removing Unwanted Startup Debian Files or Services](http://theos.in/desktop-linux/removing-unwanted-startup-debian-files-or-services/)