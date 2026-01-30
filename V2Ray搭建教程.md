前言
此 V2Ray 翻墙教程完完全全是为小白准备的，从购买 VPS 到使用 SSH 登录并使用 V2Ray 一键安装脚本配置 V2Ray

详细的图文教程确保你可以百分百成功搭建 V2Ray 使用，哪怕你是第一次接触这些陌生的东西。

由于 V2Ray 的配置对于小白来说是非常不友好的，

所以此 V2Ray 教程的 V2Ray 服务器端配置将会使用我本人撰写的 [V2Ray一键安装脚本]

这是一个对小白友好的 V2Ray 一键脚本，简化 V2Ray 安装和管理，你还可以快速打开 BBR 来优化 V2Ray

V2Ray
官网：https://www.v2fly.org/

[V2Ray(Project V)](https://www.v2fly.org/) 相对于 Shadowsocks，V2Ray 更像全能选手，拥有更多可选择的协议 / 传输载体 (Socks、HTTP、TLS、TCP、mKCP、WebSocket )，还有强大的路由功能，不仅仅于此，它亦包含 Shadowsocks 组件，你只需要安装 V2Ray，你就可以使用所有的 V2Ray 相关的特性包括使用 Shadowsocks，由于 V2Ray 是使用 GO 语言所撰写的，天生的平台部署优势，下载即可使用，当然啦，由于 V2Ray 的配置相对来说是很繁琐的，毫无夸张的说



流程
总结一下此文章的大致流程，此 V2Ray 教程可百分百帮助你搭建 V2Ray 使用，哪怕你是第一次接触这些陌生的东西。

购买一个 VPS
想要搭建 V2Ray，就必须要拥有一台 VPS。
获取 VPS 信息
我们必须要知道 VPS IP 地址，root 用户密码，SSH 端口
安装 Xshell
Xshell 是一个 SSH 客户端，要登录 VPS，当然需要 SSH 客户端
登录 VPS
使用 Xshell 配置 VPS SSH 信息，然后登录
安装 V2Ray
极速安装，全程自动
V2Ray 安装完成
此时你可以使用客户端配置 V2Ray 使用了
V2Ray 高级玩法
配置 VMess-WS-TLS ， VLESS-gRPC-TLS，动态端口等

安装 V2Ray
`bash <(wget -qO- -o- https://github.com/233boy/v2ray/raw/master/install.sh)`
