# Skills for Mac

在一个地方查找、预览和管理 AI 技能。一个人用，直接打开就能管理本机技能。和团队一起用，可以通过 GitLab 群组下的技能仓库共享技能。

**[下载最新版 Skills.zip](https://github.com/feidann/skills-releases/releases/latest/download/Skills.zip)**

适用于 Apple Silicon Mac，需 macOS 13 或更高版本及系统 Ruby。解压后把 Skills.app 拖入「应用程序」。当前版本使用临时签名，未经 Apple 公证，macOS 可能阻止首次启动。

![团队悬停预览（演示数据）](images/team.jpg)

## 个人使用

- **快速查找**　自动扫描 Codex、Cursor、Claude、Gemini 等工具的用户技能目录。在主窗口按名称、描述或路径搜索，也可以从菜单栏快速查找已安装的技能。
- **管理安装**　查看同名技能的多个位置，在 Finder 定位文件夹，或将项目里的技能安装到 Codex 和 Cursor。
- **清理技能**　按位置移除不常用的技能。普通目录移入废纸篓，软链接仅移除链接。受保护的项目来源只读。

## 团队使用

1. 在设置里粘贴 Skills 邀请链接，或绑定 GitLab 群组。团队需在群组下维护 `skills` 仓库，成员使用自己的 Git SSH 权限连接。
2. 鼠标悬停在带「预览」的技能上，即可查看图片或视频。点击查看详情，确认适用后再安装。
3. 提交本机技能时可以附上图片或视频。团队在 GitLab 审核合并，成员点击「刷新团队」即可获取新内容，无需更新 App。

GitHub 团队地址目前仅支持本机预览。个人模式无需绑定团队，本机技能不会自动上传。

## 界面预览

以下均为演示数据，点击图片可放大。

<img src="images/local.jpg" width="48%" alt="查看各工具已安装的技能">
<img src="images/manage.jpg" width="48%" alt="管理同一技能的多个安装位置">
<img src="images/connect.jpg" width="48%" alt="用本机 SSH 权限连接 GitLab 群组">
<img src="images/submit.jpg" width="48%" alt="附上图片或视频，提交技能供团队审核">

## 更新

启动时自动检查 App 更新。也可以右键点击菜单栏图标，选择「检查更新」。
