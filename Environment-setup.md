### How to set static ip addresses for ubuntu guests VM.
- The benefit of static ip is: suppose you want to connect to the vm, static ip makes it easy. You don't need to change the ip address everytime.
- Steps:
  - Open the network management GUI tool. 
  - Edit the connection you want to edit.
  - Go to IPv4 settings
  - Set the IP address, net mask, network gateway. Refer to the ipconfig output of the host machine. Look at the net mask and gateway.
  - Set the DNS server, use either 8.8.8.8 or 8.8.4.4.

### How to output pdf file to browser from Python?
- [[python return pdf to browser](http://stackoverflow.com/questions/19719118/python-return-a-pdf-to-the-browser)]

