# 斗鱼+OBS 建议
~ [斗鱼+OBS 直播简易教程](OBSsetting)

**行动手册**关联: 
- 公开课 [组织指南](HbOnlineClassroom)/[直播台本](HbOMlivescript)
    + 斗鱼+OBS[技巧](OBSuggest)/[配置](OBSsetting)


- 151009 19:55~20:27 大妈 在广州公司内部网 wiki 进行了测试
- 环境:
    + MAC OS X 10.11 EI Capitan
    + obs-0.12.0
    + 网络速度:
        * ![speedtest.net](http://www.speedtest.net/result/4731311874.png)


## OBS经验

- OBS 的控制非常流畅
- 但是有几个主要问题得注意:
    + 录制是实时向本地写入的,随着码流的不同,可能每分钟追加10~100M 不等的数据,最好使用 SSD 空间
    + 场景是实时编码的触发通道,虽然可以堆放多个视频流,但:
        * 和屏幕是 `1:1` 对应的! 如果来源尺寸不够将模糊
        * 同一场景中的视频次序调整比较麻烦
        * 所以,最好事先准备好几个场景用以快速切换
            - 幻灯窗口
            - 视频回放
            - 备用空屏
            - 本地场景

![151009_obs_size.png](http://openmindclub.qiniudn.com/res/snap/151009_obs_size.png)

- 尺寸不匹配将很难看
- 要不反复测试,预先定好桌面区域
- 要不随时全屏
- 但是,这样将导致无法知道现场观众们有什么反应


![151009_obs_opt.png](http://openmindclub.qiniudn.com/res/snap/151009_obs_opt.png)

- 通过 OBS 引入媒体源不可用! 
    + 无法智能播转!
    + 无法听到声音! (后来又可以了)
    + 无法控制每个视频的播放!
- 而 OBS 的音频输入,在 MAC 上是指从外输入的
- 如果使用内置 MIC 将接收巨大的风扇噪音
    + OBS 本身有专门的减噪功能:
    + ![](http://openmindclub.qiniudn.com/res/snap/151009_obs_nose.png)
    + 但是,需要足够的音效知,以及反复的测试,无法简单应用!


综上, 建议直播现场的设备布置为以下关系:


         (((sound box)))
               ^
               |
    (MIC)<--[ MBP ]-->(web cam)    

    +--+            +--+
    |wx|            |DY|
    |..|            |..|
    +--+            +--+
            (￣▽￣)


- 有条件的话,现场外接音箱
- 尽可能的使用外置 MIC 以便同时收集 语音和音频/视频 回放的声音
    + 参考: [ZOOM H1 介绍和使用心得-转载吉他中国 --说的很好,深入我心 - 长微博](http://weibo.com/p/1001603827192504183099?sudaref=passport.weibo.com)
    + 将 ZOOM H1 的 LINE OUT 接入 MAC 的 MIC IN 即可!
- 尽可能使用外置专用 web cam, 以便减少主机的视频处理数据量
- 同时用两台手机:
    + wx 微信群关注实时反馈
    + DY 安装斗鱼移动端, 观察视频流切换状态 (注意关闭音频)

### 1wd4 增进

现场设备合理关系:

    =--------- projector --------=


         +----[ MBP ]-->(web cam) 
         |    [     ]   Logitech
         v
       (MIC)             (((sound box)))
       :yeti                    |
              (H1ZOOM)       +--+
                             |M4|  
        +--+                 |..|  
        |c5|                 +--+ 
        |..|     (￣▽￣)         as Music Dj  
        +--+
            as wx/note            


- 拾音:
    + 专业声场 yeti 主音道
    + Logitech [HD Webcam C525](http://www.logitech.com.cn/zh-cn/product/hd-webcam-c525?crid=34) 辅助音轨,主要收入背景音乐
    + H1ZOOM 专门用作现场录音
- 视频 (OBS 控制多路视频发送):
    + 幻灯
    + 预录视频
    + 预制回放 (网页)
    + webcan 的现场 (小黄人)
- 辅助:
    + [先锋APS-BA202蓝牙音箱 ](http://item.mi.com/1144900005.html?cfrom=list) 背景音乐放送
    + 用线缆连接一台手机,俺用 MI4 上的 XIAMI 音乐app, 进行音乐控制
    + 另外一台 iPhone 用以观察 wx 群中的反馈
    + (放弃斗鱼观察手机,以免现场网络争用)


#### PS:

- 斗鱼升级了安全策略
- 对帐号的异地发起直播,要通过邮件进行激活
- 一般需要5分钟左右
- 最好提前完成次激活,先获得流码, 用气氛视频什么的先将 OBS 和 斗鱼关联起来

### 0wd4 合理化
![](http://openmindclub.qiniudn.com/res/snap/151010_obs_ctrl.png)

- 自制水印效果

![](http://openmindclub.qiniudn.com/res/snap/151010_obs_layout.png)

- 发现 `ZOOM H1` 作为 MIC 输入,不稳定
- 最后的设备配置:
    + [[音箱]先锋APS-BA202蓝牙音箱 ](http://item.mi.com/1144900005.html?cfrom=list) 作为现场放送
    + [HD Webcam C525](http://www.logitech.com.cn/zh-cn/product/hd-webcam-c525?crid=34) 作为外置摄像+MIC
    + `ZOOM H1` 单纯的现场录音

## 斗鱼经验
![151009_obs_mobile.png](http://openmindclub.qiniudn.com/res/snap/151009_obs_mobile.png)

- 从人气频道可以看出
- 尽可能充满所有屏幕空间
- 可以在所有 `场景` 中放置统一的 logo 图片
    + 需要髙凊/矢量的 开智不同规格 logo!

## 斗鱼问题
![151009_obs_douyun.png](http://openmindclub.qiniudn.com/res/snap/151009_obs_douyun.png)

- 房间公吿要审核
- 最好都提前配置好!


