My first step would be to run strace on the process, best

  `strace -s 99 -ffp 12345`

you want to find out where a system call got stuck, 

examine `/proc/PID/stack`