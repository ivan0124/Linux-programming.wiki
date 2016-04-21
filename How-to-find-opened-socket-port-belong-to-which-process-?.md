step 1. type `cat /proc/net/udp` to find port opened. example: `port EA60`, `inode 12489`

step 2. list process all `fd`. example: `inode 12489` belong `pid 2227`

step 3. using `ps aux | grep 2227`. find out the process is `udp_server`

![result link](http://139.162.35.49/image/Linux-Programming/find_socket_process_20160419_1.png)

Sample script: [list_opened_socket_port_process.sh](https://github.com/ivan0124/Linux-programming/blob/master/Scripts/list_opened_socket_port_process.sh) and [library.sh](https://github.com/ivan0124/Linux-programming/blob/master/Scripts/library.sh)

Run `list_opened_socket_port_process.sh` and will see the result like below

![result link](http://139.162.35.49/image/Linux-Programming/list_opened_socket_process_info_20160421_1.png)