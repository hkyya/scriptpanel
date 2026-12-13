# scriptpanel 脚本管理面板

一个轻量级的定时脚本管理面板，支持 Python、JavaScript、Shell 脚本的 Cron 定时调度，附带 Git 订阅同步、环境变量管理、脚本编辑、依赖管理、执行日志、登录与 IP 白名单、数据备份还原。

## 功能概览

- **定时任务**：Cron 表达式调度，支持立即运行、停止、启用/禁用、批量操作、执行状态与下次运行时间展示。
- **订阅管理**：支持公开 Git 仓库、私有仓库、单文件三种拉取方式，按后缀、白名单、黑名单、依赖文件正则过滤，自动创建 / 删除对应任务。
- **环境变量**：增删改查、启用/禁用、拖拽排序、JSON 批量导入导出。
- **脚本管理**：支持新建、重命名、删除、下载、保存，以及在面板内直接调试运行并实时查看输出。
- **依赖管理**：Python 走 `pip`、Node 走 `npm -g` 安装与卸载，支持批量重装、批量删除、扫描系统已安装包。
- **日志**：任务执行日志（分页、详情、批量清理）与系统事件日志（登录、改密、IP 拦截、备份、还原等）。
- **安全**：管理员登录、登录 IP 白名单、修改密码。
- **备份与还原**：一键打包数据目录为 zip 压缩文件下载；上传备份覆盖还原，自动重启进程。

## 快速开始

1. Docker部署：

```bash
docker run -dit \
  -v "$PWD/data:/data" \
  -p 6900:6900 \
  --name scriptpanel \
  --restart unless-stopped \
  hkyyi/scriptpanel:latest
```

2. 首次访问 `http://<服务器IP>:6900/init`，输入卡密（购买地址：https://hkyy.pp.ua），设置管理员用户名和密码。
3. 初始化成功后自动登录进入面板；之后从 `http://<服务器IP>:6900/login` 登录。

## 软件界面

- **定时任务**
<p><img src="https://github.com/hkyya/scriptpanel/blob/main/定时任务.png" alt="定时任务"></p>

- **订阅管理**
<p><img src="https://github.com/hkyya/scriptpanel/blob/main/订阅管理.png" alt="订阅管理"></p>

- **环境变量**
<p><img src="https://github.com/hkyya/scriptpanel/blob/main/环境变量.png" alt="环境变量"></p>

- **脚本管理**
<p><img src="https://github.com/hkyya/scriptpanel/blob/main/脚本管理.png" alt="脚本管理"></p>

- **依赖管理**
<p><img src="https://github.com/hkyya/scriptpanel/blob/main/依赖管理.png" alt="依赖管理"></p>

- **日志管理**
<p><img src="https://github.com/hkyya/scriptpanel/blob/main/日志管理.png" alt="日志管理"></p>

- **系统日志**
<p><img src="https://github.com/hkyya/scriptpanel/blob/main/系统日志.png" alt="系统日志"></p>

- **系统设置**
<p><img src="https://github.com/hkyya/scriptpanel/blob/main/系统设置.png" alt="系统设置"></p>

# Star History
<p><img src="https://api.star-history.com/chart?repos=hkyya/scriptpanel" alt="Star History Chart"></p>