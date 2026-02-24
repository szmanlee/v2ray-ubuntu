# V2Ray Ubuntu 配置

V2Ray 配置文件，适用于 Ubuntu/Debian 系统。

## 快速安装

### 1. 安装 V2Ray

```bash
# 下载并安装官方脚本
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh)

# 或使用 systemd 管理
systemctl enable v2ray
systemctl start v2ray
```

### 2. 配置

```bash
# 备份原配置
sudo mv /usr/local/etc/v2ray/config.json /usr/local/etc/v2ray/config.json.bak

# 复制本配置
sudo cp config.json /usr/local/etc/v2ray/config.json

# 重启服务
sudo systemctl restart v2ray
```

### 3. 验证

```bash
# 检查服务状态
sudo systemctl status v2ray

# 测试连通性
curl --socks5 127.0.0.1:10808 https://www.google.com
```

## 客户端配置

| 项目 | 值 |
|------|-----|
| 类型 | SOCKS5 / HTTP |
| 地址 | 127.0.0.1 |
| 端口 | 10808 |

## 目录结构

```
v2ray-ubuntu/
├── config.json    # V2Ray 主配置文件
└── README.md      # 本说明文件
```
