`cat /proc/<PID>/status | grep -E 'VmSize|VmRSS|VmData|VmStk|VmExe|VmLib'`

VmSize(KB) ：虛擬內存大小。Process 使用虛擬內存大小，是VmLib, VmExe, VmData, 和 VmStk的總和。

VmRSS(KB)：虚拟内存驻留集合大小。这是驻留在物理内存的一部分。它没有交换到硬盘。它包括代码，数据和栈。

VmData(KB)： 程序数据段的大小（所占虚拟内存的大小），堆使用的虚拟内存。

VmStk(KB)： 任务在用户态的栈的大小，栈使用的虚拟内存

VmExe(KB)： 程序所拥有的可执行虚拟内存的大小，代码段，不包括任务使用的库

VmLib(KB) ：被映像到任务的虚拟内存空间的库的大小

有問題的情況:
* VmRSS 一直增長
* VmData > VmRSS 
* VmStk 大於系統設定值 (可使用指令 `ulimit -a` )

Refer:https://blog.csdn.net/gubenpeiyuan/article/details/42459025
