# Rules for Short Name
~ for quickly logging everythings <-- [禁止事项清单](https://github.com/GC4WP/common/wiki/HbNotDoIt)

## WikiName
~ [Wikka Documentation: What is a WikiName ?](http://docs.wikkawiki.org/WikiName)

维基 ~ wiki 的环境中一直包含的内置链接规约:

- 两个以上单词组合
- 每个单词首字母大写
- 不包含其它连接字符

吻合以上形式的字串,将自动生成链接...

当然, 在 github wiki 环境中,没有这一规约,
但是, 应该使用在一切维基相关的场景中:

- 维基文本文件命名
- 索引链接引用
- ...

以便, 和整个儿世界的维基文化/习惯匹配


## time
baseline for 2016.7.4 reverse order by weekly

- h ~ hour, the shortest work time is `.5h`
- d ~ day, one nature day
- w ~ week, start Sun. end Sat., log start 0
    + *wd0 ~ Sun.
    + *wd1 ~ Mon.
    + ...
    + *wd6 ~ Sat.
- m ~ month, nature month, log start 0 as 2015.12.1
    + 0m0wd3 ~ proj. 1st month,1st week, Wed. , just 2015.12.2

## doc.
~ short code for Documents types

- Rl ~ rules , intra. protocol for working
- Hb ~ HandBook , for develor doc.
- Tu ~ Tutorial , for user doc.
- Pr ~ Public Relationship words
- WIP ~ Work In Press
- Doc ~ Documents
- SCM ~ Software Cofig Management
- Idx ~ Index
- How2 ~ How to ... notes for topic

### archiving
~ 正式课件/资料/录音/录像/... 归档资料的命名约定

> 作业编号:

- 一期类似: `S01E01`
- 二期类似: `L01E51`

含义:

    L07E15
    |||||+- 伍人小组和合技
    ||||+- 单人嗯哼
    |||+- 集 Episodes
    ||+- 序号
    |+- 前缀 补齐两位
    +- 课 Lesson
    +- 季 Scene

> 课件命名

所有文件统一规格

    GC4LW-L[no.]-[type](-no.)-yymmdd.[ext]
      |   |  |     |     |     |      +- 后缀 .pdf/.md/..
      |   |  |     |     |     +- 171127 发布日期      
      |   |  |     |     +- 若多个同类文件自然数增加
      |   |  |     +- 内容分类
      |   |  +- 当周课程序号          
      |   +- Lesson 课程缩写           
      +- 好中文写作课           


> 内容分类:

- 周大课 ~ course
- 日常交流 ~ daily
- 内部讨论 ~ issue
- 课件群口 ~ draft
- 课程讲义 ~ material
- …


比如:

    GC4LW-L01-daily-171127.pdf
    2017-11-27 
        日常交流 群信息整理
            针对第一课的内容
                来自 Great Chinese for Lesson Writing


### 优先级
~ TEE-style

- XXXL ~ 灾难级! 一般不应该使用
- XXL ~ 最紧急!
- XL ~ 当前最优先
- L ~ 关注重点
- M ~ 普通/正常
- S ~ 参考/小任务

