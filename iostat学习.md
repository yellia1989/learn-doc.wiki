# 简要描述：
提供系统级的cpu和io统计报告
# 用法
iostat options 统计间隔 次数  
iostat第一个报告是从系统开机到iostat执行时的统计，从第2个报告开始按指定的间隔统计，可以指定生成报告的次数，不指定则按指定的间隔持续输出。  
# 报告内容
## CPU
* %user 用户空间cpu使用率百分比
* %nice 调整过nice值的用户空间cpus使用率百分比
* %system 内核空间cpu使用率百分比
* %steal TODO
* %idle 空闲百分比

## 磁盘IO  
* Device 磁盘分区名称
* tps 每秒读写请求数（已合并）
* Blk_read/s 每秒读block数 (block大小为512字节=扇区)
* Blk_wrtn/s 每秒写block数
* Blk_read 读block总数(interval间隔累计)
* Blk_wrtn 写block总数(interval间隔累计)
* kB_read/s 每秒读k字节=Blk_read/s * 4
* kB_wrtn/s 每秒写k字节=Blk_wrtn/s * 4
* MB_read/s 每秒读M字节
* MB_wrtn/s 每秒写M字节
* rrqm/s 每秒排队读请求数（已合并）
* wrqm/s 每秒排队写请求数（已合并）
* r/s 每秒读请求数（未合并）
* w/s 每秒写请求数（未合并）
* rsec/s 每秒读扇区数
* wsec/s 每秒写扇区数
* rkB/s 每秒读k字节
* wkB/s 每秒写k字节
* rMB/s 每秒读M字节
* wMB/s 每秒写M字节
* avgrq-sz 平均每次请求操作的扇区数  
* avgqu-sz 平均io待处理请求数 >0 说明io已经繁忙了
* await 单个请求的处理时间(毫秒)包括排队时间和实际io时间
* svctm 单个请求实际io时间
* %util 一秒中有百分之多少的时间用于I/O操作，或者说一秒中有多少时间 I/O 队列是非空的。
# Options
* -c 开启CPU统计
* -d 开启磁盘io统计
* -n 开启网络文件系统统计
* -h 配合-n使用，是输出更可读
* -k k字节输出统计
* -m M字节输出统计
* -x 输出扩展字段
* -y 指定了interval时，舍弃第一次统计报告
* -z 输出报告中排除没有使用的磁盘

