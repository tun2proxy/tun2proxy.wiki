# UDP Gateway Feature

When we use tun2proxy to forward UDP datagrams or DNS queries,
we can't send them directly to the HTTP proxy server or SOCKS5 proxy server not supporting UDP forwarding.

So we add a new feature to tun2proxy, which is called `UDP Gateway (UDPGW)`.

The basic idea is to encapsulate UDP datagrams or DNS queries into TCP datagrams,
and then send them to the HTTP proxy server or SOCKS5 proxy server.
The proxy server will forward the TCP traffic to the UDPGW server,
which will decapsulate the TCP datagrams to original UDP datagrams or DNS queries and send them to the destination.

The explanation illustrated in the following figure:

![image](https://github.com/user-attachments/assets/49ae9547-6b61-427b-b3f8-e88cb4c87bde)


## How to use UDPGW

- Install the UDPGW server on the any remote VPS, assuming the address is `34.56.78.90`.
  ```bash
  sudo apt install -y unzip wget

  wget https://github.com/tun2proxy/tun2proxy/releases/latest/download/tun2proxy-x86_64-unknown-linux-musl.zip
  unzip tun2proxy-x86_64-unknown-linux-musl.zip
  sudo mv ./udpgw-server /usr/local/bin/
  ```
- Run the UDPGW server, listening on `34.56.78.90:7300`.
  ```bash
  sudo udpgw-server -l 0.0.0.0:7300 --daemonize
  ```
- On the local machine, run tun2proxy with the `--udpgw-server` option.
  Here we assume you have a SOCKS5 proxy server running on `your-proxy-server:1080`.
  ```bash
  echo "running tun2proxy"

  sudo tun2proxy-bin --setup --proxy socks5://your-proxy-server:1080 --bypass your-proxy-server-ip --udpgw-server 34.56.78.90:7300
  ```
- Done.
