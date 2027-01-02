# 挂载

无线直连 安装包长期分发仓库。

## 永久直链（始终为最新版）

- <https://github.com/rdtscx/gz/releases/latest/download/latest.apk>
- 短链：<https://rdtscx.github.io/gz/latest.apk>

两条链接地址永久不变。上传新包后打开即下载最新版本，无需改链接。

## 当前版本

| 项目 | 值 |
| --- | --- |
| 版本 | 2.9.21d（2027-01-02 重建） |
| 大小 | 276783 字节（270.3 KB） |
| MD5 | dd686ca0f467a90097546d04d05ae2e1 |
| SHA-256 | d65b7fb924c1b2e27ef6ba6df21661e98c965eb15427eca37c7b0cacd833db06 |
| 归档日期 | 2027-01-02 |

固定版本包：<https://rdtscx.github.io/gz/2.9.21d.apk>（历史版本保留，不删除；上一版 2.9.21c 仍可访问）

## 更新方式（全自动，无需改链接）

1. 把新的安装包上传到仓库根目录，文件名用版本号，例如 `2.9.22.apk`（网页拖拽上传即可）。
2. 自动化工作流自动挑出最新的包，重建 Release `latest`，并把 `latest.apk` 刷成新包。
3. 上面两条永久直链即刻指向新版本；旧版本包与旧直链继续可用。

## 机制

- `latest.apk`：Pages 直出的固定文件名包体，链接短、长期有效。
- Release `latest`：GitHub 原生「最新发行版」地址，更新即时生效、不吃 CDN 旧缓存。
- 自动化工作流：`.github/workflows/latest.yml`，触发条件为根目录新增 `*.apk`（提交信息含 `[skip ci]` 的同步提交不触发，避免自我循环）。
- 仓库推送使用账号 SSH 密钥，不受 OAuth 令牌推送工作流文件的权限限制。
