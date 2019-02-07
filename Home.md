Welcome to the DWM wiki!
# 如何安装
将代码下载到本地，使用`root`权限编译安装
```
git clone https://github.com/zggzcgy/DWM.git
cd DWM
make && sudo make install
```
# 如何启动
>这里假设你已经安装Xorg服务

拷贝`/etc/X11/xinit/xinitrc`文件至你的HOME目录下
```
cp /etc/X11/xinit/xinitrc ~/.xinitrc
```
并进行修改如下所示
```
#!/bin/sh

userresources=$HOME/.Xresources
usermodmap=$HOME/.Xmodmap
sysresources=/etc/X11/xinit/.Xresources
sysmodmap=/etc/X11/xinit/.Xmodmap

# merge in defaults and keymaps

if [ -f $sysresources ]; then
    xrdb -merge $sysresources
fi

if [ -f $sysmodmap ]; then
    xmodmap $sysmodmap
fi

if [ -f "$userresources" ]; then
    xrdb -merge "$userresources"
fi

if [ -f "$usermodmap" ]; then
    xmodmap "$usermodmap"
fi

# start some nice programs

if [ -d /etc/X11/xinit/xinitrc.d ] ; then
 for f in /etc/X11/xinit/xinitrc.d/?*.sh ; do
  [ -x "$f" ] && . "$f"
 done
 unset f
fi

#注释下面
#twm &
#xclock -geometry 50x50-1+1 &
#xterm -geometry 80x50+494+51 &
#xterm -geometry 80x20+494-0 &
#exec xterm -geometry 80x66+0+0 -name login

#添加下面
exec dwm
```
保存后执行`startx`命令


# 如何使用

# 如何自定义配置
