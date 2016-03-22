My first step would be to run strace on the process, best
`strace -s 99 -ffp 12345`