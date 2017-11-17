# CLI分屏演示录制手册


### TermRecord

#### 安装

[TermRecord github](https://github.com/theonewolf/TermRecord)

Mac OSX下安装方法:  
`sudo pip install TermRecord`

亲测结果, 如果上面安装不成功, 请尝试

`brew install ttyrec`

#### 使用

安装好后运行下面这行就开始录制CLI  
`TermRecord -o /tmp/session.html`

文件名和路径可以随自己指定
`TermRecord -o + filename` = `TermRecord -o test.html`

注意:在录制过程中, session.html是不会变化的

如果打算结束录制, 输入:exit

可用浏览器打开 session.html 或 自己命令的文件

### 使用tmux来分屏操作和解说

#### 安装

下载最新版的tmux安装  
https://tmux.github.io/

#### 使用

man tmux 熟悉相关启动tmux服务命令
ctrl+b ? 熟悉面板,窗口,会话的基本操作 `tmux 的启动都是在 control + b的情况下发动, 意味着按了之后再输入命令去执行`

#### 录制操作序列

开启一个终端输入:tmux  
上下分屏: ctrl+b "  
ctrl+b alt + 方向键 调整面板大小

> 如果用命令行操作麻烦的话, 也可以配置使用鼠标操作 [分屏配置 鼠标操作](http://www.cnblogs.com/bamanzi/p/tmux-mouse-tips.html)

![分屏操作](http://7xjfyz.com1.z0.glb.clouddn.com/tmux_split.png)  

ctrl+b d 退出tmux环境

![开始录制](http://7xjfyz.com1.z0.glb.clouddn.com/record_op.png)  

TermRecord -o ~/free.html
tmux at -t 0(会话ID attach 上)

干活时间:录制过程各种操作,mdp播放幻灯等  

ctrl+b d 退出tmux环境

exit 结束录制

~/free.html 即为所录制文件可上传分享

**更加完整的使用体验大家集体增补**


