[English](https://github.com/ccd2s/MultiLogin-Bukkit/blob/v6/README.en.md)
<div align="center">

# MultiLogin

_✨ 正版与多种外置登录共存 ✨_

[![GitHub license](https://img.shields.io/github/license/ccd2s/MultiLogin-Bukkit?style=flat-square)](https://github.com/ccd2s/MultiLogin-Bukkit/blob/master/LICENSE)
[![QQ Group](https://img.shields.io/badge/QQ%20group-597524393-yellow?style=flat-square)](https://qm.qq.com/q/nC2N5Y1UX0)
</div>

> [!WARNING]
> 本项目仅维护 Bukkit 端，正版登录和 LittleSkin 登录的正常使用！其他问题不予处理。

## 概述

MultiLogin 是一款主要为 Minecraft 代理端设计的插件，旨在实现对正版与多种外置登录共存的支持，用于连接两个或多个外置验证服务器下的玩家，使他们能够在同一个服务器上一起游戏。

## 特性

* 支持多达 128 个不同来源的 Yggdrasil 同时共存
* 鉴权代理、重试机制
* 游戏内档案管理系统
* 异步/同步皮肤修复机制
* 支持接管 Floodgate

## 安装

最低需要 `Java 21`， 不需要安装 `authlib-injector` ，需要 [ProtocolLib](https://github.com/dmulloy2/ProtocolLib)，也不需要添加和更改 `JVM` 参数

1. [下载](https://github.com/ccd2s/MultiLogin-Bukkit/releases) 插件和 [ProtocolLib](https://github.com/dmulloy2/ProtocolLib/releases)
2. 丢进 plugins
3. 启动服务器

## 配置

详见 [Wiki](https://github.com/CaaMoe/MultiLogin/wiki)

## 构建

1. 克隆这个项目
2. 执行 `./gradlew shadowJar` / `gradlew shadowJar`
3. 在 `*/build/libs` 下寻找你需要的
