# ZshDeck

**oh-my-zsh 的 macOS 图形管理器** — 把 `~/.zshrc` 变成可视化配置：主题、插件、别名、环境变量、setopt、脚本，全在界面里改，写入前自动备份、写入后自动 `zsh -n` 校验。

**A macOS GUI manager for oh-my-zsh** — a visual compiler for `~/.zshrc`: themes, plugins, aliases, env vars, setopts and scripts with automatic backups and syntax validation.

![ZshDeck](https://img.shields.io/badge/macOS-11%2B%20·%20Apple%20Silicon-black) ![version](https://img.shields.io/badge/version-1.0.1-blue)

## 下载 / Download

**方式一：Homebrew（推荐）**

```bash
brew install --cask xudong7930/zshdeck/zshdeck
```

升级：`brew upgrade --cask zshdeck`

**方式二：直接下载**

到 [Releases](../../releases) 下载 `ZshDeck-<version>-arm64.dmg`，双击挂载后把 **ZshDeck** 拖进「应用程序」。

Install with `brew install --cask xudong7930/zshdeck/zshdeck`, or grab `ZshDeck-<version>-arm64.dmg` from [Releases](../../releases) and drag **ZshDeck** into Applications.

- 系统要求：macOS 11.0+ / Apple Silicon（arm64）
- 已用 Developer ID 签名并公证（`spctl` → Notarized Developer ID），首次打开不会弹「无法验证开发者」
- 包体积 3.0 MB，冷启动约 0.3 s

## 为什么是托管块 / Why a managed block

ZshDeck **只**改写 `~/.zshrc` 里这一段：

```zsh
# >>> zshdeck managed block v1 >>>
# zshdeck: options
...
# <<< zshdeck managed block v1 <<<
```

块外一个字节都不动，所以你手写的 PATH、函数、`source` 全都原样保留。每次写入都先备份（保留 30 份，可在「时光机」里一键回滚）。

ZshDeck only rewrites the managed block inside `~/.zshrc`. Everything outside it is byte-for-byte untouched, and every write is backed up first (30 kept, one-click rollback).

## 功能 / Features

- 主题真预览、第三方主题下载与自定义覆盖
- 插件中心：安装、启停、排序、冲突检测
- 别名 / 环境变量 / setopt / 自定义脚本 的图形化编辑
- 原始 `.zshrc` 编辑器（CodeMirror 6，托管块淡底高亮）+ 事务前 unified diff
- 时光机（备份对比与回滚）、体检（12 项 + 一键修复 + 报告导出）、启动耗时基准
- GitHub / Gitee / 镜像源切换（国内网络友好）
- 中 / 繁 / 英 / 日 四语言，深色 / 浅色

## 许可 / License

- 试用 7 天，之后需要激活码解锁写操作（查看、备份回滚、体检始终免费）
- 一次买断：¥29 / $7.99（早鸟 ¥19.9 / $4.99）
- 购买后收到一串 `ZSD1.…` 激活码，在 App 内「输入激活码」粘贴即可，**离线验证，不联网**

## 反馈 / Issues

遇到问题请开 issue，附上：macOS 版本、ZshDeck 版本（设置 → 关于）、复现步骤。体检报告可通过「体检 → 导出报告」生成（不含任何个人信息，路径已脱敏）。
