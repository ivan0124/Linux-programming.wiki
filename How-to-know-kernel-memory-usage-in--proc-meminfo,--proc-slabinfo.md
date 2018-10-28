in `/proc/meminfo`, Slab is toral kernel RAM usage

`$ grep Slab /proc/meminfo,
Slab:             100728 kB`

in `/proc/slabinfo`  can show module name and <num_slabs> is kernel RAM usage：

`$ less /proc/slabinfo | head -5`

Reference: https://unix.stackexchange.com/questions/97261/how-much-ram-does-the-kernel-use