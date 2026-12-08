# PluginResource

[English](README_en.md)

Loon 插件的资源托管仓库，支撑 https://hub.omnpc.com。

## 简介

本仓库托管 Loon 插件（`.lpx`）引用的运行时资源：JavaScript 与 jq 脚本、
插件图标、zip 文件。插件通过 `raw.githubusercontent.com` 地址引用这些资源，
无需依赖第三方托管。

## 目录结构

- `Resource/JavaScript/` — 插件脚本引用的 JavaScript 文件，按插件名分目录。
- `Resource/JQLang/` — 用于 JSON 重写的 jq 脚本。
- `Resource/icons/` — 插件图标（120px PNG），每个插件一张，
  命名为 `<插件名>.png`。
- `Resource/Zip/` — 插件引用的 zip 文件。

## 地址格式

运行时通过以下地址拉取资源：

```
https://raw.githubusercontent.com/xuxuliooo/PluginResource/main/Resource/<路径>
```

例如，`Resource/JavaScript/Example/Example_remove_ads.js` 的引用地址为
`https://raw.githubusercontent.com/xuxuliooo/PluginResource/main/Resource/JavaScript/Example/Example_remove_ads.js`。

## 说明

- 插件定义（`.lpx`）在 hub.omnpc.com，不在本仓库。
- 本仓库只托管这些插件运行时拉取的资源。
