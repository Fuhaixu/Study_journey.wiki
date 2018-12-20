# 关于frp反向代理服务器介绍

### 一、frp简介

> - 利用处于内网或防火墙后的机器，对外网环境提供 http 或 https 服务。
> - 对于 http, https 服务支持基于域名的虚拟主机，支持自定义域名绑定，使多个域名可以共用一个80端口。
> - 利用处于内网或防火墙后的机器，对外网环境提供 tcp 和 udp 服务，例如在家里通过 ssh 访问处于公司内网环境内的主机。

### 二、frp开发状态

需要注意的是

frp 仍然处于前期开发阶段，未经充分测试与验证，不推荐用于生产环境。

以上引用内容主要来自frp的github官方的[中文文档](https://github.com/fatedier/frp/blob/master/README_zh.md)

### 三、配置目的

1、外网可以通过ssh、sftp访问内网服务器，如xshell，xftp；

2、可自定义绑定域名访问内网web服务

### 四、原料

1、服务器（内网）

2、映射的主机服务器（有外网ip，ECS一般都可以，可用腾讯云）

### 五、步骤

1、在有公网ip的服务器上安装frps（服务端）服务

下载frp

```
wget https://github.com/fatedier/frp/releases/download/v0.20.0/frp_0.20.0_linux_amd64.tar.gz
```

之后解压，进入到frp的文件夹

```
tar -zxvf frp_0.20.0_linux_amd64.tar.gz
cd frp_0.20.0_linux_amd64
```

因为是配置服务端，所以这里编辑frps.ini

```
vi frps.ini
```

```
#frps.ini文件中的内容
[common]
bind_addr=0.0.0.0
bind_port = 7000				#frp服务端端口
authentication_timeout = 0 
vhost_http_port = 8080			#http访问端口
dashboard_port = 7500			
dashboard_user = admin
dashboard_pwd = admin
auth_token=123

[ssh]							#ssh内容
type = tcp
listen_port = 6000
bind_addr= 0.0.0.0
```



同样在客户端（内网电脑linux系统）下载frp压缩包，解压后，编辑frpc.ini

```
[common]
server_addr = 134.175.100.101			#远程的公网主机ip
server_port = 7000						
auth_token=123		

[ssh]
type = tcp
local_ip = 127.0.0.1
local_port = 22
remote_port = 6000
```

之后分别在客户端和服务端开启服务即可

客户端（需要在有frpc.ini文件的目录下）

```
./frpc -c ./frpc.ini
```

服务端

```
./frps -c ./frps.ini
```



可供参考链接

frp的github官方文档：https://github.com/fatedier/frp/blob/master/README_zh.md

简书：https://www.jianshu.com/p/93bf511ea72e











