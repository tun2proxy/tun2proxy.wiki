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

### run as a service
<details>

<summary>File /usr/lib/systemd/system/tun2proxy.service</summary>

```ini
[Unit]
    Description=tun2proxy
    After=network.target

[Service]
    Type=forking
    ExecStart=/etc/init.d/tun2proxy start
    ExecReload=/etc/init.d/tun2proxy restart
    ExecStop=/etc/init.d/tun2proxy stop
    PrivateTmp=true
    Restart=on-failure
    RestartSec=35s
    LimitNOFILE=1000000
    LimitCORE=infinity

[Install]
    WantedBy=multi-user.target
```

</details>

<details>

<summary>File /etc/init.d/tun2proxy</summary>

```bash
#!/bin/bash

### BEGIN INIT INFO
# Provides:          tun2proxy
# Required-Start:    $network $syslog
# Required-Stop:     $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Description:       Start or stop the tun2proxy service
### END INIT INFO

NAME=tun2proxy
SVC_BIN_PATH=/usr/local/bin/tun2proxy-bin

command_start="${SVC_BIN_PATH} -p socks5://127.0.0.1:1080 -s -b 6.1.0.0/16 -v trace --exit-on-fatal-error --daemonize"

PID=0
RETVAL=0

function check_running(){
    PID=$(ps -ef | grep -v grep | grep -i "${SVC_BIN_PATH}" | awk '{print $2}' | tail -n 1)
    if [ -n "${PID}" ]; then
        return 0
    else
        return 1
    fi
}

function do_start(){
    check_running
    if [ $? -eq 0 ]; then
        echo "${NAME} (pid ${PID}) is already running..."
        exit 0
    else
        ${command_start}
        RETVAL=$?
        if [ ${RETVAL} -eq 0 ]; then
            echo "Starting ${NAME} success"
        else
            echo "Starting ${NAME} failed"
        fi
    fi
}

function do_stop(){
    check_running
    if [ $? -eq 0 ]; then
        kill ${PID}
        RETVAL=$?
        if [ ${RETVAL} -eq 0 ]; then
            echo "Stopping ${NAME} success"
        else
            echo "Stopping ${NAME} failed"
        fi
    else
        echo "${NAME} is stopped"
        RETVAL=1
    fi
}

function do_status(){
    check_running
    if [ $? -eq 0 ]; then
        echo "${NAME} (pid ${PID}) is running..."
    else
        echo "${NAME} is stopped"
        RETVAL=1
    fi
}

function do_restart(){
    do_stop
    sleep 0.5
    do_start
}

case "${1}" in
    start|stop|restart|status)
        do_${1}
        ;;
    *)
        echo "Usage: ${0} { start | stop | restart | status }"
        RETVAL=1
        ;;
esac

exit ${RETVAL}
```

</details>

Some commands

```bash
sudo chmod +x /usr/lib/systemd/system/tun2proxy.service
sudo chmod +x /etc/init.d/tun2proxy

sudo systemctl daemon-reload

sudo systemctl enable tun2proxy
sudo systemctl start tun2proxy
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
