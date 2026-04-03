# XHS to Fliggy Travel Planner | 小红书攻略转飞猪旅行计划

> A QoderWork Skill that converts Xiaohongshu (Little Red Book) travel guide screenshots into bookable travel itineraries using real Fliggy products.
> 
> 将小红书旅行攻略截图转换为基于飞猪真实商品的可预订旅行计划的 QoderWork 技能。

---

## 🎯 Overview | 概述

**English:**  
This skill analyzes travel guide screenshots from Xiaohongshu (Little Red Book), extracts itinerary routes and attraction information, and combines with Fliggy (FlyAI) product data to generate bookable travel plans. Users simply upload guide screenshots to get a complete travel plan with real booking links.

**中文：**  
本技能分析小红书旅行攻略截图，提取行程路线和景点信息，结合飞猪(FlyAI)商品数据生成可预订的旅行计划。用户只需上传攻略截图，即可获得包含真实预订链接的完整旅行计划。

---

## ✨ Features | 功能特性

### English

- 📸 **Screenshot Analysis**: OCR recognition of Xiaohongshu guide content
- 🗺️ **Itinerary Extraction**: Automatically extracts destinations, days, attractions, hotels
- 🔍 **Fliggy Integration**: Searches and matches real Fliggy products (tickets, hotels, transport)
- 📋 **Bookable Plans**: Generates complete travel plans with booking links
- 💰 **Budget Estimation**: Provides cost estimates based on real-time prices

### 中文

- 📸 **截图分析**：OCR 识别小红书攻略内容
- 🗺️ **行程提取**：自动提取目的地、天数、景点、酒店
- 🔍 **飞猪联动**：搜索匹配真实飞猪商品（门票、酒店、交通）
- 📋 **可预订计划**：生成带预订链接的完整旅行计划
- 💰 **预算估算**：基于实时价格提供费用预估

---

## 🚀 How It Works | 工作原理

### Step 1: Screenshot Analysis | 第一步：截图分析

**English:**  
When user uploads Xiaohongshu guide screenshots:
- Read text content via OCR
- Identify title, duration, route overview
- Extract daily itinerary arrangements

**中文：**  
当用户上传小红书攻略截图时：
- 通过 OCR 读取文字内容
- 识别标题、天数、路线概览
- 提取每日行程安排

### Step 2: Data Structuring | 第二步：数据结构化

**English:**  
Organize extracted information into standard format:

```yaml
itinerary:
  destination: "Destination"
  duration: "X days Y nights"
  daily_plans:
    - day: 1
      theme: "Day theme"
      spots:
        - name: "Attraction name"
          type: "Attraction type"
          duration: "Recommended visit time"
      accommodation:
        area: "Hotel area"
        requirements: "Accommodation requirements"
