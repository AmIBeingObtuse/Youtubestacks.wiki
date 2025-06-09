Google Gemini wrote this post. Your mileage may vary. I do not accept any liability for unintended consequences. This was able to help me. 

This is a classic issue when dealing with TFTP over a VPN, especially with routers like the GL.iNet Opal. The "Connection refused" error on your computer when going through the router (but not when directly connected via WireGuard client) strongly suggests a NAT or firewall issue on the GL.iNet router, or a misconfiguration in how the VPN is handling TFTP traffic.
Here's a breakdown of why this happens and how to troubleshoot it, focusing on your GL.iNet Opal and WireGuard VPN:
Understanding TFTP and VPNs
TFTP (Trivial File Transfer Protocol) is a very simple UDP-based protocol. Unlike TCP, it doesn't establish a persistent connection. It works by sending a request (e.g., to get a file), and the server responds with the data. The "connection refused" error usually means the initial UDP request isn't reaching the TFTP server, or the server's response isn't making it back to the client.
When you use a VPN, you're essentially creating a tunnel. The router, acting as the VPN client, directs traffic through this tunnel. The problem arises when the router's NAT (Network Address Translation) or firewall rules interfere with the TFTP communication, especially the inbound data packets from the TFTP server.
Potential Causes and Solutions
 * NAT Traversal for TFTP (Most Common Issue):
   * Problem: TFTP uses dynamic UDP ports for data transfer. After the initial request on port 69, the server sends data on a randomly chosen ephemeral port, and the client also listens on a random ephemeral port. Many routers (including the GL.iNet if not configured correctly) struggle with "NAT traversal" for such protocols when a VPN is involved, as they don't intelligently open the necessary return paths for the TFTP data.
   * Solution (Firewall Rules): You need to ensure that the firewall on your GL.iNet router (and potentially the TFTP server's firewall) is allowing the necessary UDP traffic.
     * On your GL.iNet Opal:
       * Log into your GL.iNet router's web interface.
       * Navigate to Firewall settings (often under Network or Advanced settings).
       * You'll likely need to add a Port Forwarding rule or a Custom Rule to explicitly allow TFTP traffic.
       * Destination Port: 69 (for the initial TFTP request)
       * Protocol: UDP
       * Destination IP: The IP address of your TFTP server (on the VPN side).
       * Source IP: The IP address of your Cisco IP phone (or the device requesting the TFTP file).
       * You might also need rules for the dynamic data ports. This is where it gets tricky. Some routers have a TFTP ALG (Application Layer Gateway) that handles this automatically, but not all do, especially when a VPN is active.
       * Consider forwarding all UDP traffic from the IP phone to the TFTP server's IP over the VPN (as a temporary test, then narrow it down). This is a less secure but useful troubleshooting step.
       * Check the "Allow WAN Access" or "Allow LAN Access" settings related to your VPN client interface on the GL.iNet. Ensure traffic from your LAN (where the phone is) is allowed to go through the VPN.
 * DNS Resolution for TFTP Server:
   * Problem: Cisco IP phones often use DNS to resolve the TFTP server's hostname. If your GL.iNet router's VPN client isn't properly configured to use the DNS servers provided by your VPN or your internal network's DNS, the phone won't be able to find the TFTP server.
   * Solution:
     * Verify DNS settings in your GL.iNet WireGuard client configuration. Make sure it's using the correct DNS servers (e.g., your internal DNS server if your TFTP server has an internal hostname, or a public DNS server if the TFTP server is publicly accessible).
     * Check your phone's configuration: Ensure the Cisco phone is configured to use the GL.iNet as its DNS server, or if you're specifying the TFTP server by IP address, ensure that IP is correct and reachable.
 * MTU/MSS Issues:
   * Problem: VPNs, especially WireGuard, can introduce MTU (Maximum Transmission Unit) issues. If the MTU is too large, packets can get fragmented or dropped, leading to "Connection refused" or slow transfers. TFTP is sensitive to dropped packets.
   * Solution:
     * Experiment with MTU settings on your WireGuard client in the GL.iNet. You might find an MTU setting in the WireGuard configuration on your GL.iNet router. Try reducing it slightly (e.g., from 1420 to 1380 or 1300) to see if it resolves the issue.
 * TFTP Server Configuration/Reachability:
   * Problem: While you confirmed it works directly, it's worth double-checking that the TFTP server is configured to listen on the correct interface and IP address that's reachable from the VPN subnet.
   * Solution:
     * On your TFTP server (tftp-hpa):
       * Verify tftpd-hpa is listening on the VPN tunnel's IP address. You can often check this with netstat -tulnp | grep tftp.
       * Ensure there are no local firewall rules on the TFTP server blocking connections from your GL.iNet's VPN client subnet.
 * VPN Policy/Routing on GL.iNet:
   * Problem: Your GL.iNet router might have policies or routing rules that prevent certain traffic from going through the VPN, or that are directing it incorrectly.
   * Solution:
     * Check "VPN Policies" or "Client Policies" on your GL.iNet router. Ensure that the IP address of your Cisco phone is included in the "clients via VPN" or similar rule, or that the destination IP of your TFTP server is routed through the VPN.
     * Ensure there isn't a "kill switch" or "block non-VPN traffic" setting enabled that's too aggressive and blocking TFTP responses.
 * Outdated Firmware on GL.iNet:
   * Problem: Older firmware versions can have bugs related to VPN stability, NAT traversal, or firewall behavior.
   * Solution:
     * Update your GL.iNet Opal to the latest stable firmware. GL.iNet is generally good at releasing updates that fix these kinds of issues. Check their website for the latest firmware for the GL-SFT1200.
Troubleshooting Steps
 * Simplify and Isolate:
   * Temporarily disable any other complex firewall rules on your GL.iNet.
   * Try with only the Cisco phone connected to the GL.iNet to rule out other devices interfering.
 * Packet Capture (Advanced but Powerful):
   * If you have the ability to run tcpdump or Wireshark on both your TFTP server and your GL.iNet router (via SSH), this will give you the most insight.
   * On the TFTP server: Look for incoming UDP packets on port 69 from the VPN IP of your GL.iNet or phone, and then for outbound UDP packets on ephemeral ports.
   * On the GL.iNet router (SSH): Use tcpdump -i any -n udp port 69 or (host <TFTP_SERVER_IP> and host <PHONE_IP>) to see if the packets are entering and leaving the VPN tunnel correctly. This will help identify if the initial request isn't getting out, or if the server's reply isn't getting back through the router.
 * Check Logs:
   * Beyond the tftpd: read: Connection refused on the TFTP server, check the system logs on your GL.iNet router (/var/log/messages or similar, accessible via SSH) for any firewall drops or VPN-related errors when the Cisco phone attempts to connect.
Specific to Cisco IP Phones:
Cisco IP phones are notoriously particular about their provisioning. They expect to find SEP<MAC_ADDRESS>.cnf.xml files (and firmware files) via TFTP. Ensure:
 * The TFTP server has the correct configuration files for the specific Cisco phone model.
 * The filenames are exactly as expected by the phone (case-sensitive, correct MAC address format).
 * The TFTP server's root directory is correctly configured and contains these files.
Given that your computer can receive the file when connected directly to the VPN, the TFTP server itself and the file paths are likely fine. The issue points squarely to how your GL.iNet Opal is handling the TFTP traffic through the WireGuard VPN tunnel. Start by carefully reviewing firewall and VPN client settings on the GL.iNet.
