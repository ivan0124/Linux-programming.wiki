in `/proc/meminfo`, Slab is total kernel RAM usage

`$ grep Slab /proc/meminfo,
Slab:             100728 kB (total objs cache size)`

in `/proc/slabinfo`  can show module `name` and `active_objs`,`objsize` is kernel RAM usage：

kmalloc size(RAM usage) = active_objs x objsize:
![result link](https://github.com/ivan0124/Linux-programming/blob/master/image/20190101_Slab.png)

Reference: 
(1)https://unix.stackexchange.com/questions/97261/how-much-ram-does-the-kernel-use
(2)https://colobu.com/2017/03/07/what-is-in-linux-cached/