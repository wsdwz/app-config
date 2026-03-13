# App Config 配置中心

本仓库用于软件客户端的远程配置管理，包含以下功能：

## 功能说明

| 功能 | 字段 | 说明 |
|------|------|------|
| 版本检查 | `latest_version` | 最新版本号，客户端启动时对比本地版本 |
| 强制更新 | `force_update` | `true` 时强制用户更新，不可跳过 |
| 下载地址 | `download_url` | 最新版本安装包下载链接 |
| 更新日志 | `update_log` | 版本更新内容说明 |
| 弹窗公告 | `announcement` | 控制公告弹窗的开关、标题和内容 |
| 进群引导 | `group` | QQ群、微信群、Discord 等群组链接 |

## 客户端接入方式

客户端启动时请求以下地址获取配置：

```
https://raw.githubusercontent.com/wsdwz/app-config/main/config.json
```

## 版本检查逻辑示例（伪代码）

```python
import requests

LOCAL_VERSION = "1.0.0"

res = requests.get("https://raw.githubusercontent.com/wsdwz/app-config/main/config.json")
config = res.json()

if config["latest_version"] != LOCAL_VERSION:
    if config["force_update"]:
        show_force_update_dialog(config["download_url"], config["update_log"])
    else:
        show_optional_update_dialog(config["download_url"], config["update_log"])

if config["announcement"]["enabled"]:
    show_announcement(config["announcement"]["title"], config["announcement"]["content"])

if config["group"]["enabled"]:
    show_group_join_button(config["group"])
```

## 如何更新配置

直接编辑 `config.json` 文件并提交，客户端下次启动时会自动拉取最新配置。
