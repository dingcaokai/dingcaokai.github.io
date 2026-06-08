---
title: "股票智能分析系统"
description: "基于AI大模型的A股/港股/美股自选股智能分析系统，每日自动分析并推送决策仪表盘"
pubDate: 2026-04-01
updatedDate: 2026-06-05
tags: ["Python", "AI", "量化", "AKShare", "Docker"]
github: "https://github.com/ZhuLinsen/daily_stock_analysis"
status: "active"
---

## 项目简介

Fork 自 [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)，我进行了本地化适配和自定义配置，用于每日自选股分析。

## 核心功能

- 📊 多市场支持：A股、港股、美股
- 🤖 AI驱动分析：基于LLM的智能解读
- 📱 多渠道推送：企业微信、飞书、Telegram、Discord、邮箱
- 📈 Web工作台：可视化决策仪表盘
- 🔄 GitHub Actions：每日自动运行

## 我的定制

- 接入企业微信推送
- 配置自选股列表（ETF+科技股）
- 每日8:00定时运行
- 中文化报告模板
