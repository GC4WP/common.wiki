# 斗鱼+OBS 直播简易教程
~ [斗鱼+OBS 开智建议](OBSuggest)

用于开智各直播场合,进行直播基本配置

## 软件准备

- OBS

	- 软件介绍:[斗鱼TV游戏直播教程-OBS直播软件篇[推荐] - 斗鱼](http://www.douyutv.com/cms/zhibo/201311/13/250.shtml)

	- 下载地址:[Open Broadcaster Software - Download](https://obsproject.com/download#mac)


## 直播教程

### 1. 配置 OBS 中的直播画面

第一,新建视频捕设备(设置摄像头)

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-101944.jpg)

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-102003.jpg)

选择你的摄像头

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-102017.jpg)

第二,按如上流程,新建并选择你的音频捕捉设备(加入麦克风)

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-102239.jpg)

第三,在来源中新建图像,添加直播机构 Logo ,例如

![](http://openmindclub.qiniudn.com/res/snap/151010_obs_ctrl.png)

此时,最基础的直播配置基本完成.

---

- 如果你希望直播屏幕,则可以在来源中新建窗口捕捉(单个窗口)或 显示捕捉(全屏)

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-102333.jpg)

- 如果你希望直接播放本地媒体文件,可以新建媒体源,选择本地媒体文件播放

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-102737.jpg)


- 添加多个直播来源后,一般需要拖动窗口,改变大小和堆叠设置以获得最佳观感


![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-102456.jpg)
*OBS 内的窗口可随时拖动位置,变换大小,叠加顺序,右键可查看更多设置*


- 更多设置请看

[OBS特殊使用技巧教程 - 斗鱼](http://www.douyutv.com/cms/zhibo/201506/05/1006.shtml)


### 2. 登录斗鱼,开启直播间

~ 开智目前的直播主要通过斗鱼进行.

打开斗鱼官网:http://www.douyutv.com/

登录开智斗鱼账号

>斗鱼账号:openmindclub

>密码:openmindclub2010

进[个人直播中心](http://www.douyutv.com/room/my),拉到最下面,点击'开始直播'

![()](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-103715.jpg)



### 3. 关联斗鱼和 OBS 

在新打开的直播视频窗口右下角点击'获取推流码'

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-100538.jpg)

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-100639.jpg)

或直接回到[个人直播中心](http://www.douyutv.com/room/my),会看到'rtmp地址'和'直播码'

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-100718.jpg)


打开 OBS 的设置,在 串流 的设置选项内填入在斗鱼获得的 'rtmp地址'和'直播码'

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-101052.jpg)

这样,OBS 已经和斗鱼连接好了. 接下来是 OBS 的本地设置,简单几步即可操作完成. 


设置好之后,点击'开始录制'和'开始串流'

![](http://7d9mjz.com1.z0.glb.clouddn.com/20151009-102549.jpg)

## 直播开始

刷新[直播房间](http://www.douyutv.com/425262),就可以看到你的直播了

## 其它

- 异地直播

	- 斗鱼升级了安全策略
	- 对帐号的异地发起直播(比如上一次直播 Host 北京,这次直播 host 在广州),要通过邮件进行激活
	- 一般需要5分钟左右
	- 最好提前完成次激活,先获得流码, 用气氛视频什么的先将 OBS 和 斗鱼关联起来

- 录制过程较为卡顿
	- 可参看 [XSplit,OBS录游戏卡,各种卡的解决办法](http://www.xspliter.com/thread-645-1-1.html)调整参数配置







