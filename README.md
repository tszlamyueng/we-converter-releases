# We Converter

We Converter 的 macOS 发布与更新仓库。

## 当前版本

[1.1.2 安装与升级验收预览版](https://github.com/tszlamyueng/we-converter-releases/releases/tag/v1.1.2-112)，最低 macOS 14。

- 提供 Apple 芯片、Intel 两套 DMG；ZIP 用于软件内签名更新。
- 尚未 Apple Developer ID 签名和公证，默认系统安全设置可能阻止首次打开。当前是验收预览版，不是正式销售发行版；不要关闭系统安全检查。
- Intel 仅在 Rosetta 下验证，实体 Intel Mac 尚未验收。
- 离线授权不依赖更新服务器。GitHub 在不同网络下的速度和可用性可能不同。

## 开源组件与对应源码

本软件使用 FFmpeg/FFprobe 9.1（LGPL 2.1+），LAME 4.0（LGPL 2.0+），Opus 1.6.1 及 Sparkle 2.11.0。FFmpeg 使用关闭 GPL/nonfree 的明确配置从源码构建。

[本次实际二进制对应的第三方源码、许可证及构建脚本](https://github.com/tszlamyueng/we-converter-releases/releases/download/v1.1.2-112/We-Converter-1.1.2-112-ThirdParty-Sources.zip)。应用菜单也可查看“第三方许可与源码…”。商业授权不限制您按开源许可证享有的第三方组件权利。

应用自身源码、授权私钥、更新私钥、测试授权及用户音乐不存放在此仓库。旧版未完整配套材料的 1.1.1 保留为不公开的草稿，不用于分发。
