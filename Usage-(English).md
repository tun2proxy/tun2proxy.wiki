# Installation

- **Install from binary**

  You can download the binary from [here](https://github.com/blechschmidt/tun2proxy/releases)
  and put it into your `PATH`.

- **Install from source**

  If you have installed [Rust](https://rustup.rs/), you can build the executable.
  ```bash
  git clone https://github.com/blechschmidt/tun2proxy.git
  cd tun2proxy
  cargo build --release
  cp target/release/tun2proxy-bin /usr/local/bin/
  ```
  The executable is located in the `target/release` directory and `/usr/local/bin/`.

- **Install from `cargo`**

   If you have installed [Rust](https://rustup.rs/), you can install tun2proxy from `cargo`.
   ```
   cargo install tun2proxy
   ```
   The executable is located in the `~/.cargo/bin` directory.
   > Note: On Windows, you need to copy the [wintun](https://www.wintun.net/) DLL to `%USERPROFILE%\.cargo\bin`.
   >
   > In `Linux`, you can install it to the common directory directly with `cargo install tun2proxy --root /usr/local/`

# Usage

## Linux

- If your proxy server is of type `SOCKS5` and supports `UDP` forwarding,
  and it runs on your remote `VPS` at `123.45.67.89:1080` you can run tun2proxy like this.
  ```
  sudo tun2proxy-bin --setup --proxy socks5://123.45.67.89:1080
  ```

- If your proxy server is of type `SOCKS5` but **does not** support `UDP` forwarding,
  and it runs on your remote `VPS` at `123.45.67.89:1080` you can run tun2proxy like this.
  ```
  sudo tun2proxy-bin --setup --proxy socks5://123.45.67.89:1080 --dns over-tcp
  ```
  The `--dns over-tcp` parameter is to make tun2proxy use TCP to forward DNS requests.
  > Note: This only forwards DNS requests, other UDP packets are still discarded.

- If your proxy server is of type `SOCKS5` and runs on your local machine at `127.0.0.1:1080`,
  and it also acts as a client communicating with a remote sever at `123.45.67.89` on VPS,
  similar to [overtls](https://github.com/ShadowsocksR-Live/overtls), you can run tun2proxy like this.
  ```
  sudo tun2proxy-bin --setup --proxy socks5://127.0.0.1:1080 --bypass 123.45.67.89
  ```
  The `--bypass` parameter is to make the system routing bypass tun2proxy for packets with the destination address `123.45.67.89`.
  This parameter can be used multiple times, like `--bypass 123.45.67.89 --bypass 12.34.56.0/24`, to bypass multiple addresses.

- If you don't want to run tun2proxy as `root`, you can remove the `sudo` prefix and the `--setup` parameter.
  In this way tun2proxy will run with user permissions,
  ```
  tun2proxy-bin --proxy socks5://127.0.0.1:1080 --bypass 123.45.67.89
  ```
  But before you run `tun2proxy`, you still need to manually configure the routing table with `root` permissions
  to make tun2proxy work properly. See [this script](https://github.com/tun2proxy/tun2proxy/blob/master/scripts/linux.sh).
  This seemingly strange way of working is to facilitate the development of tun2proxy, which is not meaningful for ordinary users.
  Therefore, it is recommended that you always use the `sudo` prefix and the `--setup` parameter.

- If you want to use an HTTP(S) proxy, or your SOCKS5 proxy server does not support UDP forwarding,
  but you still want `tun2proxy` to forward UDP packets, you can enable the `UDPGW` feature of `tun2proxy`.
  For specific details, please refer to [here](UDP-gateway-feature).

### Run as a service

To run `tun2proxy-bin` as a `systemd` service, create the unit file `/etc/systemd/system/tun2proxy.service`:

<details>

<summary>file /etc/systemd/system/tun2proxy.service</summary>

```ini
[Unit]
Description=tun2proxy
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/tun2proxy-bin --setup --proxy socks5://127.0.0.1:1080 --bypass 123.45.67.89 --exit-on-fatal-error
PrivateTmp=true
Restart=on-failure
RestartSec=35s
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

</details>

Adjust the binary path, `--proxy`, and `--bypass` arguments in `ExecStart` to match your environment. By default, `tun2proxy-bin` logs at `info` verbosity; you can add `--verbosity warn` for quieter logs or `--verbosity debug` / `trace` when troubleshooting.

Reload `systemd`, then enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tun2proxy.service
sudo systemctl start tun2proxy
```

You can check the service status and logs with:

```bash
sudo systemctl status tun2proxy.service
journalctl -u tun2proxy.service -e
```

#### Handling Network Changes with NetworkManager (Optional)

If your Linux system uses **NetworkManager** (common on desktops and laptops), dynamic network events—such as boot race conditions, suspend/resume, switching between Wi-Fi and Ethernet, or DHCP renewals—can overwrite the routes and `/etc/resolv.conf` configured by `tun2proxy --setup`, leaving connectivity or DNS broken until the service is manually restarted.

To automatically stop `tun2proxy` when the network goes down and cleanly restart it when a connection comes up, create a NetworkManager dispatcher script at `/etc/NetworkManager/dispatcher.d/99-tun2proxy`:

<details>

<summary>file /etc/NetworkManager/dispatcher.d/99-tun2proxy</summary>

```bash
#!/bin/bash
INTERFACE="$1"
ACTION="$2"

# Ignore loopback and virtual interfaces to avoid restart loops
case "$INTERFACE" in
  lo|tun*|veth*|docker*|br-*|virbr*|vnet*|tap*|podman*|cni*|vboxnet*|vmnet*|tailscale*|wg*|lxdbr*|incusbr*|waydroid*)
    exit 0
    ;;
esac

# Do nothing if the service is disabled
systemctl is-enabled --quiet tun2proxy.service || exit 0

case "$ACTION" in
  up|dhcp4-change)
    logger -t tun2proxy-dispatcher "Event $ACTION on $INTERFACE: restarting tun2proxy.service"
    systemctl --no-block restart tun2proxy.service
    ;;
  down)
    logger -t tun2proxy-dispatcher "Event $ACTION on $INTERFACE: stopping tun2proxy.service"
    systemctl --no-block stop tun2proxy.service
    ;;
esac
```

</details>


Set the ownership and permissions required by NetworkManager and ensure `NetworkManager-dispatcher` is enabled:

```bash
sudo chown root:root /etc/NetworkManager/dispatcher.d/99-tun2proxy
sudo chmod 755 /etc/NetworkManager/dispatcher.d/99-tun2proxy
sudo systemctl enable --now NetworkManager-dispatcher.service
```

## Windows

Most operations are similar to those on the Linux platform (so please read the Linux section above before continuing below), with only a few minor differences.

`tun2proxy` needs to be run with `administrator` permissions always. 
The parameter `--setup` indicates whether to automatically configure the routing table; if not set, you have to handle the system routing table yourself.

You need to run `cmd` or `PowerShell` with `administrator` permissions and then run `tun2proxy-bin`.
```
tun2proxy-bin --setup --proxy socks5://123.45.67.89:1080 --bypass 1.2.3.4 --bypass 4.5.6.0/24
```
> On Windows 10 and above, you can install the `sudo` program to simulate similar behavior to `Linux`. First install `gsudo`.
> ```bash
> winget install -e --id gerardog.gsudo
> ```
> Then you can run `tun2proxy` from the command line of the normal privilege level `cmd`.
> ```bash
> sudo tun2proxy-bin --setup --proxy socks5://123.45.67.89:1080 --bypass 1.2.3.4 --bypass 4.5.6.0/24
> ```

## macOS

Most operations are similar to those on the Linux platform (so please read the Linux section above before continuing below), with only a few minor differences.

`tun2proxy` needs to be run with `root` permissions always.
The parameter `--setup` indicates whether to automatically configure the routing table; if not set, you have to handle the system routing table yourself.

Run `tun2proxy` like this.
```
sudo tun2proxy-bin --setup --proxy socks5://123.45.67.89:1080 --bypass 1.2.3.4 --bypass 4.5.6.0/24
```

It should be noted that if you want to enter the name of the virtual network card yourself,
you can use parameters like `--tun utun2`, where the name must start with `utun` and the number after it can be any number,
but it must be unused.

If you run `tun2proxy` and fail, it is possible that the `tun` name you specified has been occupied.
It is recommended that you modify it to a larger number and try again.
