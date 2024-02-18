Welcome to the tun2proxy wiki!

# 安装

- 从二进制文件安装
  你可以从 [这里](https://github.com/blechschmidt/tun2proxy/releases)
  下载 tun2proxy 的二进制文件, 然后将它放到你的 `PATH` 之中.

- 从源代码安装
  如果你已经安装好了 [Rust](https://rustup.rs/), 你可以编译出 tun2proxy 的可执行文件.
  ```bash
  git clone https://github.com/blechschmidt/tun2proxy.git
  cd tun2proxy
  cargo build --release
  ```
  这时的可执行文件位于目录 `target/release` 之中.

- 从 `cargo` 安装
  如果你己经在 你的机器上 安装了 [Rust](https://rustup.rs/) 开发环境. 你可以这样安装 tun2proxy
  ```
  cargo install tun2proxy
  ```
  这时的可执行文件位于目录 `~/.cargo/bin` 之中.
  > 注意: 在 Windows 平台上, 你需要将 [wintun](https://www.wintun.net/) DLL 文件复制到 `%USERPROFILE%\.cargo\bin` 之中.

# 基本用法

## Linux 平台

- 如果你的代理软件服务端是 `SOCKS5` 类型, 还支持 `UDP` 转发, 并且它跑在 你的远程 `VPS` 上, 假设地址是 `123.45.67.89:1080`, 那么你可以这样运行 tun2proxy.
  ```
  sudo tun2proxy --setup --proxy socks5://123.45.67.89:1080
  ```

- 如果你的代理软件服务端是 `SOCKS5` 类型, 但 **不** 支持 `UDP` 转发, 它跑在 远程 `VPS` 上, 假设地址是 `123.45.67.89:1080`, 那么你可以这样运行 tun2proxy.
  ```
  sudo tun2proxy --setup --proxy socks5://123.45.67.89:1080 --dns over-tcp
  ```
  参数 `--dns over-tcp` 是为了让 tun2proxy 使用 TCP 协议来转发 DNS 请求.

- 如果你的代理软件服务端是 `SOCKS5` 类型, 但运行在 你的本地机器上, 监听地址是 `127.0.0.1:1080`; 
  同时该服务端也做为客户端与远程 `VPS` 上运行的 上一级代理服务端相连, IP 地址是 `123.45.67.89`;
  类似 [overtls](https://github.com/ShadowsocksR-Live/overtls);
  那么你可以这样运行 tun2proxy.
  ```
  sudo tun2proxy --setup --proxy socks5://127.0.0.1:1080 --bypass 123.45.67.89
  ```
  参数 `--bypass` 是为了让系统路由表对目标地址是 `123.45.67.89` 的数据包不经 tun2proxy 而是直接发往当前活动网卡的网关.
  这个参数可以出现多次, 如 `--bypass 123.45.67.89 --bypass 12.34.56.78`, 表示可以放行多个地址.

- 如果你不希望 tun2proxy 以 `root` 权限运行, 你可以去掉 `sudo` 前缀 和 `--setup` 参数, 这样 tun2proxy 将以普通用户权限运行,
  但你还是需要以 `root` 权限手动配置路由表, 以期让 tun2proxy 能够正常工作.
  参看 [这个脚本](https://github.com/blechschmidt/tun2proxy/blob/master/scripts/linux.sh),
  这种看似奇怪的工作方式是为了方便开发 tun2proxy, 对普通用户意义不大.
  因此推荐你一直使用 `sudo` 前缀和 `--setup` 参数.

## 其它平台 (Windows, macOS)

与 Linux 平台类似, 但 有些细微差别.

这些平台上的 tun2proxy 都需要以 `管理员` 或 `root` 权限运行, 参数 `--setup` 因此已不复存在.

在 Windows 平台上, 你需要以管理员权限运行 `cmd` 或 `PowerShell`, 然后运行 `tun2proxy`.
```
tun2proxy --proxy socks5://123.45.67.89:1080
```

在 macOS 平台上, 以如下方式运行 `tun2proxy`.
```
sudo tun2proxy --proxy socks5://123.45.67.89:1080
```
对于 macOS 平台, 需要注意的是, 如果你想自己输入虚拟网卡的名字, 你可以使用如 `--tun utun2` 这样的参数,
其中的名字必须是以 `utun` 开头, 后面的数字可以是任意的, 但必须是未被使用的.
