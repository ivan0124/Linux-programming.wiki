in `/proc/<pid>/smaps` , Rss is RAM usage：

Rss = shared + private clean + private dirty
<pre>
Rss:          2560 KB total
              1152 KB shared
               428 KB private clean
               980 KB private dirty ----> heap memory(NEED to verify)
</pre>

Reference: http://man7.org/linux/man-pages/man5/proc.5.html
