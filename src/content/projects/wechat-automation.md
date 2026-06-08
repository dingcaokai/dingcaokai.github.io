---
title: "公众号全链路自动化"
description: "从内容采集、日报生成到自动发布的微信公众号运营自动化工具链"
pubDate: 2026-05-01
updatedDate: 2026-06-07
tags: ["Python", "公众号", "自动化", "Playwright"]
status: "active"
---

## 项目简介

一套完整的微信公众号运营自动化工具，覆盖内容采集→日报生成→格式转换→自动发布的全链路。

## 子项目

### 1-每日公众号（财经投资）
- 每日抓取微信读书中17个财经公众号文章
- 自动生成结构化Markdown日报
- 定时任务自动执行

### 15-技术公众号
- 监控3个AI/技术公众号
- 生成技术日报

### 17-自动发表公众号的文章
- `md2wechat.py`：Markdown → 公众号富文本格式
- `publish.py`：公众号API自动发表
- `cover_generator.py`：自动生成封面图
- 支持草稿箱和直接发表两种模式

### 12-GitHub Trending
- 每日监控GitHub热门项目和Claude Skills更新
- 生成趋势报告

### 10-小红书AI热帖
- CDP浏览器自动刷小红书
- 筛选AI相关高互动帖子
