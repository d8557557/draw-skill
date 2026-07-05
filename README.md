# 🎨 draw — OpenAI gpt-image-2 生圖技能

> 使用 OpenAI gpt-image-2 模型生成圖像。支援產生商品封面、插圖、示意圖、分鏡等各種 AI 圖像。

---

## 📌 簡介

**draw** 是 [OpenCode](https://github.com/d8557557/opencode) / Claude Code 專用的**AI 生圖技能**。基於 OpenAI `gpt-image-2` 模型，支援三種尺寸與三種品質等級，快速產出高品質圖像。

---

## ✨ 特色

| 特色 | 說明 |
|------|------|
| ⚡ **快速生圖** | 基於 OpenAI gpt-image-2 模型 |
| 📐 **三種尺寸** | 方形 (1024×1024) / 橫幅 (1536×1024) / 直式 (1024×1536) |
| 🎚️ **品質控制** | low / medium / high 三級，預設 low 省錢省時 |
| 🗂️ **自動輸出** | 自動建立 `generated/` 目錄儲存 PNG |
| 🔌 **多技能整合** | 被 newsletter、hyperframes-video 等其他技能呼叫 |

---

## 🚀 使用方法

### 在 OpenCode / Claude Code 中使用

直接說關鍵詞即可載入技能：

> 「**畫一張圖**」「**生一張圖**」「**做一張圖**」
> 「**畫個封面**」「**畫插圖**」「**畫示意圖**」「**畫分鏡**」

### 指令列使用

```bash
python draw.py "要畫的內容" --name 檔名前綴 [選項]
```

### 參數說明

| 參數 | 預設值 | 說明 |
|:----|:-------|:------|
| `prompt` | （必填） | 圖像描述 |
| `--name` | `image` | 檔名前綴 |
| `--size` | `1536x1024` | `1024x1024` / `1536x1024` / `1024x1536` |
| `--quality` | `low` | `low` / `medium` / `high` |
| `--outdir` | `./generated/` | 輸出目錄 |

---

## 📂 專案結構

```
draw-skill/
├── SKILL.md                    # 🧠 核心技能定義
├── draw.py                     # 🐍 OpenAI 生圖腳本
├── README.md                   # 📖 本文件
├── LICENSE                     # ⚖️ MIT 授權
├── .gitignore                  # 🙈 忽略規則
├── .github/workflows/
│   └── ci.yml                  # 🔄 GitHub Actions CI
└── examples/
    └── usage.md                # 📝 使用範例
```

---

## 📦 系統需求

- Python 3.10+
- OpenAI API Key（寫入 `~/.openai.env`）
- 安裝相依套件：

```bash
pip install openai
```

### 設定 API Key

建立 `~/.openai.env` 檔案：

```
OPENAI_API_KEY=sk-your-key-here
```

---

## 🎚️ Quality 等級選擇原則

| 等級 | 適用情境 |
|:----:|:---------|
| **low** ✅ 預設 | 99% 的情境：簡報、教學插圖、封面、Demo |
| **medium** | 通常不用 |
| **high** | 實體印刷、跨語言文字零錯誤才用 |

> 💡 不確定就用 **low**，不要自作主張升級。

---

## 🖼️ 尺寸選擇

| 尺寸 | 比例 | 適用場景 |
|:----|:----:|:---------|
| `1024x1024` | 1:1 | IG 方形貼文、頭像 |
| `1536x1024` | 3:2 | 橫幅、Hero 圖、簡報封面 |
| `1024x1536` | 2:3 | IG 限動、Reels、直式海報 |

---

## 🔄 GitHub Actions CI

每次 Push 會自動：
1. ✅ 檢查 SKILL.md 格式
2. ✅ 驗證 draw.py Python 語法

---

## ⚖️ 授權

[MIT License](./LICENSE) — 歡迎自由使用、改寫、分享！

---

## 🔗 相關技能整合

| 技能 | 整合方式 |
|:----|:---------|
| **newsletter** | 生成 Hero 主圖、主題背景圖、1:1 方圖 |
| **hyperframes-video** | 生成影片各場景的背景圖 |
| **qa-to-copy** | 生成 IG 輪播圖卡 |
