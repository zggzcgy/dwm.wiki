Welcome to the DWM wiki!
# 如何安装
1. 将代码下载到本地
    ```
    git clone https://github.com/zggzcgy/DWM.git
    cd DWM
    ```
2. 使用默认配置
>默认配置使用1-9作为标签名称，<kbd>Alt</kbd>键作为控制键

        cp config.def.h config.h

4. 使用`root`权限编译安装

        make && sudo make install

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
## 基础使用
### 标签管理
<kbd>Alt</kbd> + <kbd>1</kbd>...<kbd>9</kbd>    切换标签1...9<p>
<kbd>Alt</kbd> + <kbd>Tab</kbd> 切换回上一个标签<p>
<kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>1</kbd>...<kbd>9</kbd> 将当前活动窗口移至1...9标签<p>
<kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>Ctrl</kbd> + <kbd>1</kbd>...<kbd>9</kbd> 允许或取消当前活动窗口1...9标签页中显示<p>
<kbd>Alt</kbd> + <kbd>P</kbd> 启动dmenu<p>
<kbd>Alt</kbd> + <kbd>Enter</kbd> 启动终端（默认是ts终端，如果没有安装则不会启动，也可在配置文件中指定终端）<p>
<kbd>Alt</kbd> + <kbd>B</kbd> 启用或禁用显示标签<p>

### 显示模式
<kbd>Alt</kbd> + <kbd>T</kbd> 平铺显示模式<p>
<kbd>Alt</kbd> + <kbd>F</kbd> 浮动显示模式<p>
<kbd>Alt</kbd> + <kbd>M</kbd> 最大显示模式<p>
<kbd>Alt</kbd> + <kbd>Space</kbd> 切换回上一个显示模式<p>

### 退出
<kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>Q</kbd> 退出dwm
# 如何自定义配置
