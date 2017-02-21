Below instruction can generate `32bit random number`，range in 0~2147483645
<pre>
$ od -vAn -N4 -tu4  /dev/urandom
2981514769
$ od -vAn -N4 -tu4  /dev/urandom
1055285400
$
</pre>