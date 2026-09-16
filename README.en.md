[中文](https://github.com/CaaMoe/MultiLogin/blob/v6/README.md)
<div align="center">

# MultiLogin

_✨ Coexisting Minecraft Authentication and Multiple BlessingSkin Authentication ✨_

[![GitHub license](https://img.shields.io/github/license/ccd2s/MultiLogin-Bukkit?style=flat-square)](https://github.com/ccd2s/MultiLogin-Bukkit/blob/master/LICENSE)
[![QQ Group](https://img.shields.io/badge/QQ%20group-597524393-yellow?style=flat-square)](https://qm.qq.com/q/nC2N5Y1UX0)
</div>

> [!WARNING]
> This project only provides maintenance for the Bukkit side to ensure the proper functioning of official and LittleSkin logins! We do not address any other issues.

## Summary

MultiLogin is a plugin designed primarily for Minecraft proxy servers. It is intended to support the coexistence of official and various third-party login systems, connecting players from two or more third-party authentication servers so they can play together on the same server.

## Features

* Supports up to 128 Yggdrasils from different sources coexisting simultaneously
* Authentication proxy and retry mechanism
* In-game profile management system
* Asynchronous/synchronous skin repair mechanism
* Support takeover of Floodgate

## Deploy

Requires at least `Java 21`. You do not need to install `authlib-injector`, but you do need [ProtocolLib](https://github.com/dmulloy2/ProtocolLib). You also do not need to add or change any `JVM` parameters.

1. [Download](https://github.com/ccd2s/MultiLogin-Bukkit/releases) plugin and [ProtocolLib](https://github.com/dmulloy2/ProtocolLib/releases)
2. throw into plugins
3. launch the server

## Config

See details in [Wiki](https://github.com/CaaMoe/MultiLogin/wiki)

## Build

1. Clone this project
2. Run `./gradlew shadowJar` / `gradlew shadowJar`
3. Look for the files you need in `*/build/libs`
