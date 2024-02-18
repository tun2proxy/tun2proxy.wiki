Welcome to the tun2proxy wiki!

# 安装

如果你己经在 你的机器上 安装了 rust 开发环境. 你可以这样安装 tun2proxy
```
cargo install tun2proxy
```
这时的可执行文件位于目录 `~/.cargo/bin` 之中.


# 基本用法

## Linux 平台

1. 如果你的代理软件是 SOCKS5 类型, 还支持 UDP 转发, 并且它跑在 你的远程 VPS 上, 假设地址是 `123.45.67.89:1080`, 那么你可以这样运行 tun2proxy.
   ```
   sudo tun2proxy --setup --proxy socks5://123.45.67.89:1080
   ```




