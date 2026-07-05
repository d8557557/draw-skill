# 🖼️ draw 技能使用範例

## 基本用法

```bash
python draw.py "一隻可愛的橘貓坐在書堆上，水彩風格，溫暖色調"
```

## 指定尺寸與品質

```bash
# 方形圖（適合 IG）
python draw.py "手繪風格拿鐵咖啡，極簡白色背景" --size 1024x1024 --name latte-square

# 橫幅圖（適合 Hero）
python draw.py "書店暖黃燈光下的書架，電影質感" --size 1536x1024 --name bookstore-hero

# 直式圖（適合 Reels/限動）
python draw.py "星空下的帳篷，露營氛圍" --size 1024x1536 --name camping
```

## 指定輸出目錄

```bash
python draw.py "水彩風格的花卉" --name flower --outdir ./my-images
```

## 為其他技能生成圖片

### newsletter — Hero 主圖
```bash
python draw.py \
  "A professional hero banner for a newsletter. The large main title text '卿鬆翻一頁' in elegant calligraphy style. Dark atmospheric ambiance with warm dramatic spotlighting. Clean uncluttered composition." \
  --size 1536x960 --quality low --name hero-cooking
```

### hyperframes-video — 場景背景圖
```bash
python draw.py \
  "A cozy corner of a bookstore, manga section with empty shelves, warm yellow lighting, photorealistic" \
  --size 1024x1536 --quality low --name bg1
```

## 設定 API Key

建立 `~/.openai.env`：
```
OPENAI_API_KEY=sk-your-key-here
```
