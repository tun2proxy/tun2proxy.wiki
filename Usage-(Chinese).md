# 安装

- **从二进制文件安装**

  你可以从 [这里](https://github.com/blechschmidt/tun2proxy/releases)
  下载 tun2proxy 的二进制文件, 然后将它放到你的 `PATH` 之中.

- **从源代码安装**

  如果你已经安装好了 [Rust](https://rustup.rs/), 你可以编译出 tun2proxy 的可执行文件.
  ```bash
  git clone https://github.com/tun2proxy/tun2proxy.git
  cd tun2proxy
  cargo build --release
  cp target/release/tun2proxy-bin /usr/local/bin/
  ```
  这时的可执行文件位于目录 `target/release` 和 `/usr/local/bin` 之中.

- **从 `cargo` 安装**

  如果你己经在 你的机器上 安装了 [Rust](https://rustup.rs/) 开发环境. 你可以这样安装 tun2proxy
  ```
  cargo install tun2proxy
  ```
  这时的可执行文件位于目录 `~/.cargo/bin` 之中.
  > 注意: 在 Windows 平台上, 你需要将 [wintun](https://www.wintun.net/) DLL 文件复制到 `%USERPROFILE%\.cargo\bin` 之中.
  >
  > 在 Linux 平臺上，可以一步到位將其安裝到公共目錄： `cargo install tun2proxy --root /usr/local/`

# 基本用法

## Linux 平台

- 如果你的代理软件服务端是 `SOCKS5` 类型, 还支持 `UDP` 转发, 并且它跑在 你的远程 `VPS` 上, 假设地址是 `123.45.67.89:1080`, 那么你可以这样运行 tun2proxy.
  ```
  sudo tun2proxy-bin --setup --proxy socks5://123.45.67.89:1080
  ```

- 如果你的代理软件服务端是 `SOCKS5` 类型, 但 **不** 支持 `UDP` 转发, 它跑在 远程 `VPS` 上, 假设地址是 `123.45.67.89:1080`, 那么你可以这样运行 tun2proxy.
  ```
  sudo tun2proxy-bin --setup --proxy socks5://123.45.67.89:1080 --dns over-tcp
  ```
  参数 `--dns over-tcp` 是为了让 tun2proxy 使用 TCP 协议来转发 DNS 请求.
  > 注意: 这里仅仅是转发 DNS 请求, 其它的 UDP 数据包仍然会被丢弃.

- 如果你的代理软件服务端是 `SOCKS5` 类型, 但运行在 你的本地机器上, 监听地址是 `127.0.0.1:1080`; 
  同时该服务端也做为客户端与远程 `VPS` 上运行的 上一级代理服务端相连, IP 地址是 `123.45.67.89`;
  类似 [overtls](https://github.com/ShadowsocksR-Live/overtls);
  那么你可以这样运行 tun2proxy.
  ```
  sudo tun2proxy-bin --setup --proxy socks5://127.0.0.1:1080 --bypass 123.45.67.89
  ```
  参数 `--bypass` 是为了让系统路由表对目标地址是 `123.45.67.89` 的数据包不经 tun2proxy 而是直接发往当前活动网卡的网关.
  这个参数可以出现多次, 如 `--bypass 123.45.67.89 --bypass 12.34.56.0/24`, 表示可以放行多个地址.

- 如果你不希望 tun2proxy 以 `root` 权限运行, 你可以去掉 `sudo` 前缀 和 `--setup` 参数, 这样 tun2proxy 将以普通用户权限运行,
  ```
  tun2proxy-bin --proxy socks5://127.0.0.1:1080 --bypass 123.45.67.89
  ```
  但在运行 `tun2proxy` 之前, 你还是需要以 `root` 权限手动配置路由表, 以期让 tun2proxy 能够正常工作.
  参看 [这个脚本](https://github.com/tun2proxy/tun2proxy/blob/master/scripts/linux.sh),
  这种看似奇怪的工作方式是为了方便开发调试 `tun2proxy`, 对普通用户意义不大.
  因此推荐你一直使用 `sudo` 前缀和 `--setup` 参数.

- 如果你希望使用 HTTP(S) 代理, 或者你的 SOCKS5 代理服务端不支持 UDP 转发, 但是你还无论如何就是想 `tun2proxy` 能转发 UDP 数据包,
  你可以启用 `tun2proxy` 的 `UDPGW` 功能. 具体细节请参看 [这里](UDP-gateway-feature).

### 以服務的方式運行

<details>

<summary>文件 /usr/lib/systemd/system/tun2proxy.service</summary>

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

<summary>文件 /etc/init.d/tun2proxy</summary>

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

一些命令

```bash
sudo chmod +x /usr/lib/systemd/system/tun2proxy.service
sudo chmod +x /etc/init.d/tun2proxy

sudo systemctl daemon-reload

sudo systemctl enable tun2proxy
sudo systemctl start tun2proxy
```

## Windows 平臺

绝大多数操作 与 Linux 平台类似（因此，在繼續看下面的內容之前，請先看完上面 Linux 小節的敘述）, 仅有 几点小差别.

`tun2proxy` 必须以 `管理员` 权限运行。 是否設置参数 `--setup` 表明是否自动配置路由表；如果不設置，用戶得自行處理系統路由表。

以管理员权限运行 `cmd` 或 `PowerShell`, 然后运行 `tun2proxy`.
```
tun2proxy-bin --setup --proxy socks5://123.45.67.89:1080 --bypass 1.2.3.4 --bypass 4.5.6.0/24
```
> 在 windows 10 和以上平臺上，可以自行安裝 `sudo` 程序來模擬 `Linux` 的類似行爲，首先安裝 `gsudo`
> ```bash
> winget install -e --id gerardog.gsudo
> ```
> 然後就可以從普通權限的 `cmd` 或 `PowerShell` 命令行下執行 `tun2proxy` 了
> ```bash
> sudo tun2proxy-bin --setup --proxy socks5://123.45.67.89:1080 --bypass 1.2.3.4 --bypass 4.5.6.0/24
> ```

## macOS 平臺

绝大多数操作 与 Linux 平台类似（因此，在繼續看下面的內容之前，請先看完上面 Linux 小節的敘述）, 仅有 几点小差别.

`tun2proxy` 都必须以 `root` 权限运行。  是否設置参数 `--setup` 表明是否自动配置路由表；如果不設置，用戶得自行處理系統路由表。

以如下方式运行 `tun2proxy`.
```
sudo tun2proxy-bin --setup --proxy socks5://123.45.67.89:1080 --bypass 1.2.3.4 --bypass 4.5.6.0/24
```
需要注意的是, 如果你想自己输入虚拟网卡的名字, 你可以使用如 `--tun utun2` 这样的参数,
其中的名字必须是以 `utun` 开头, 后面的数字可以是任意的, 但必须是未被使用的.

如果你運行 `tun2proxy` 失敗， 有可能你指定的 tun 名稱已被佔用，建議你修改成一個大一點的數字再試。
