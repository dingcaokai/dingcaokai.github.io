---
title: "麒麟系统防篡改方案"
description: "基于麒麟操作系统的文件防篡改技术方案，包含内核级chattr实现和RPM打包"
pubDate: 2026-02-01
updatedDate: 2026-05-29
tags: ["C", "Linux", "Kylin", "RPM", "安全"]
status: "active"
---

## 项目简介

麒麟操作系统下的文件防篡改解决方案，属于工作项目。

## 核心模块

- `chattr.c`：内核级别的文件属性控制
- `kylin-tpplf`：防篡改框架
- `rpm.py` / `yum.py`：包管理器适配
- 完整的调研报告文档

## 技术要点

- Linux内核文件系统安全
- RPM包打包与分发
- 麒麟OS特殊安全机制适配
