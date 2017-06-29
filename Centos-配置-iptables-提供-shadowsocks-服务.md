转：[CentOS 配置iptables 配合 shadowsocks](http://www.jianshu.com/p/28b8536a6c8a)

[permission-denied-while-connecting-to-upstream-nginx](https://stackoverflow.com/questions/23948527/13-permission-denied-while-connecting-to-upstreamnginx)

## 端口流量统计
1. 输入监控
```bash
iptables -A INPUT -p tcp --dport 8000
```

2. 输出监控
```bash
iptables -A OUTPUT -p tcp --sport 8000
```

3. 查看统计数据
```bash
iptables -L -v -n -x

# 查看指定规则(INPUT|OUTPUT|FORWARD)的数据
iptables -L INPUT -v -n -x
```
4. 重置统计数据
```bash
# 重置所有输入端口
iptables -Z INPUT

# 重置所有输出端口
iptables -Z OUTPUT
```

5. 移除统计端口
```bash 
# 移除输入端口
iptables -D INPUT -p tcp --dport 8000

# 移除输出端口
iptables -D OUTPUT -p tcp --sport 8000
```