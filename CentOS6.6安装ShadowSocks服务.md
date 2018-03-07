# CentOS6.6安装ShadowSocks服务

## 1、查看系统
```bash
cat /etc/issue
```

## 2、 安装ShadowSocks
```bash
yum install python-setuptools && easy_install pip
pip install shadowsocks
```
> 或者按官方教程安装 [shadowsocks-servers](https://shadowsocks.org/en/download/servers.html)


## 3、创建配置文件/etc/shadowsocks.json
```bash
touch /etc/shadowsocks.json
vi /etc/shadowsocks.json
```
单用户配置：
```javascript
{
    "server": "your-server-ip",
    "local_address": "127.0.0.1",
    "local_port": 1080,
    "server_port": 443,
    "password": "password",
    "timeout": 600,
    "method": "rc4-md5"
}
```
多用户配置：
```bash
{
    "server": "your-server-ip",
    "server_port": 443,
    "local_address": "127.0.0.1",
    "local_port": 1080,
    "port_password": {
         "8388": "password",
         "8389": "password"
       },
    "timeout": 600,
    "method": "rc4-md5"
}
```

> 加密方式官方默认使用aes-256-cfb，推荐使用rc4-md5，因为 RC4比AES速度快好几倍。
	
	各字段说明：
		server:服务器IP
		server_port:服务器端口
		local_port:本地端端口
		password:用来加密的密码
		timeout:超时时间（秒）
		method:加密方法，可选择 “bf-cfb”, “aes-256-cfb”, “des-cfb”, “rc4″等


## 4、使用配置文件在后台运行shadowsocks服务
```bash
ssserver -c /etc/shadowsocks.json -d start
```
> 备注：若无配置文件，在后台可以使用一下命令运行：
> ```
> ssserver -p 443 -k MyPass -m rc4-md5 -d start
> ```

## 5、停止服务
```bash
ssserver -c /etc/shadowsocks.json -d stop
```

## 6、开放端口
有时候服务器可能不会自动开启对外端口，所以可以使用iptables开启：
```bash
iptables -I INPUT -p tcp --dport 8388 -j ACCEPT
```

## 7、参考  
[https://github.com/shadowsocks/shadowsocks/wiki/Shadowsocks-使用说明](https://github.com/shadowsocks/shadowsocks/wiki/Shadowsocks-使用说明)
[http://wuchong.me/blog/2015/02/02/shadowsocks-install-and-optimize/](http://wuchong.me/blog/2015/02/02/shadowsocks-install-and-optimize/)
http://blog.csdn.net/ytmayer/article/details/53982782