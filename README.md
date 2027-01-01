# 挂载

无线直连 安装包长期分发仓库。

## 永久直链（始终为最新版）

- <https://github.com/rdtscx/gz/releases/latest/download/latest.apk>
- 短链：<https://rdtscx.github.io/gz/latest.apk>

两条链接地址永久不变。上传新包后打开即下载最新版本，无需改链接。

## 当前版本

| 项目 | 值 |
| --- | --- |
| 版本 | 2.9.21c |
| 大小 | 256228 字节（250.2 KB） |
| MD5 | 4d1117a2f2d4c8ea6b90868da6990f29 |
| SHA-256 | 7724c8929945fcc03bceeea52806ada81dfbc81d5ced02a3af66c69a3096d8eb |
| 归档日期 | 2027-01-01 |

固定版本包：<https://rdtscx.github.io/gz/2.9.21c.apk>（历史版本保留，不删除）

## 更新方式

1. 把新的安装包直接上传到本仓库根目录，文件名用版本号，例如 `2.9.22.apk`。
2. 仓库内的自动化任务按提交时间挑出最新的包，发布为 Release `latest`，并刷新 `latest.apk`。
3. 上面两条永久直链即刻指向新版本，旧版本包与旧直链继续可用。

## 机制

- `latest.apk`：Pages 直出的固定文件名包体，链接短、长期有效。
- Release `latest`：GitHub 原生「最新发行版」地址，更新即时生效、不吃 CDN 旧缓存。
- 自动化工作流：`.github/workflows/latest.yml`，仅在根目录新增 `*.apk` 时触发。
