# tcp retransmission wireshark example

Providing a pcap file for learning TCP retransmission and duplicate ACKs. 
You can download it and open it with Wireshark.

File: [tcp-retransmission-example.pcap](tcp-retransmission-example.pcap)

![tcp retransmission wireshark example](tcp-retransmission-wireshark-example.png)

Here is an online tool I recommend for quickly understanding TCP retransmission: [chattcp.com](https://chattcp.com).
Simply upload the downloaded pcap file to this website, click "View TCP" to analyze the packets, and select a connection with a retransmission flag from the list on the left.
Enable "Explanation Mode" first, then scroll down to find a packet with a retransmission mark and read the explanation provided below it.

It also provides a detailed article covering TCP retransmission, duplicate ACKs, and out-of-order packets: [Understanding TCP Retransmission and Out-of-Order](https://docs.chattcp.com/tcp-packet-retransmission-and-out-of-order.html)
