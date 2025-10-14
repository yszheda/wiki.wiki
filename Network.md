# TCP
* [TCP 的那些事儿（上）](https://coolshell.cn/articles/11564.html)
* [TCP 的那些事儿（下）](https://coolshell.cn/articles/11609.html)
* [TCP 选择性应答的性能权衡](https://www.ibm.com/developerworks/cn/linux/l-tcp-sack/)
* [聊聊 TCP 长连接和心跳那些事](https://www.cnkirito.moe/tcp-talk/)
* [TCP报文发送的那些事](https://zhuanlan.zhihu.com/p/62787471)

# Multicast
* https://tools.ietf.org/html/rfc2365
* [Multicast over TCP/IP HOWTO](https://www.tldp.org/HOWTO/Multicast-HOWTO.html)
* [What does it mean to bind a multicast (UDP) socket?](https://stackoverflow.com/questions/10692956/what-does-it-mean-to-bind-a-multicast-udp-socket)

# QUIC

---

* [QUIC and the End of TCP Sockets: How User-Space Transport Rewrites Flow Control](https://codemia.io/blog/path/QUIC-and-the-End-of-TCP-Sockets-How-User-Space-Transport-Rewrites-Flow-Control)

## Evolution of TCP Congestion Control: From Tahoe to BBR

<img width="1000" height="604" alt="image" src="https://github.com/user-attachments/assets/61319e5d-fcd8-472a-91ae-aa3a79b18c1b" />

* Reno/NewReno: AIMD algorithms that increase by one segment per RTT and cut window on loss
* TCP Cubic (2006) (default in Linux)
  * Cubic’s growth is time-based rather than ACK-count-based, making it less sensitive to RTT
  * Cubic improved throughput on big pipes, but at the cost of potential queuing delay – it still relies on packet loss as the primary signal of congestion, filling queues until a drop occurs.
* BBR (Bottleneck Bandwidth and RTT)
  * two key path characteristics: the bottleneck bandwidth (the maximum delivery rate recently observed) and the RTT of the path (minimum observed RTT, as a proxy for propagation delay)

### Summary of pacing models and limitations

* TCP Tahoe/Reno relied on self-clocking (ACK pacing) and AIMD – simple and robust, but slow to grow on fast links and prone to bursting a full window per RTT. NewReno improved loss recovery but didn’t change the pacing model.
* Cubic’s time-based growth improved link utilization for high BDP paths, but it can saturate buffers and introduce jitter (it’s still essentially “queue-filling” until loss).
* BBR fundamentally changed the game with pacing and by using RTT as a signal to avoid bufferbloat, achieving higher performance in many scenarios but needing careful tuning for fairness.

## QUIC in User Space – A New Era for Transport Innovation

## Flow Control and RTT Variance: QUIC vs Kernel TCP in Practice

* Receiver flow control (preventing sender overflow)
  * TCP maintains flow control at the connection level.
  * QUIC maintains flow control at both the connection level and per stream.
* Multiplexing and head-of-line blocking
  * TCP head-of-line (HOL) blocking
* RTT measurement and variance
* Performance in loss and high-delay scenarios

## Mitigating Head-of-Line Blocking and Accelerating Recovery in QUIC

<img width="936" height="292" alt="image" src="https://github.com/user-attachments/assets/ffa294e0-3e5c-40cb-ac5b-1639daf97c69" />

Beyond HOL blocking, QUIC also accelerates loss recovery and connection recovery in ways TCP cannot:

* Faster loss detection
  * QUIC senders use a notion of **packet loss detection by timeout and gap** similar to TCP’s RACK/TLP instead of duplicate ACK counts alone (the classic “3 dupe ACKs” of TCP) to infer loss.
  * QUIC also employs Tail Loss Probe logic: if the last packets of a flight might be lost (no ACKs coming), it will proactively retransmit one to trigger an ACK, avoiding a full-blown timeout.
* No HOL blocking = faster recovery for other streams
* Connection migration and resiliency
  * If a device’s network interface changes (e.g., Wi-Fi to 4G), QUIC can migrate the connection to the new IP without resetting the connection. TCP cannot do (a change of IP breaks a TCP socket).
* Integrated congestion + retransmission logic

## Congestion Control Meets Application: Tailoring QUIC to Application Needs

* Priority and scheduling of streams
* Custom congestion control per application
  * QUIC lets each application (or each connection) choose or even design a congestion control algorithm suited to its needs.
* Application-informed loss handling
* Real-time feedback and adaptation
* Security and protocol agility

## Takeaways for Engineers: When and Why QUIC’s Pacing Matters
1. Use QUIC for multiplexed streams to eliminate head-of-line pain
  * for any scenario currently using HTTP/2 or any multiplexing over TCP, migrating to QUIC can cut tail latency and improve resilience to packet loss.
2. Leverage QUIC’s pacing on high-bandwidth or lossy networks
3. Take advantage of user-space control to optimize for your use case
4. Mind the CPU and optimize the implementation

---

# MPTCP

* [MPTCP for Linux](https://www.mptcp.dev/)