# dwarves 源码包镜像

[English](README_en.md)

dwarves（pahole 等 BTF 工具）官方源码包的镜像，同步自
<https://fedorapeople.org/~acme/dwarves/>，通过
<https://dwarves.tatalvpai.vip/> 提供下载。

## 用途

OpenWrt 的 `tools/dwarves` 只从 fedorapeople.org 下载源码包，该站点
并行下载时连接不稳定，会导致 CI 编译失败。本仓库作为下载备源，
文件与源站逐字一致（sha256 可核对）。

## 目录结构

- `tools/`：源站全部文件（各版本 tar.bz2 / tar.xz / tar.sign，
  含 v1.13–v1.16 子目录），保持源站相对结构。
- `index.html`：目录列表页（`.github/pages/make_index.py` 生成）。

例如下载 1.31：

```sh
wget https://dwarves.tatalvpai.vip/tools/dwarves-1.31.tar.xz
```

## 说明

dwarves 本身的源码与许可证见上游项目
<https://git.kernel.org/pub/scm/devel/pahole/pahole.git>。
本仓库仅做文件镜像，不修改任何源码包内容。
