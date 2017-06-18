# ts-pcr
PCR用来同步前端编码器和后端机顶盒的时钟（即前端编码器实时编码或视频服务器实时播出，后端机顶盒实时接收的情况)。对DVD机这类从文件中取TS流的设备PCR没有意义。
## ts 各层的时间戳
### ts 层
在TS 层, TS头信息包含了节目时钟参考PCR(Program Clock Reference),用于恢复出与编码端一致的系统时序时钟STC(System Time Clock)
