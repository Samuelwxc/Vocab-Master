# VocabMaster（谙词）

**不背单词，只记该记的。** 一款基于「陌生度积分 + 遗忘曲线」的英语 / 日语背词应用，提供 Android 客户端与网页版（PWA）。

<p>
  <img alt="version" src="https://img.shields.io/badge/version-2.1-blue" />
  <img alt="platform" src="https://img.shields.io/badge/Android-8.0%2B-green" />
  <img alt="size" src="https://img.shields.io/badge/APK-32%20MB-lightgrey" />
  <img alt="license" src="https://img.shields.io/badge/license-Proprietary-red" />
</p>

> 本仓库为**闭源软件**的发布页，仅提供安装包与说明文档，不包含源码。详见 [LICENSE](LICENSE)。

---

## 下载安装

| 渠道 | 地址 |
|---|---|
| **GitHub Releases（推荐）** | [前往下载最新 APK](https://github.com/Samuelwxc/Vocab-Master/releases/latest) |
| 官方下载 | <https://vocabmaster-ai.pages.dev/downloads/VocabMaster-2.1.apk> |
| 官网主页 | <https://vocabmaster-ai.pages.dev> |
| 网页版（PWA，免安装） | <https://vocab-cloud.pages.dev> |

**安装说明**

1. 下载 `VocabMaster-2.1.apk`（Android 8.0 及以上，约 32 MB）
2. 点击安装，如系统提示「允许安装未知来源应用」，授予浏览器或文件管理器一次安装许可
3. 2.1 采用全新安装包，不会覆盖旧版（旧版数据可在旧版「设置」中导出 JSON 备份后，在新版导入）
4. 学习数据默认保存在本机（IndexedDB），建议在设置中定期导出 JSON 备份


---

## 主要功能

- **陌生度积分复习**：按「基础陌生度 + 遗忘天数 + 历史错题残留 + 星标加权」实时算分，积分越高的词越先考；答对降分、答错升分
- **遗忘曲线冷却**：1 / 2 / 4 / 7 / 15 / 30 / 45 天间隔，完成 3~7 轮（默认 5 轮）且基础分达标自动毕业
- **每日计划定制**：2 步引导定制每日新词数（5~30）、复习词数（10~60）、新复比例、毕业轮数、星标词配额
- **全新背词流程**：初见只给单词与发音 → 认识 / 不认识 → 释义核对（可反悔）→ 动态重现 → 字母块拼写验收 → 例句词块拼句；日语模块同步支持
- **18 套离线词书 · 34,368 词**：英语 8 套（七八九年级、高中课标、四六级、托福、雅思）+ 日语 10 套（标准日本语初中高、绿宝书 N1–N5），每本书独立进度、随机 / 顺序出词、日语罗马音拼写验收
- **听写与朗读**：系统原生 TTS 三档播报（遍数 / 留白 / 乱序），纸上听写拍照批改（视觉模型优先 + 本地离线 OCR 兜底），成绩反哺陌生度积分
- **离线可用**：内置词库、IndexedDB 存储与本地 OCR，不联网也能完成日常背词与复习
- **官方 AI 服务**：免配置的 AI 查词、例句生成、拍照听写批改、外刊精读、BP 辩论等；支持 ¥5/月 月卡、永不过期积分包、兑换码，也可切回自备 API Key
- **看广告免费领 AI 积分**（Android）：看一条激励视频即可免费领取会员积分，每日有上限
- **多端**：Android 客户端、网页版 PWA、WatchVocab 手表端

---

## 广告与积分说明

- **网页版无广告**；Android 客户端接入第三方广告服务（开屏广告、激励视频），用于展示广告与「看广告免费领会员积分」
- 首次启动会询问**个性化广告推荐**：
  - 同意 → 展示更贴合兴趣的个性化广告
  - 不同意 → **仍会展示广告**，但不做个性化推荐
  - 两种选择都不影响任何学习功能
- 完整说明见 [隐私政策 PRIVACY.md](PRIVACY.md)

---

## 更新日志

各版本改动见 [CHANGELOG.md](CHANGELOG.md)。应用内「设置 → 检查更新」可自动获取新版本。

---

## 反馈与联系

- 邮箱：Samuelwww0903@126.com
- 官网留言板：<https://vocabmaster-ai.pages.dev#guestbook>
- GitHub Issues：[提交问题](https://github.com/Samuelwxc/Vocab-Master/issues)

---

## 版权声明

Copyright © 2026 VocabMaster（谙词）. All rights reserved.

本软件为闭源专有软件，详见 [LICENSE](LICENSE)。第三方广告 SDK 等组件归各自权利人所有。
