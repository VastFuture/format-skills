# Codex HR Workshop - Design Spec

> 面向HR小白的Codex App考勤自动化实战教程

## I. Project Information

| Item | Value |
| ---- | ----- |
| **Project Name** | Codex HR Workshop |
| **Canvas Format** | PPT 16:9 (1280×720) |
| **Page Count** | 30-35页 |
| **Design Style** | A) General Versatile + 教育培训风格 |
| **Target Audience** | HR部门小白（无编程背景） |
| **Use Case** | 内部培训/自学教程/线上课程 |
| **Created Date** | 2026-07-03 |

---

## II. Canvas Specification

| Property | Value |
| -------- | ----- |
| **Format** | PPT 16:9 |
| **Dimensions** | 1280×720 |
| **viewBox** | `0 0 1280 720` |
| **Margins** | left/right 60px, top/bottom 50px |
| **Content Area** | 1160×620 |

---

## III. Visual Theme

### Theme Style

- **Style**: General Versatile + 教育培训
- **Theme**: Light theme
- **Tone**: 友好、易懂、现代、激励

### Color Scheme

| Role | HEX | Purpose |
| ---- | --- | ------- |
| **Background** | `#FFFFFF` | 页面背景 |
| **Secondary bg** | `#F5F7FA` | 卡片背景 |
| **Primary** | `#10A37F` | OpenAI绿（品牌色） |
| **Accent** | `#FF6B35` | 橙色强调（行动按钮、关键数据） |
| **Secondary accent** | `#6366F1` | 紫蓝色（进阶内容标识） |
| **Body text** | `#1F2937` | 主文本 |
| **Secondary text** | `#6B7280` | 辅助说明 |
| **Tertiary text** | `#9CA3AF` | 页码、脚注 |
| **Border/divider** | `#E5E7EB` | 分隔线 |
| **Success** | `#10B981` | 正向指标 |
| **Warning** | `#EF4444` | 问题提示 |

### AI Image Strategy

- **Image Rendering**: vector-illustration
- **Image Palette**: warm-earth

---

## IV. Typography System

### Font Plan

**Typography direction**: 现代CJK sans，清晰易读

**Per-role font stacks**:

- Title: `"Microsoft YaHei", "PingFang SC", Arial, sans-serif`
- Body: `"Microsoft YaHei", "PingFang SC", Arial, sans-serif`
- Emphasis: `"Microsoft YaHei", "PingFang SC", Arial, sans-serif`（加粗）
- Code: `Consolas, "Courier New", monospace`

### Font Size Hierarchy

**Baseline**: Body font size = 20px（中等密度，适合教学内容）

| Purpose | Ratio to body | Size @ body=20 | Weight |
| ------- | ------------- | ------------- | ------ |
| Cover title | 3x | 60px | Bold |
| Chapter opener | 2.2x | 44px | Bold |
| Page title | 1.8x | 36px | Bold |
| Subtitle | 1.3x | 26px | SemiBold |
| **Body content** | **1x** | **20px** | Regular |
| Annotation | 0.8x | 16px | Regular |
| Page number | 0.6x | 12px | Regular |

---

## V. Layout Principles

### Page Structure

- **Header area**: 80px - 页码 + 章节标识
- **Content area**: 580px - 主要内容区
- **Footer area**: 60px - Logo或辅助信息

### Layout Pattern Library

本教程采用多样化布局，避免单一网格：

| Pattern | Suitable Scenarios | 本教程应用 |
| ------- | ----------------- | --------- |
| **Single column centered** | 封面、章节开篇、总结页 | 封面、4个章节开篇、总结 |
| **Asymmetric split (3:7)** | 概念解释+配图 | 痛点共鸣、AI优势、核心能力 |
| **Three column cards** | 并列特性、工具对比 | ChatGPT vs Codex对比、能力展示 |
| **Top-bottom split** | 流程步骤、操作截图 | 安装步骤、登录流程、操作演示 |
| **Z-pattern** | 案例讲解、渐进式教学 | 基础版→进阶1→进阶2→进阶3 |
| **Full-bleed + floating text** | 章节封面 | 4个Part的封面页 |

### Spacing Specification

**Universal**:

| Element | Current Project |
| ------- | --------------- |
| Safe margin from canvas edge | 60px |
| Content block gap | 32px |
| Icon-text gap | 12px |

**Card-based layouts**:

| Element | Current Project |
| ------- | --------------- |
| Card gap | 24px |
| Card padding | 28px |
| Card border radius | 12px |

---

## VI. Icon Usage Specification

### Source

- **Built-in icon library**: `chunk-filled` (fill style, architectural, solid)
- **Usage method**: SVG placeholder `<use data-icon="chunk-filled/icon-name" .../>`

### Recommended Icon List

| Purpose | Icon Path | Page |
| ------- | --------- | ---- |
| 痛点/问题 | `chunk-filled/exclamation-circle` | P03 痛点共鸣 |
| 优势/对比 | `chunk-filled/arrow-trending-up` | P05 AI优势 |
| 工具/软件 | `chunk-filled/computer-desktop` | P06 Codex是什么 |
| 浏览器 | `chunk-filled/globe` | P07 核心能力 |
| 数据/Excel | `chunk-filled/table` | P07 核心能力 |
| 图表 | `chunk-filled/chart-bar` | P07 核心能力 |
| 时钟/定时 | `chunk-filled/clock` | P07 核心能力 |
| 下载 | `chunk-filled/arrow-down-tray` | P10 软件下载 |
| 设置 | `chunk-filled/cog` | P12 环境配置 |
| 检查/验证 | `chunk-filled/check-circle` | P13 首次验证 |
| 实战/动手 | `chunk-filled/hand-raised` | P14 实战案例 |
| 浏览器操作 | `chunk-filled/cursor-arrow-rays` | P15-P21 操作步骤 |
| 表格/统计 | `chunk-filled/document-text` | P22-P23 数据输出 |
| 定时任务 | `chunk-filled/calendar` | P24 定时执行 |
| 代码/脚本 | `chunk-filled/code-bracket` | P26 脚本封装 |
| 插件/Skill | `chunk-filled/puzzle-piece` | P28 Skill封装 |
| 问题/FAQ | `chunk-filled/question-mark-circle` | P30 FAQ |
| 资源 | `chunk-filled/book-open` | P31 资源推荐 |
| 社区 | `chunk-filled/user-group` | P32 社区支持 |

---

## VII. Visualization Reference List

Catalog read: 71 templates

| Page | Template | Path | Summary-quote | Usage |
| ---- | -------- | ---- | ------------- | ----- |
| P04 | comparison_table | `templates/charts/comparison_table.svg` | "Pick for side-by-side feature/option/approach comparison across 2-4 columns." | 传统手工 vs Codex自动化对比（4维度） |
| P05 | comparison_table | `templates/charts/comparison_table.svg` | "Pick for side-by-side feature/option/approach comparison across 2-4 columns." | ChatGPT网页版 vs Codex桌面版对比（5特性） |
| P23 | numbered_steps | `templates/charts/numbered_steps.svg` | "Pick for linear 3-7 step processes, procedures, or workflows." | 输出文件清单（3项） |

**Runners-up considered**:

- `vertical_list` | rejected for P04: comparison_table更适合并列对比，vertical_list适合单列清单
- `feature_grid` | rejected for P05: 需要突出对比而非平铺，comparison_table的列对比更清晰
- `checklist` | rejected for P23: numbered_steps能体现顺序性，checklist偏任务完成

---

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Layout pattern | Acquire Via | Status | Reference | text_policy | page_role |
| -------- | --------- | ----- | ------- | ---- | -------------- | ----------- | ------ | --------- | ----------- | --------- |
| cover_hero.png | 1280×720 | 1.78 | 封面背景 - 温暖渐变底色上的抽象办公场景，中央留白供标题浮动 | Background | #1 full-bleed background with floating title + #29 two-stop scrim | ai | Pending | Warm abstract office scene suggesting automation and digital workflow; soft gradient from warm orange to calm teal; central calm area reserved for title overlay; hint of floating document icons at edges | none | hero_page |
| part1_opener.png | 1280×720 | 1.78 | 第一部分章节封面 - 认知铺垫 | Background | #1 full-bleed background with floating title | ai | Pending | Abstract visual representing "awareness building" - lightbulb glowing warmly, surrounded by soft geometric connections; calm central area for chapter title | none | hero_page |
| part2_opener.png | 1280×720 | 1.78 | 第二部分章节封面 - 环境准备 | Background | #1 full-bleed background with floating title | ai | Pending | Abstract visual representing "setup and preparation" - toolbox or gear arrangement with warm mechanical feel; central area calm for text | none | hero_page |
| part3_opener.png | 1280×720 | 1.78 | 第三部分章节封面 - 实战案例 | Background | #1 full-bleed background with floating title | ai | Pending | Abstract visual representing "hands-on practice" - flowing data stream transforming into organized output; energetic but not overwhelming; text overlay zone clear | none | hero_page |
| part4_opener.png | 1280×720 | 1.78 | 第四部分章节封面 - 学习路径 | Background | #1 full-bleed background with floating title | ai | Pending | Abstract visual representing "learning journey" - winding path leading upward with milestone markers; warm encouraging tone; title area uncluttered | none | hero_page |
| pain_points.png | 640×480 | 1.33 | 痛点共鸣配图 - HR面对混乱Excel的场景 | Illustration | #2 left-third image + text-heavy right | ai | Pending | HR professional at desk surrounded by stacked paper documents and multiple Excel spreadsheets on screen; visual metaphor for overwhelm and repetitive work | none | local |
| ai_advantage.png | 640×480 | 1.33 | AI优势配图 - 自动化流程示意 | Illustration | #3 right-third image + text-heavy left | ai | Pending | Streamlined digital workflow visualization - files flowing smoothly through automated pipeline, emerging as organized reports; conveying efficiency and precision | none | local |
| codex_interface.png | 900×600 | 1.5 | Codex界面示意图 | Diagram | #48 side-by-side comparison | ai | Pending | Three-panel layout showing Codex desktop interface highlights: left panel (project list), center panel (chat area), right panel (file preview); labels embedded inside each panel | embedded | local |
| browser_automation.png | 800×500 | 1.6 | 浏览器自动化示意 | Diagram | #44 background image + native network diagram | ai | Pending | Schematic showing browser window with login form fields, cursor clicking buttons, data flowing out to Excel; technical diagram style with arrows and labels inside the visual | embedded | local |
| installation_steps.png | 1100×400 | 2.75 | 安装步骤流程图 | Diagram | #52 horizontal timeline | ai | Pending | Four-stage installation flow from left to right: download icon → install icon → login icon → verify checkmark; stage labels embedded | embedded | local |
| case_progression.png | 1100×600 | 1.83 | 案例递进路径图 | Diagram | #41 background image + native flow overlay | ai | Pending | Four connected stages showing progression: basic manual → scheduled task → reusable script → packaged skill; arrows showing advancement; stage titles embedded in visual | embedded | local |

---

## IX. Content Outline

### Part 0: 封面与导航

#### Slide 01 - Cover

- **Layout**: Full-bleed background + centered title
- **Title**: Codex App 考勤自动化实战教程
- **Subtitle**: 面向HR部门的零基础AI办公课
- **Info**: 2026年7月
- **Visual**: cover_hero.png

#### Slide 02 - 目录

- **Layout**: Single column centered
- **Title**: 课程大纲
- **Content**: 
  - Part 1: 认知铺垫（4页）
  - Part 2: 环境准备（5页）
  - Part 3: 实战案例（15页）
  - Part 4: 学习路径（3页）

---

### Part 1: 认知铺垫（第一部分封面）

#### Slide 03 - Part 1 Opener

- **Layout**: Full-bleed + floating text
- **Title**: Part 1 认知铺垫
- **Subtitle**: 理解AI自动化的价值
- **Visual**: part1_opener.png

#### Slide 04 - 痛点共鸣

- **Layout**: Left image (40%) + Right text (60%)
- **Title**: 1.1 HR考勤统计的日常困境
- **Image**: pain_points.png
- **Content**:
  - 真实场景：每月手动合并10+站点Excel
  - 列名不统一，格式各异
  - 逐个计算迟到、早退、加班
  - 耗时3-5小时，容易出错
  - 问题本质：数据分散 + 重复劳动 + 无法复用

#### Slide 05 - AI时代的机会

- **Layout**: Asymmetric split (3:7), text left + image right
- **Title**: 1.2 为什么AI能帮你
- **Content** (left):
  - 对比表格（使用comparison_table模板）：
    - 维度：处理速度、出错率、可复用性、扩展性
    - 传统手工 vs Codex自动化
  - AI优势：批量处理、智能对齐、精确计算、自动生成
- **Image** (right): ai_advantage.png

#### Slide 06 - Codex是什么

- **Layout**: Top title + centered content card
- **Title**: 1.3 Codex App 是什么
- **Content**:
  - 定义：OpenAI官方桌面版AI助手
  - 核心能力（4个图标+文字卡片）：
    - 文件处理（Excel/Word/PDF）
    - 浏览器操作（自动登录、点击、提取）
    - 执行代码（Python/JS）
    - 定时任务（自动执行）
  - 对比表格（使用comparison_table模板）：
    - ChatGPT网页版 vs Codex桌面版
    - 5个维度：文件处理、浏览器操作、本地存储、定时任务、扩展能力

#### Slide 07 - 核心能力展示

- **Layout**: Four-column cards
- **Title**: 1.4 核心能力一览
- **Content** (4张卡片):
  1. 批量Excel处理（图标+文字）
  2. 浏览器自动化（图标+文字）
  3. 数据分析与可视化（图标+文字）
  4. 定时任务（图标+文字）

---

### Part 2: 环境准备（第二部分封面）

#### Slide 08 - Part 2 Opener

- **Layout**: Full-bleed + floating text
- **Title**: Part 2 环境准备
- **Subtitle**: 从安装到首次运行
- **Visual**: part2_opener.png

#### Slide 09 - 系统要求

- **Layout**: Single column centered card
- **Title**: 2.1 系统要求
- **Content**:
  - 支持平台：Windows 10/11、macOS 12+、Linux
  - 硬件要求：双核、8GB内存、2GB空间
  - 网络：稳定互联网连接

#### Slide 10 - 软件下载与安装

- **Layout**: Top-bottom split
- **Title**: 2.2 软件下载与安装
- **Top** (40%): installation_steps.png
- **Bottom** (60%):
  - Step 1: 访问 https://codex.ai
  - Step 2: 下载对应系统安装包
  - Step 3: 按提示安装
  - Step 4: 首次打开

#### Slide 11 - 账号登录

- **Layout**: Numbered steps (3 steps)
- **Title**: 2.3 账号注册与登录
- **Content**:
  1. 注册OpenAI账号（或使用ChatGPT账号）
  2. 打开Codex App
  3. 点击"Sign in with OpenAI"并授权

#### Slide 12 - 必备环境配置

- **Layout**: Two-column
- **Title**: 2.4 必备环境配置
- **Left**:
  - Python环境（内置，无需手动安装）
  - 检查命令：`python --version`
- **Right**:
  - 安装必备Skill：
    - spreadsheet / xlsx-for-ai
    - browser

#### Slide 13 - 首次验证

- **Layout**: Centered content with code block
- **Title**: 2.5 首次启动与验证
- **Content**:
  - 创建第一个项目
  - 输入测试提示词：
    ```
    帮我创建test.txt，内容为"Codex测试成功"
    ```
  - 检查文件是否生成
  - ✅ 环境验证成功！

---

### Part 3: 实战案例（第三部分封面）

#### Slide 14 - Part 3 Opener

- **Layout**: Full-bleed + floating text
- **Title**: Part 3 实战案例
- **Subtitle**: 从基础到进阶，渐进式学习
- **Visual**: part3_opener.png
- **Overlay**: case_progression.png (半透明显示4阶段)

#### Slide 15 - 基础版概览

- **Layout**: Single column
- **Title**: 3.1 基础版：手动指导AI完成任务
- **Content**:
  - 场景：3个站点考勤Excel合并统计
  - 流程：登录系统 → 查询数据 → 提取统计 → 生成报告
  - 预期输出：Excel汇总表 + HTML报告

#### Slide 16-21 - 操作步骤（7个步骤，每步1页）

**Slide 16 - Step 1: 打开考勤系统**
- **Layout**: Top text (30%) + Bottom screenshot area (70%)
- **Title**: Step 1 - 打开考勤系统
- **Content**:
  - 提示词模板（代码块）
  - 操作说明：使用browser skill访问URL

**Slide 17 - Step 2: 登录**
- **Layout**: Same as above
- **Title**: Step 2 - 登录系统
- **Content**: 输入用户名密码，点击登录

**Slide 18 - Step 3: 导航**
- **Layout**: Same
- **Title**: Step 3 - 导航到考勤查询
- **Content**: 点击菜单，等待新tab打开

**Slide 19 - Step 4: 设置时间**
- **Layout**: Same
- **Title**: Step 4 - 设置查询时间范围
- **Content**: 输入上月起止日期，点击查询

**Slide 20 - Step 5: 提取数据**
- **Layout**: Same
- **Title**: Step 5 - 提取数据并统计
- **Content**: 
  - 提取字段：姓名、日期、打卡时间等
  - 统计指标：出勤天数、迟到次数、早退次数、加班次数

**Slide 21 - Step 6: 生成Excel**
- **Layout**: Same
- **Title**: Step 6 - 生成Excel汇总表
- **Content**:
  - Sheet 1: 原始数据
  - Sheet 2: 个人统计
  - Sheet 3: 问题汇总
  - Sheet 4: 图表

**Slide 22 - Step 7: 生成HTML报告**
- **Layout**: Same
- **Title**: Step 7 - 生成HTML可视化报告
- **Content**:
  - 标题区：考勤月报
  - 概览卡片：总出勤、平均出勤率、迟到人次、加班人次
  - 详细图表：排行榜、分布图、统计图
  - 问题提醒

#### Slide 23 - 预期产出

- **Layout**: Numbered list with icons
- **Title**: 基础版预期产出
- **Content** (使用numbered_steps模板):
  1. Excel汇总表（3 Sheet + 图表）
  2. HTML可视化报告
  3. 操作截图存档

#### Slide 24 - 进阶1：定时执行

- **Layout**: Top title + Two-column
- **Title**: 3.2 进阶1 - 定时执行
- **Left**:
  - Step 1: 封装为单个提示词
  - Step 2: 创建定时任务
  - Step 3: 测试执行
- **Right**:
  - 配置示例（代码块）：
    - 任务名称：考勤月报
    - 执行时间：每月1号 09:00
    - 工作目录：指定路径

#### Slide 25 - 进阶2：脚本封装

- **Layout**: Z-pattern (3 blocks)
- **Title**: 3.3 进阶2 - 封装为可复用脚本
- **Content**:
  - Block 1: 生成Python脚本（模块化、参数化、错误处理、日志记录）
  - Block 2: 配置文件分离（config.yaml）
  - Block 3: 使用文档（README.md）
- **Output**: 独立脚本 + 配置 + 文档 + 依赖清单

#### Slide 26 - 进阶3：Skill封装概述

- **Layout**: Single column centered
- **Title**: 3.4 进阶3 - 封装为Codex Skill
- **Content**:
  - 目标：打包成Skill，一句话调用
  - 流程：创建目录结构 → 编写SKILL.md → 打包发布
  - 效果：可在Plugins市场搜索安装

#### Slide 27 - Skill目录结构

- **Layout**: Code block + annotation
- **Title**: Skill目录结构示例
- **Content**:
  ```
  attendance-automation-skill/
  ├── SKILL.md
  ├── skill.json
  ├── scripts/
  ├── config/
  ├── examples/
  └── tests/
  ```
  - 注释说明每个文件/目录用途

#### Slide 28 - 进阶4：举一反三

- **Layout**: Three-column cards
- **Title**: 3.5 进阶4 - 扩展到其他场景
- **Content** (3张卡片):
  1. 工资条群发（每月5号自动发送）
  2. 员工生日提醒（每天检查并发送祝福）
  3. 合同到期预警（每周一预警30天内到期合同）

---

### Part 4: 学习路径（第四部分封面）

#### Slide 29 - Part 4 Opener

- **Layout**: Full-bleed + floating text
- **Title**: Part 4 学习路径
- **Subtitle**: 持续成长的资源与支持
- **Visual**: part4_opener.png

#### Slide 30 - 常见问题FAQ

- **Layout**: Two-column Q&A
- **Title**: 4.1 常见问题FAQ
- **Content** (左右分栏，5个Q&A):
  - Q1: 额度用完了怎么办？
  - Q2: 浏览器操作失败？
  - Q3: Excel处理出错？
  - Q4: 定时任务没执行？
  - Q5: 如何学习更多Skill？

#### Slide 31 - 进阶资源推荐

- **Layout**: Three-section cards
- **Title**: 4.2 进阶资源推荐
- **Content** (3个卡片区):
  1. 官方资源：文档、Skill开发指南、社区论坛
  2. 学习路径：基础→进阶→高级
  3. 推荐Skill：spreadsheet、browser、sites、image-gen、pdf-tools

#### Slide 32 - 社区支持渠道

- **Layout**: Centered content with icons
- **Title**: 4.3 社区支持渠道
- **Content** (3行，每行图标+文字):
  - 获取帮助：Discord / 微信群 / GitHub Issues
  - 分享作品：X/Twitter / 小红书 / 知乎
  - 参与贡献：开源Skill / 撰写教程 / 回答问题

#### Slide 33 - 总结

- **Layout**: Single column centered
- **Title**: 总结
- **Content**:
  - 你已经掌握：
    - ✅ Codex核心价值
    - ✅ 环境安装与配置
    - ✅ 考勤自动化完整流程
    - ✅ 定时任务和脚本封装
    - ✅ 举一反三应用
  - 下一步行动：
    1. 动手实践本教程案例
    2. 应用到实际工作场景
    3. 加入社区，持续学习
  - 核心思路：从重复劳动中解放 → 让AI成为你的自动化助手

#### Slide 34 - Thank You

- **Layout**: Full-screen centered
- **Title**: 谢谢观看
- **Subtitle**: 开启你的AI自动化之旅
- **Contact**: 交流与反馈欢迎联系

---

## X. Speaker Notes Requirements

- **File naming**: `01_cover.md`, `02_catalog.md`, ... 匹配SVG文件名
- **Total duration**: 60-90分钟（含实操演示）
- **Notes style**: 对话式、友好、鼓励性
- **Presentation purpose**: 教学培训，激励学员动手实践

---

## XI. Technical Constraints

- **SVG generation**: Hand-written per page, no script-based batch generation
- **Color discipline**: All colors from spec_lock.md (re-read before each page)
- **Font discipline**: PPT-safe stack required (Microsoft YaHei fallback)
- **Icon discipline**: Only approved chunk-filled/* icons from spec list
- **Image embedding**: preserveAspectRatio="xMidYMid slice" (default), "meet" for no-crop images
- **Formula rendering**: N/A (本教程无复杂公式)
- **Browser compatibility**: SVG preview in Chrome/Edge, PPTX for PowerPoint 2016+

---

**Design Philosophy**:

本教程遵循"友好易懂"的教学设计原则：
- 视觉上温暖亲和（warm-earth palette）
- 结构上循序渐进（从认知到实战）
- 表达上接地气（HR日常场景）
- 互动上鼓励实践（每个进阶都是可操作的）
