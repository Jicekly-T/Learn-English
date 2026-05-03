# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

儿童英语学习单页应用（英语大冒险），融合马力欧和宝可梦主题。单个 `index.html` 文件，无构建工具。

## 开发命令

没有构建/测试/lint 命令。开发方式：直接编辑 `index.html`，浏览器打开验证。

```
open index.html          # macOS 打开
```

本地预览无需要求服务器，但语音功能（Web Speech API）需要浏览器环境而非 `file://` 协议时可能需要 `python3 -m http.server`。

## 技术架构

- **单个 HTML 文件**：CSS 在 `<style>` 中，JS 在 `<script>` 中
- **Three.js**：CDN 加载 r128，用于 3D 星尘粒子背景（800 粒子，鼠标/触摸交互）
- **Google Fonts**：Fredoka One（标题）+ Nunito（正文）
- **Web Speech API**：`SpeechSynthesis`，语速 0.9，音调 1.4
- **LocalStorage**：key 为 `englishQuest`，存储 `{coins, stars, learnedLetters[], learnedWords[]}`

## 代码结构 (947行)

| 区域 | 行范围 | 内容 |
|------|--------|------|
| CSS 变量与基础 | ~12-28 | Mario/Pokémon 配色、阴影、字体 |
| 3D 背景 | ~30-34 | `#webgl-bg` canvas 样式 |
| 容器/头部 | ~37-53 | `#app`, `#header`, 毛玻璃效果 |
| 按钮/首页 | ~65-99 | `.bouncy-btn`, `.hero-pika`, `.mario-block` |
| 字母/音标/词汇 | ~100-170 | 网格、卡片、分类标签样式 |
| 游戏区 | ~170-220 | 配对、选择、拼写游戏样式 |
| 底部导航 | ~220-230 | 5 标签固定底部栏 |
| HTML 结构 | ~235-330 | 5 个 `<section>`：home/alphabet/phonetics/vocabulary/games |
| JS 数据 | ~335-430 | `alphabetData`(26), `phoneticsData`(36), `vocabularyData`(10类104词) |
| JS 状态/语音/进度 | ~432-470 | 全局变量、`speak()`, `loadProgress()`, `saveProgress()` |
| JS 导航/字母 | ~472-520 | `navigateTo()`, `renderAlphabet()`, 描写 canvas |
| JS 音标/词汇 | ~520-560 | `renderPhonics()`, `renderVocabGrid()`, `renderWordOfDay()` |
| JS 游戏 | ~560-680 | 翻牌配对、选择题、拼单词三大游戏逻辑 |
| CSS 背景星点 | ~245-265 | 8颗闪烁 CSS 星点 `.bg-star` |
| JS Three.js | ~810-890 | 三层粒子+光环 `initThreeJS()` |

## 关键设计约定

- **UI 文字**：中文为主，英文单词/音标/语音播报保持英文
- **配色**：CSS 变量 `--pokemon-blue`(标题/导航)、`--mario-red`(按钮)、`--pokemon-yellow`(高亮)
- **动画**：`.section` 切换用 `slideUp`、按钮按下 `translateY` 下沉、卡片 Q 弹旋转
- **新加功能**：优先在现有 section 内扩展，不要新增 section 除非必要
- **词汇数据格式**：`{ w:'英语单词', e:'表情', c:'中文' }`，音标字段可选
- **Class `.learned`**：加在已学的字母卡片/词汇卡片上，自动变绿
- **已学会逻辑**：卡片点击=播放发音，独立的"已学会"按钮=标记学习完成（v2.0.0+）
- **游戏出题**：选择题随机中→英/英→中，拼单词只显示中文+表情（v2.0.0+）
- **语音**：`speak()` 只传入纯英文；字母/音标卡片发音简洁化，不念解释性短语（v2.0.0+）
