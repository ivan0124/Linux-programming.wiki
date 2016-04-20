
* Use the below command to generate RSA private key(`private.pem`) with length of 2048.
<pre>
$ openssl genrsa -out private.pem 2048
</pre>

* Extract public key(`public.pem`) from `private.pem` with the following command.
<pre>
$ openssl rsa -in private.pem -outform PEM -pubout -out public.pem
</pre>

* `public.pem` is RSA public key in PEM format.
* `private.pem` is RSA private key in PEM format.
![result link](http://139.162.35.49/image/Linux-Programming/RSA_20160420_1.png)