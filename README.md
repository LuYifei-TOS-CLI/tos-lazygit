# lazygit for TerraMaster TOS

在终端使用 lazygit 交互浏览变更并管理 Git 分支和提交。上游开发者为 Jesse Duffield and the Lazygit contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-lazygit/releases)

TNAS 需要已有可从终端运行的 `git`。进入自己的 Git 仓库，启动界面并查看变更、分支和提交。按 `q` 退出。

```sh
cd /路径/到/Git仓库
lazygit
```

## 隐私与来源

查看状态和差异时，内容留在终端。暂存、提交、重置或变基会更新仓库状态，拉取和推送还会访问配置的远程仓库。在交互界面执行变更前核对当前分支。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://github.com/jesseduffield/lazygit) · [对应版本源码](https://github.com/jesseduffield/lazygit/tree/v0.66.3)
