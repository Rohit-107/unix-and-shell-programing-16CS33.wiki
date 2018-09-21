user command- nc.openbsd
option:
1.S
2.s
3.T
4.t
5.U
option description:
1. S :Enables the RFC 2385 TCP MD5 signature option.
2. s :source
Specifies the IP of the interface which is used to send the packets. For UNIX-domain datagram sockets, specifies the local temporary socket file to create and use so that datagrams can be received.
3. T :keyword
Change IPv4 TOS value. keyword may be one of critical, inetcontrol, lowcost, lowdelay, netcontrol, throughput, reliability, or one of the DiffServ Code Points: ef, af11 ... af43, cs0 ... cs7; or a number in either hex or decimal.
4. t :Causes nc to send RFC 854 DON'T and WON'T responses to RFC 854 DO and WILL requests. This makes it possible to use nc to script telnet sessions.
5. U :Specifies to use UNIX-domain socket.

![](https://github.com/Rohit-107/unix-and-shell-programing-16CS33/blob/master/Screenshot%20(14).png)

output description:
The nc (or netcat) utility is used for just about anything under the sun involving TCP, UDP, or UNIX-domain sockets. It can open TCP connections, send UDP packets, listen on arbitrary TCP and UDP ports, do port scanning, and deal with both IPv4 and IPv6. Unlike telnet(1), nc scripts nicely, and separates error messages onto standard error instead of sending them to standard output, as telnet(1) does with some.
